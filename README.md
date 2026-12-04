# Direct SIP-to-E1 PRI Gateway for Panasonic PBX

## Overview

Real-world SIP-to-PRI integration using a Cisco 2811 voice gateway, directly connecting a telecom SIP service to a legacy Panasonic PBX without an Issabel server in the call path. The engineer reports deploying this approach across Panasonic KX-TDA100/200/600 and KX-TDE100/200/600 systems. The included Cisco backup represents one reference configuration, not a separate verified backup for each model. Four field-recording screenshots additionally document a Panasonic KX-NS500 outbound configuration example; the exact relationship between that recording and the Cisco backup is not established.

## Topology

```mermaid
flowchart LR
    A[Telecom provider / SBC] <-->|SIP / RTP| B[Cisco 2811]
    B <-->|E1 PRI / NET5| C[Panasonic PBX]
    C <--> D[Extensions]
```

## Configuration highlights

| Component | Observed configuration |
|---|---|
| IP connectivity | Static WAN /30, host route to SBC, second Ethernet interface |
| E1 | Controller 0/0/0, NO-CRC4, PRI timeslots 1–31 |
| ISDN | NET5, network-side emulation, T310 1200, overlap receiving T302 5000, # terminator |
| Clock | No explicit controller clock-source line in supplied backup |
| SIP | UDP, early offer, G.711 μ-law/A-law, RTP-NTE |
| Outbound VoIP | Dial peer 11, destination pattern `.T`, explicit SBC target |
| Inbound to PBX | POTS dial peer 1, masked eight-digit DID prefix and `T`, forward all digits |

## Call flow

**Inbound:** Provider SBC → Cisco → POTS peer matching the destination number → E1 PRI → Panasonic DID routing → extension.

**Outbound:** Panasonic extension → outside-line access and PRI trunk-group selection → Cisco → matching VoIP peer → provider SBC. The NS500 screenshots show Quick Dial `8` → `708`, a likely shortcut to trunk group 08, local access priority, and dialling-plan entries with no digit modification. Actual PRI group membership, table assignment and provider authentication policy remain unverified. No explicit SIP registration credentials are present in the backup.

## Engineering work and challenges resolved

- Integrated SIP-based service with existing Panasonic TDA/TDE PBX systems.
- Diagnosed PRI link and signaling issues, including CO mode and clock synchronization at the PBX.
- Configured inbound DID destinations and reviewed outbound trunk group selection and dialing rules.
- Traced outbound routing from the PBX through PRI and Cisco to the telecom service.

These activities are engineer-reported; a full PBX export, incident traces and historical test records were not provided. See the [NS500 screenshot walkthrough](docs/panasonic-pbx-notes.md) for the observed outbound settings.

## Repository files

- [Cisco configuration](configs/cisco-2811.cfg) — sanitized historical IOS backup.
- [Panasonic PBX configuration notes](docs/panasonic-pbx-notes.md) — four cropped NS500 screenshots, observed outbound settings and reported inbound workflow; not a full export.
- [Troubleshooting](docs/troubleshooting.md) — reported fault categories and suggested diagnostic checks.
- [Security notes](docs/security-notes.md) — limitations and hardening considerations.

## Security and publication notes

This is a sanitized historical configuration, not a production-ready template. The Cisco 2811 / IOS 15.1 platform is legacy. Original management and voice settings are preserved for technical discussion, not endorsed as a secure baseline. Credentials, serial numbers and identifying addresses have been removed or replaced. Obtain permission to publish customer-derived material before making the repository public.

- Disable unencrypted management services where feasible, restrict management access, use SSH and appropriate authentication, and disable IP source routing. Validate compatibility with the deployed IOS version.
- Restrict SIP signaling and RTP to approved peers; review inbound dial-peer selection and broad dialing patterns to mitigate toll fraud.
- Use supported hardware/software for new production deployments. Do not copy these configurations into live equipment.

## References

- [Cisco IOS Voice Command Reference — destination-pattern](https://www.cisco.com/c/en/us/td/docs/ios/voice/command/reference/vr_book/vr_d1.html)
- [Cisco — Understand Matching Inbound/Outbound Dial Peers](https://www.cisco.com/c/en/us/support/docs/voice/call-routing-dial-plans/14074-in-dial-peer-match.html)
