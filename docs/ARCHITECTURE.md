<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-STUDIO — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| View definition | One view of a device, calibration or result and what it reads | The records a view reads |
| Evidence binding | The evidence pack a view shows, by digest | Pack digest and validity |
| Annotation | A user note kept across evidence changes | Annotation identity and the evidence it was made on |
| Export provenance | What was exported, from which evidence, when | Source digests of every export |

## Isolation

- **Read-only on evidence.** Views never write evidence.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `scpn_qc_studio.view_definition.v1`
- `scpn_qc_studio.evidence_binding.v1`
- `scpn_qc_studio.annotation.v1`
- `scpn_qc_studio.export_provenance.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
