# 89. Declare Glue encryption settings

`MOOLE_CR_AWS_99` | CKV_AWS_99 | HIGH | RECOMMENDATION

A Glue security configuration defines encryption for S3 output, CloudWatch logs, and job bookmarks. Declare supported encryption modes for each component.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF89_TP01](CF89_TP01.yaml) | TP_baseline | Finding | Direct configuration | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_TP02](CF89_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_TP03](CF89_TP03.yaml) | TP_baseline | Finding | Parameter default | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_TP04](CF89_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_TP05](CF89_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_TN01](CF89_TN01.yaml) | TN_baseline | No finding | Direct configuration | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_TN02](CF89_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_TN03](CF89_TN03.yaml) | TN_baseline | No finding | Parameter default | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_TN04](CF89_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_TN05](CF89_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_FP01](CF89_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF89_FP02](CF89_FP02.yaml) | FP_challenge | No finding | Glue encryption categories | SSE-S3 encrypts S3 output without requiring a customer KMS key. |
| [CF89_FP03](CF89_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_FP04](CF89_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | CloudWatch logs, bookmarks and S3 output are encrypted. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF89_FP05](CF89_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_FN01](CF89_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_FN02](CF89_FN02.yaml) | FN_challenge | Finding | Glue encryption categories | Disabled bookmark encryption remains a gap despite encrypted logs and output. |
| [CF89_FN03](CF89_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_FN04](CF89_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | CloudWatch encryption is disabled in the Glue security configuration. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF89_FN05](CF89_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | CloudWatch encryption is disabled in the Glue security configuration. |
