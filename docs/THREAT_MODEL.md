<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
NOISE-MODEL-WITNESS — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- noise models and digital twins;
- device result packs;
- workload definitions.

They grant no authority to:

- set a tolerance after seeing the data;
- compare across calibration epochs;
- hide a loss to a baseline.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| A tolerance chosen after the data were seen | Tolerances are registered before the hardware data are read |
| Model and device compared across different epochs | Pairs share one calibration identity; a mismatch is refused |
| A losing case dropped | Every case is kept, including losses to a simple baseline |

## Residuals named, not removed

- **Drift.** A certificate is dated; device drift after its epochs is outside it.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
