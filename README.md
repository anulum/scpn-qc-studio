<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-STUDIO — repository foundation
-->

<p align="center">
  <img src="docs/assets/scpn_qc_studio_header.png" width="1280" alt="SCPN QC Studio — linked device, calibration and evidence views share one selected experiment">
</p>

# SCPN QC Studio

[![Repository correctness](https://github.com/anulum/scpn-qc-studio/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-qc-studio/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24981646.svg)](https://doi.org/10.5281/zenodo.24981646)

SCPN QC Studio is being built as the quantum vertical of SCPN Studio: interactive views of device capability, calibration, experiment results and the evidence beneath them, on the Studio platform contract. It covers:

- view definitions for devices, calibrations and results;
- bindings from each view to the evidence pack it shows;
- user annotations that survive a change of evidence;
- export provenance for everything a user takes out of a view.

SCPN QC Studio is part of the **SCPN Quantum Computing Systems** group (SCPN-QUANTUM-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/scpn-quantum-control/blob/main/docs/ecosystem.md) shows the group's repositories, their dependencies and where this repository sits.

**What this checkout holds:** repository validation tooling and documentation only. Full foundation qualification is in progress.

There is no serve or export command, no registered record format, and no view, annotation or export.

**What does not exist yet:**

- a view or its CI;
- an evidence binding or annotation record;
- an export;
- a registered record schema;
- any source moved from SCPN Quantum Control.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| View definition | One view of a device, calibration or result and what it reads |
| Evidence binding | The evidence pack a view shows, by digest |
| Annotation | A user note kept across evidence changes |
| Export provenance | What was exported, from which evidence, when |

**Static imports:** only the public interfaces of the stable members and the Studio platform contract. A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

**Records read without importing their code:**

| Source | Records consumed |
|---|---|
| SCPN Quantum Control releases | existing Studio views and exports at a pinned release, by digest, for parity checks |

**Downstream:** Studio users; nothing in the group imports it.

**Explicit non-claims and operating boundaries:**

- When the evidence beneath a view is withdrawn or replaced, the view is invalidated; annotations and export provenance are kept.
- Views show evidence; they do not create it.
- Accessibility is tested with a real browser and accessible names.
- Source moves here from SCPN Quantum Control only through a reviewed, history-preserving extraction with a written rollback plan.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every view will be tested in a real browser by accessible name, including the withdrawal or replacement of its evidence pack during a session.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

Every release's source archive is deposited on Zenodo under the concept DOI [10.5281/zenodo.24981646](https://doi.org/10.5281/zenodo.24981646), which resolves to the newest version.

**Not claimed:**

- a hosted service or a released package;
- a public CI status;
- a view, an annotation or an export.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-12-02. Requests for permission: contact the
rightsholder through the contact listed in this repository.
