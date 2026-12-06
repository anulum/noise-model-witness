<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
NOISE-MODEL-WITNESS — repository foundation
-->

# Noise Model Witness

Noise Model Witness is being built as an independent evidence tool that certifies the distance between a noise model and a real device against pre-registered tolerances. Its current executable surface is repository validation tooling. It has no certify or compare command, no registered record format and no noise-model certificate.

Tolerances are registered before the data, and a different epoch or unmatched observable cannot produce a score.

Noise Model Witness is part of the **SCPN Quantum Computing Systems** group (SCPN-QUANTUM-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/scpn-quantum-control/blob/main/docs/ecosystem.md) shows the group's repositories, their dependencies and where this repository sits.

Read [Architecture](ARCHITECTURE.md), [validation tooling](validation-tooling.md), [data boundaries](THREAT_MODEL.md) and the [repository boundary decision](adr/0001-repository-boundary.md).
