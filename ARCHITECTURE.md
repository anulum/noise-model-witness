<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
NOISE-MODEL-WITNESS — repository construction preview
-->
# Architecture

Compare noise-model predictions to matched observations and calibration epochs using independently readable result packs.

Source layout: `src/noise_model_witness`. Resolve runtime providers separately from the base package.

Attach a Q01 pack and calibration snapshot to a named simulator. Produce paired ideal/noisy/observed metrics within one measured epoch.

See [boundary decision](docs/adr/0001-repository-boundary.md).
