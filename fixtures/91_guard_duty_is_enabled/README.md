# 91. Ensure GuardDuty organization policies enable foundational detection for their declared Regions and targets

`MOOLE2_CR_AWS_3` | CKV2_AWS_3 | MEDIUM | RECOMMENDATION

GuardDuty organization policies provide consistent threat detection for their selected accounts and organizational units. This rule checks policy attachments and requires foundational detection to be explicitly enabled in every declared default or Region-specific block. A policy may cover named Regions without a default block. Each Region-specific block must declare its own foundational setting because it replaces the default for that Region.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF91_TP01](CF91_TP01.yaml) | TP_baseline | Finding | Direct configuration | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_TP02](CF91_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_TP03](CF91_TP03.yaml) | TP_baseline | Finding | Parameter default | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_TP04](CF91_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_TP05](CF91_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_TN01](CF91_TN01.yaml) | TN_baseline | No finding | Direct configuration | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_TN02](CF91_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_TN03](CF91_TN03.yaml) | TN_baseline | No finding | Parameter default | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_TN04](CF91_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_TN05](CF91_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_FP01](CF91_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF91_FP02](CF91_FP02.yaml) | FP_challenge | No finding | Organization policy region overrides | Every declared region is explicitly enabled; this policy declares one region. |
| [CF91_FP03](CF91_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_FP04](CF91_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The attached organization policy enables foundational GuardDuty detection. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF91_FP05](CF91_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_FN01](CF91_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_FN02](CF91_FN02.yaml) | FN_challenge | Finding | Organization policy region overrides | A regional override disables foundational detection despite the enabled default. |
| [CF91_FN03](CF91_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_FN04](CF91_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The attached organization policy disables foundational GuardDuty detection. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF91_FN05](CF91_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The attached organization policy disables foundational GuardDuty detection. |
