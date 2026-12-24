# Premature coronary artery disease (PCAD) clinical identification model

[Download analysis code v1.0.1](https://github.com/tangdandan-max/PCAD-Clinical-Prediction/raw/refs/heads/main/PCAD-release-v1.0.1.zip) · [Open the research calculator](https://tangdandan-max.github.io/PCAD-Clinical-Prediction/)

This repository accompanies a single-center retrospective case–control study of 1,492 patients undergoing coronary angiography. The model estimates the probability of PCAD in the study setting. It has undergone internal validation only. The calculator is a research demonstration and is not intended for clinical decisions.

## Reproduce the analysis

Download **PCAD-release-v1.0.1.zip** and extract the archive. Read the enclosed `README.md` or `使用说明.md` for setup and analysis instructions. The archive contains R and Python scripts, figure and table templates, environment information, the fitted inference parameters, a local Shiny application, the browser application and a synthetic example. Patient records and individual predictions are excluded. Full analysis requires approved access to the controlled inputs described in `docs/DATA_ACCESS.md`.

Version 1.0.1 aligns decision-curve thresholds, figure labels, supplementary table numbering and hyperparameter reporting with the revised manuscript. The training split and prediction weights are unchanged. Use v1.0.1 for the revised manuscript. Version 1.0.0 is retained for historical reference.

**SHA-256** of `PCAD-release-v1.0.1.zip`

```text
9fa379df7b20749c67b3eee66acc70635e4ae7220fcea16e67153c87dd2c1133
```
