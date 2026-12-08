<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-STUDIO — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of SCPN QC Studio is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Select.** A user selects one experiment; linked views read the same evidence.
2. **Bind.** Each view binds to the evidence pack it shows, by digest.
3. **Annotate.** User notes are kept with the evidence they were made on.
4. **Export.** Exports carry the digests of their evidence; withdrawn evidence invalidates the view.

## Ownership

**This project owns** the planned SCPN QC Studio records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| the Studio platform | SCPN Studio |
| evidence packs | QPU Result Pack |
| execution | SCPN QC HAL |

## Interpretation

- **Stale is visible.** A view whose evidence changed says so.
- **Annotations survive.** User work is kept across evidence changes.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
