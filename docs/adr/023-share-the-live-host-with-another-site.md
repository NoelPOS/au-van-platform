# ADR-023: Share the Live Host with Another Site

## Status

Accepted. Supersedes [ADR-015](015-live-demo-on-an-ec2-host.md)'s choice of a dedicated instance in `ap-southeast-1`; the rest of ADR-015 stands.

## Context

The AWS credits that paid for the live host ran out on 2026-12-07. The owner runs a second site, VetMiMi, on its own `t4g.small` in `ap-southeast-2`. AWS's t4g free trial gives an account 750 instance hours a month, enough for one instance, so two instances paid for one of them. The November bill was $25.73 for both hosts; one host costs about $5.60 a month (its disk and public address) while the trial lasts.

Both stacks fit on one host: in December 2026 AU-Van's containers used about 490 MB and VetMiMi's about 235 MB of the 1.8 GB.

## Options considered

- **Keep two instances.** About $20 a month more. Rejected.
- **Move VetMiMi onto AU-Van's host.** VetMiMi's host is managed by Terraform, with alarms, backups to S3, images in ECR and a TURN server bound to its address, all in `ap-southeast-2`. Rejected as the larger and riskier move.
- **Move AU-Van onto VetMiMi's host.** Chosen. AU-Van's data is small and its host is outside Terraform.

## Decision

AU-Van runs beside VetMiMi on VetMiMi's instance in `ap-southeast-2`. VetMiMi's Caddy owns ports 80 and 443, holds the certificate for `auvan.duckdns.org`, and forwards to AU-Van's Caddy over a Docker network named `shared-edge`, where AU-Van's Caddy is `auvan-proxy`. AU-Van's other containers stay off that network, so their service names (`web`, `api`) never collide with VetMiMi's.

The server opts in with `SHARED_HOST=true` in `/opt/au-van/.env`; `deploy/deploy.sh` then layers `compose.shared-host.yaml`, which removes AU-Van's published ports, swaps in a plain-HTTP Caddyfile and lowers memory limits. Without the flag the stack is unchanged.

## Consequences

- One host is a single point of failure for both sites, and AU-Van's deploys build Gradle and Vite on the machine that serves VetMiMi. The memory limits, swap and a build-cache prune at each deploy keep that from starving VetMiMi; moving the builds to CI would remove it.
- AU-Van is served from Sydney rather than Singapore, adding roughly 90 ms for users in Thailand.
- VetMiMi's Caddyfile imports every `sites/*.caddy` file beside it; `auvan.caddy` there is server state, not in either repository.
- The server pulls AU-Van over `https://`, since the repository is public; ADR-015's read-only deploy key is not used on this host.
