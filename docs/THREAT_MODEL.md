<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-STUDIO — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- evidence packs;
- user annotations;
- export requests.

They grant no authority to:

- show withdrawn evidence as current;
- write evidence;
- drop a user annotation.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| Withdrawn evidence still shown as current | Views bind by digest and invalidate on withdrawal or replacement |
| An export without its source | Every export carries its evidence digests |
| A view unusable without a pointer | Views are tested by accessible name in a real browser |

## Residuals named, not removed

- **Platform changes.** A view holds for the Studio platform contract version it was tested with.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
