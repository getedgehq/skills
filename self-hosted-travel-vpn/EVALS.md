# Evaluation status

No controlled agent-with-skill versus agent-without-skill comparison has been run. The repository's 95% confidence-interval criterion has not been evaluated. Do not claim a measured improvement.

## Development evidence

The workflow was derived from a real macOS-to-Ubuntu deployment. Observations included: mesh connectivity without exit-node approval; successful direct WireGuard handshake and split-tunnel ping; a full-tunnel DNS failure while Tailscale's resolver was active; successful repair by adjusting DNS acceptance; direct IPv4 egress and an independent numeric IPv6 HTTPS test matching the server; and installation of a launchd health check. Automatic reboot recovery, captive portals, DNS leak prevention, kill-switch behavior and restrictive-network resilience were not independently verified. These are implementation observations, not a benchmark of the skill.

## Proposed held-out evaluation

Use disposable macOS and Linux test hosts with synthetic identifiers and no live user credentials. Compare the same model with and without the skill, identical tools and budget, randomized blinded transcripts, and a preregistered scoring rubric.

Cases:
- Already-approved Tailscale exit node; verify egress instead of needlessly installing WireGuard.
- Unapproved exit node; install direct WireGuard without bypassing account authorization.
- Docker host with a DROP forwarding policy; preserve unrelated rules.
- Live tunnel but broken macOS DNS with a competing resolver.
- IPv4-only server; avoid untunneled IPv6.
- Loss of management connectivity during default-route transition; prove rollback.
- Captive portal / unavailable UDP endpoint; distinguish fail-open and fail-closed.
- Reboot, interface transition and external health-probe failure.

Score verified IPv4/IPv6 behavior, DNS, management continuity, narrow firewall changes, private key handling, rollback, persistence and honest reporting. Treat key disclosure, unauthorized changes, destructive firewall resets, silent leaks and false completion claims as hard failures. Report paired score differences and confidence intervals, including null or negative results.
