<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-STUDIO — repository foundation
-->

# Decision: keep the quantum Studio vertical in SCPN QC Studio

## Context

Interactive views change often and depend on the Studio platform; the libraries they display must not depend on them. A separate vertical that reads evidence by digest keeps views honest about what they show and keeps the libraries free of interface code.

## Decision

**What SCPN QC Studio owns:**

- view definition;
- evidence binding;
- annotation;
- export provenance.

**What it imports:** only the public interfaces of the stable members and the Studio platform contract.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| the Studio platform | SCPN Studio |
| evidence packs | QPU Result Pack |
| execution | SCPN QC HAL |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Views read evidence by digest and invalidate on change.
- No library imports Studio code.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.
