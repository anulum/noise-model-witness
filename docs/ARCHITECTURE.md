<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
NOISE-MODEL-WITNESS — repository foundation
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
| Certificate | The distance between a model and a device for one workload class, with a verdict per metric | Model, device, workload and tolerance identities |
| Workload class | A versioned family of circuits and the observables compared | Circuit family and observables |
| Paired circuit set | The same circuits on the model and on the device | Matched circuit and calibration identity |
| Tolerance reference | Tolerances registered before the hardware data are seen | Registration time before data |
| Epoch table | Whether the distance holds across calibration epochs | One row per epoch |

## Isolation

- **Matched identity.** Model and device runs share one circuit and calibration identity.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `noise_model_witness.certificate.v1`
- `noise_model_witness.workload_class.v1`
- `noise_model_witness.paired_circuit_set.v1`
- `noise_model_witness.tolerance_reference.v1`
- `noise_model_witness.epoch_table.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
