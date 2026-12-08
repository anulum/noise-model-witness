<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
NOISE-MODEL-WITNESS — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of Noise Model Witness is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Register.** Tolerances and the workload class are registered before the hardware data are seen.
2. **Pair.** The same circuits run on the model and on the device under one calibration identity.
3. **Measure.** Distances are computed on the declared observables, with uncertainty.
4. **Certify.** A certificate records the verdict per metric and the epoch table, including losses to a baseline.

## Ownership

**This project owns** the planned Noise Model Witness records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| execution and result packs | SCPN QC HAL and QPU Result Pack |
| simulation of noisy circuits | SCPN QC Sim |
| error mitigation | SCPN QC Mitigation |

## Interpretation

- **Registered first.** Tolerances exist before the data.
- **Losses shown.** A model losing to a baseline is a reported result.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
