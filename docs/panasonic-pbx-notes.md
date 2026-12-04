# Panasonic PBX configuration notes

## Evidence and scope

The direct Cisco-to-Panasonic deployment does not use Issabel. Four frames from a field recording show the Panasonic **KX-NS500 Web Maintenance Console**. The engineer also reports using this integration approach on KX-TDA100/200/600 and KX-TDE100/200/600. The screenshots are evidence of an NS500 configuration example, not proof of identical settings on every model or that this exact NS500 was paired with the supplied Cisco backup. No full Panasonic export or call traces were supplied. Values visible during editing are not proof that changes were saved or tested.

## Outbound configuration (NS500 screenshot evidence)

### 1. Numbering Plan — Main — Features

Menu reference: `2-6-1` (System > Numbering Plan > Main).

- Operator Call: `0`.
- Idle Line Access (Local Access): `9`.
- Trunk Group Access: appears to be `7` (image is slightly blurred).
- TIE Line Access: blank in the frame.

![Numbering plan](screenshots/01-numbering-plan.png)

### 2. Quick Dial

Menu reference: `2-6-2` (System > Numbering Plan > Quick Dial).

Quick Dialing 1 maps `8` to `708`. If the trunk-group access code is `7`, `708` means group access plus group `08`. This is a plausible shortcut to a dedicated PRI group. The physical trunk-to-group assignment is not shown.

![Quick dial](screenshots/02-quick-dial.png)

### 3. Local Access Priority

Menu reference: `3-1-2` (Group > Trunk Group > Local Access Priority).

The eighth priority row appears blank while group numbers 7 and 9 are visible in adjacent rows. This is consistent with excluding group 08 from ordinary local access and selecting it via the dedicated shortcut, but the complete priority table and actual group membership are not available.

![Local access priority](screenshots/03-local-access-priority.png)

### 4. Dialling Plan

Menu reference: `3-1-4` (Group > Trunk Group > Dialling Plan).

Table 1 shows patterns beginning with `01`, `0N` and `N`, followed by X wildcard characters. The exact wildcard counts are not transcribed because of image clarity. All three populated rows show zero removed digits and blank added-number fields. Thus no digit modification is configured in these visible rows. Assignment of this table to the PRI group and its actual use are not shown. This is the trunk-group dialling plan, not evidence that ARS was enabled.

![Dialling plan](screenshots/04-dialling-plan.png)

## Inbound configuration (engineer-reported, not shown in screenshots)

- Review PRI card CO mode, clock synchronization and link state.
- In CO & Incoming Call > DIL Table & Port Settings (`10-2` on NS500), select DDI/DID as the incoming distribution method for the relevant PRI trunk.
- In CO & Incoming Call > DDI / DID Table (`10-3`), associate the received DID with the destination extension.
- Check that the received called-number format matches the DID table and verify the applicable time-mode destination.

The exact DID, extension, clock configuration, port assignment and saved configuration are not available. Menu numbers above are reference paths from the NS500 programming manual; TDA/TDE menus may vary.

## End-to-end call flow

Likely outbound shortcut: extension dials `8` → Quick Dial `708` → inferred trunk group 08 → PRI (if assigned to group 08) → Cisco VoIP dial peer 11 (`.T`) → provider SBC. Verify the actual called digits delivered to Cisco; the PBX access code is not necessarily sent over PRI.

Inbound: provider SBC → Cisco POTS dial peer 1 → E1 PRI → Panasonic DDI/DID mapping → destination extension (reported workflow).

## Reference

[Panasonic KX-NS500 PC Programming Manual](https://www.manualslib.com/manual/1224893/Panasonic-Kx-Ns500.html) — numbering plan, quick dial, local access priority, dialling plan and incoming distribution. Screenshots are cropped to remove browser and phone UI metadata. Obtain permission before publishing customer-derived material.
