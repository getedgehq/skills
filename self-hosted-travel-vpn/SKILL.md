---
name: self-hosted-travel-vpn
description: "Deploy, diagnose, and recover a personal full-device VPN on a Mac using an existing Ubuntu VPS or dedicated server. Use when someone wants a private travel VPN, a Tailscale exit node, a direct WireGuard tunnel, encrypted hotel or public Wi-Fi, or an alternative to paying for a commercial VPN."
---

# Self-hosted travel VPN

Deliver a working connection, not just installation instructions. Use the user's authorized shell access on both machines when available. Never expose private keys, authentication cookies, actual hostnames, or public IP addresses in published examples or logs.

## 1. Inventory and decide

Identify the client, OS, server, public endpoint, independent management path, existing VPNs, DNS settings, default routes, interface MTU, firewall, cloud firewall and current egress addresses. Record existing settings and exact rollback commands. Verify the server can reach the internet over each IP family. Prefer a dedicated low-cost server if isolation matters; never disrupt unrelated services on a shared server.

- If Tailscale is already authenticated on both devices, consider its exit node first. A working mesh connection is not a full tunnel.
- If admin approval is unavailable or control-plane dependence is undesirable, use direct WireGuard between the Mac and Linux. Do not circumvent login or permission barriers.
- A local SSH SOCKS proxy is an optional browser/application fallback, not a system-wide VPN.

Ask for authorization before persistent system/network changes unless the user already authorized this scope. Explain the fail-open versus fail-closed choice: fail-open preserves connectivity but can expose traffic on the local network; fail-closed protects privacy but can interrupt access. Do not silently choose fail-open or claim a kill switch.

## 2. Tailscale exit node (when feasible)

On Linux, inspect existing preferences and enable persistent IP forwarding for the families supported. Use `tailscale set --advertise-exit-node`, not a reset of existing preferences. Confirm exit-node approval in the authorized admin console; advertisement alone is insufficient. On macOS, select the approved exit node in the app or supported CLI. Verify public egress as in section 5. If approval cannot be obtained, leave existing mesh access alone and use direct WireGuard instead.

## 3. Direct WireGuard deployment

Install only the needed packages from trusted sources: Ubuntu `wireguard-tools`; macOS WireGuard app or Homebrew `wireguard-tools` and `wireguard-go`. Do not restart shared services, upgrade unrelated dependencies, or disable firewalls.

Generate unique private keys locally on each device using `umask 077; wg genkey > PRIVATE_KEY_FILE`. Derive the public key with `wg pubkey < PRIVATE_KEY_FILE`; exchange only public keys. Configs containing private keys must be root-owned and mode 0600. Never print private keys in tool output. Choose a non-conflicting private subnet (example below), unique IPv6 ULA prefix, and unused UDP port. Check upstream firewall permissions; permit only the selected UDP port rather than broad access.

Example templates (substitute locally; never commit populated configs):

Server /etc/wireguard/travel-vpn.conf:
```ini
[Interface]
Address = 10.77.42.1/24, fd42:77:42::1/64
ListenPort = 51820
PrivateKey = SERVER_PRIVATE_KEY
[Peer]
PublicKey = CLIENT_PUBLIC_KEY
AllowedIPs = 10.77.42.2/32, fd42:77:42::2/128
```

Client /etc/wireguard/travel-vpn.conf:
```ini
[Interface]
Address = 10.77.42.2/24, fd42:77:42::2/64
PrivateKey = CLIENT_PRIVATE_KEY
MTU = 1280
[Peer]
PublicKey = SERVER_PUBLIC_KEY
Endpoint = SERVER_PUBLIC_ADDRESS:51820
AllowedIPs = 10.77.42.1/32, fd42:77:42::1/128
PersistentKeepalive = 25
```

Enable server IP forwarding persistently in a new sysctl.d drop-in, preserving existing settings. Add narrowly scoped FORWARD rules for this interface and peer addresses to the WAN, established/related return traffic, and source NAT (IPv4 masquerade; IPv6 routed prefix or scoped NAT66 if supported). Use the host's actual firewall manager (nftables/iptables/UFW). Account for Docker and other VPN chains; do not flush them. Restrict peer access to server-local services and other private networks according to user intent. Pair each rule with an exact removal action and persist via the existing manager or matched wg-quick PostUp/PostDown hooks. Start only the new instance with `systemctl enable --now wg-quick@travel-vpn`.

On macOS, use the app or root `wg-quick up /etc/wireguard/travel-vpn.conf` with the correct PATH (Homebrew may be /opt/homebrew/bin or /usr/local/bin). First test the split tunnel: handshake, ping to the server's tunnel address, and authorized SSH over the tunnel if appropriate. Confirm this alternate management route before changing default routing.

## 4. Switch to full tunnel without locking yourself out

Before changing routes, save configuration and schedule an independent, local timed rollback (not dependent on an active SSH session). Verify it can run as root. On macOS, a one-shot launchd job is preferable to a shell trap alone. Cancel the rollback only after verifying public egress and management access from a separate session.

Bring the test tunnel down, update client AllowedIPs to `0.0.0.0/0, ::/0`, bring it up, and ensure the WireGuard UDP endpoint remains reachable outside the tunnel. If the server cannot provide IPv6 egress, explicitly block non-tunneled IPv6 or disclose the limitation and obtain approval; never silently leak IPv6.

DNS is often the failure, even with working packets. Compare numeric HTTPS requests, direct DNS queries, OS resolver lookup, and normal named HTTPS requests. On macOS inspect `scutil --dns`; Tailscale MagicDNS can take precedence over physical network DNS. With authorization, disable Tailscale DNS acceptance using `tailscale set --accept-dns=false` if it is the conflicting resolver, understanding this can affect tailnet names. Flush resolver caches, test again, and preserve the original preference for rollback. Use a scoped DNS configuration where supported; wg-quick's macOS DNS directive can change many network services. Do not blanket overwrite every service without recording its prior DNS/search settings.

If tool access drops, reconnect over the previously verified tunnel management address or independent console. Do not assume a lost tool connection means the VPN failed, and do not assume a handshake means internet works.

## 5. Prove the result

Compare the server's own public addresses to client requests made without explicit HTTP/SOCKS proxy. For example:
```sh
curl -4 --noproxy '*' -fsS --max-time 10 https://api.ipify.org
curl -6 --noproxy '*' -fsS --max-time 10 https://api64.ipify.org
```
Also use an independent IPv6-specific check or numeric IPv6 HTTPS destination with valid TLS; an IPv4 response to an IPv6-labeled test is not IPv6 proof. Verify `route -n get 1.1.1.1` and `route -n get -inet6 2606:4700:4700::1111` on macOS, DNS resolution and named HTTPS, handshake and traffic counters on the server, and continued management access. Verify there are no unintended bypasses via a route/DNS leak check. Test a real Wi-Fi transition and reboot if the user can tolerate it. Report each actually observed result and separate untested scenarios.

## 6. Persistence and recovery

Server: enable the single WireGuard systemd unit. Client: prefer the app's on-demand feature, or an audited root-owned launchd job with absolute paths and an explicit enabled marker. Serialize operations; do not create duplicate tunnels. Make start/stop/status and uninstall discoverable. Test persistence and network switching rather than assuming a loaded job proves them.

A health check should validate the intended egress, DNS and connectivity, use bounded timeouts, tolerate transient failures, and retry with backoff. Avoid relying on one external probe; distinguish its outage from a VPN failure. For user-approved fail-open, remove only the VPN's routes after repeated failures, restore previous DNS settings and retry later. For fail-closed, use tested interface-scoped firewall enforcement with an independent management escape path, not just default routes. A health check is not a kill switch.

Optional fallback: with existing authenticated SSH access, `ssh -NT -D 127.0.0.1:1087 -o ExitOnForwardFailure=yes -o ServerAliveInterval=20 SERVER_ALIAS`. Bind loopback only, use host-key verification and BatchMode for automation. Test via `curl --socks5-hostname 127.0.0.1:1087 https://api.ipify.org`. Do not change the system proxy automatically or claim this covers non-proxy-aware apps or UDP. An SSH proxy through the same server is not an independent server/network redundancy plan.

## 7. Rollback and limits

Stop only the new client tunnel, disable its launch job and marker, restore the original DNS/Tailscale preferences, remove only new firewall rules and sysctl settings if unused elsewhere, and disable only the new server unit. Retain protected config backups until the user approves deletion. Verify pre-existing management access and normal internet afterward.

A self-hosted VPN avoids an extra commercial VPN subscription when a suitable server already exists. It is not equivalent to a multi-location commercial VPN: server downtime, datacenter IP reputation, geographic distance, censorship and provider terms matter. WireGuard or Tailscale can be blocked on restrictive networks, and the same-server SSH fallback may be blocked too. Do not promise access from a country or network you have not tested. No automatic claim of anonymity or zero leaks.
