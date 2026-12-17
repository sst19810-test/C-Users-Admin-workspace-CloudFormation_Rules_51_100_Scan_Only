# 92. Ensure declared GuardDuty detectors are enabled

`MOOLE_CR_AWS_238` | CKV_AWS_238 | MEDIUM | RECOMMENDATION

GuardDuty detectors monitor suspicious activity in their configured AWS account and Region. This rule checks the required Enable property on each declared detector. True passes and false is flagged. Parameter values and resource conditions are evaluated. Keep detectors enabled so the selected account and Region participate in GuardDuty threat monitoring.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF92_TP01](CF92_TP01.yaml) | TP_baseline | Finding | Direct configuration | The GuardDuty detector is disabled. |
| [CF92_TP02](CF92_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The GuardDuty detector is disabled. |
| [CF92_TP03](CF92_TP03.yaml) | TP_baseline | Finding | Parameter default | The GuardDuty detector is disabled. |
| [CF92_TP04](CF92_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The GuardDuty detector is disabled. |
| [CF92_TP05](CF92_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The GuardDuty detector is disabled. |
| [CF92_TN01](CF92_TN01.yaml) | TN_baseline | No finding | Direct configuration | The GuardDuty detector is enabled. |
| [CF92_TN02](CF92_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The GuardDuty detector is enabled. |
| [CF92_TN03](CF92_TN03.yaml) | TN_baseline | No finding | Parameter default | The GuardDuty detector is enabled. |
| [CF92_TN04](CF92_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The GuardDuty detector is enabled. |
| [CF92_TN05](CF92_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The GuardDuty detector is enabled. |
| [CF92_FP01](CF92_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF92_FP02](CF92_FP02.yaml) | FP_challenge | No finding | Detector versus protection plan | The detector and its S3 protection data source are enabled. |
| [CF92_FP03](CF92_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The GuardDuty detector is enabled. |
| [CF92_FP04](CF92_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The GuardDuty detector is enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF92_FP05](CF92_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The GuardDuty detector is enabled. |
| [CF92_FN01](CF92_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The GuardDuty detector is disabled. |
| [CF92_FN02](CF92_FN02.yaml) | FN_challenge | Finding | Detector versus protection plan | Enabling a data source does not enable the disabled detector. |
| [CF92_FN03](CF92_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The GuardDuty detector is disabled. |
| [CF92_FN04](CF92_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The GuardDuty detector is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF92_FN05](CF92_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The GuardDuty detector is disabled. |
