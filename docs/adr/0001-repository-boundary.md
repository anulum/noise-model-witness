<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
NOISE-MODEL-WITNESS — repository foundation
-->

# Decision: keep independent noise-model validation in Noise Model Witness

## Context

Noise models are often judged on data chosen after the fact, or on a different calibration than the one they claim to represent. An independent tool that registers tolerances first and pairs circuits by calibration identity makes model validity a checked, dated claim.

## Decision

**What Noise Model Witness owns:**

- certificate;
- workload class;
- paired circuit set;
- tolerance reference;
- epoch table.

**What it imports:** none from the group's other repositories; it reads their public records by digest.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| execution and result packs | SCPN QC HAL and QPU Result Pack |
| simulation of noisy circuits | SCPN QC Sim |
| error mitigation | SCPN QC Mitigation |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Tolerances are registered before the data.
- Certificates are dated and tied to calibration epochs.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.
