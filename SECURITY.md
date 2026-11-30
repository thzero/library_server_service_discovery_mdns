# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 0.19.x | Yes |
| Older | No |

Only the latest minor release receives security fixes. Upgrade before reporting.

## Reporting a vulnerability

Do not open a public issue for a security problem.

Report it privately through [GitHub security advisories](https://github.com/thzero/library_server_service_discovery_mdns/security/advisories/new). Include:

- the version of `@thzero/library_server_service_discovery_mdns` affected
- a description of the problem and its impact
- steps or code to reproduce it

You should get an acknowledgment within 7 days. Once a fix is released the advisory is published with credit to the reporter, unless you ask otherwise.

## Deployment notes

- The service advertises only when `dns.local` is set.
- mDNS advertises the service name, port and TXT records to every host on the local network. Do not put secrets in TXT records, and do not use it on untrusted networks.
