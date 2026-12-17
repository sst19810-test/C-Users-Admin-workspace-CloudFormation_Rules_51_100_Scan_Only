# 87. Ensure AWS Global Accelerator flow logs are enabled

`MOOLE_CR_AWS_75` | CKV_AWS_75 | LOW | RECOMMENDATION

Detects AWS Global Accelerator configurations that do not establish enabled flow logging to a known non-empty Amazon S3 bucket. Missing or disabled configuration fails and unresolved values are unknown; prefix and delivery controls are not inspected.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF87_TP01](CF87_TP01.yaml) | TP_baseline | Finding | Direct configuration | Accelerator flow logging is disabled. |
| [CF87_TP02](CF87_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | Accelerator flow logging is disabled. |
| [CF87_TP03](CF87_TP03.yaml) | TP_baseline | Finding | Parameter default | Accelerator flow logging is disabled. |
| [CF87_TP04](CF87_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | Accelerator flow logging is disabled. |
| [CF87_TP05](CF87_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | Accelerator flow logging is disabled. |
| [CF87_TN01](CF87_TN01.yaml) | TN_baseline | No finding | Direct configuration | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_TN02](CF87_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_TN03](CF87_TN03.yaml) | TN_baseline | No finding | Parameter default | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_TN04](CF87_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_TN05](CF87_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_FP01](CF87_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF87_FP02](CF87_FP02.yaml) | FP_challenge | No finding | Flow-log default and destination reference | Logging is enabled and the bucket reference identifies the destination. |
| [CF87_FP03](CF87_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_FP04](CF87_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | Accelerator flow logging is enabled with a bucket and prefix. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF87_FP05](CF87_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_FN01](CF87_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | Accelerator flow logging is disabled. |
| [CF87_FN02](CF87_FN02.yaml) | FN_challenge | Finding | Flow-log default and destination reference | Omitted FlowLogsEnabled defaults to false. |
| [CF87_FN03](CF87_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | Accelerator flow logging is disabled. |
| [CF87_FN04](CF87_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | Accelerator flow logging is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF87_FN05](CF87_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | Accelerator flow logging is disabled. |
