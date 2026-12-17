# 55. Ensure ECS Exec enabled workloads have session logging

`MOOLE_CR_AWS_223` | CKV_AWS_223 | LOW | RECOMMENDATION

ECS Exec session logs record commands and output for investigations. This rule checks clusters with services enabling ECS Exec. DEFAULT logging requires awslogs and a log group for each task container; OVERRIDE requires an S3 or CloudWatch destination. Missing recording is flagged. Services disabling ECS Exec are excluded from assessment.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF55_TP01](CF55_TP01.yaml) | TP_baseline | Finding | Direct configuration | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_TP02](CF55_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_TP03](CF55_TP03.yaml) | TP_baseline | Finding | Parameter default | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_TP04](CF55_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_TP05](CF55_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_TN01](CF55_TN01.yaml) | TN_baseline | No finding | Direct configuration | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_TN02](CF55_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_TN03](CF55_TN03.yaml) | TN_baseline | No finding | Parameter default | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_TN04](CF55_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_TN05](CF55_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_FP01](CF55_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF55_FP02](CF55_FP02.yaml) | FP_challenge | No finding | Default Exec log driver | DEFAULT Exec logging uses the linked container awslogs configuration. |
| [CF55_FP03](CF55_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_FP04](CF55_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF55_FP05](CF55_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_FN01](CF55_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_FN02](CF55_FN02.yaml) | FN_challenge | Finding | Default Exec log driver | A container in the linked task has no awslogs driver for DEFAULT session logging. |
| [CF55_FN03](CF55_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_FN04](CF55_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | An ECS service enables Exec, but its cluster disables Exec session logging. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF55_FN05](CF55_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | An ECS service enables Exec, but its cluster disables Exec session logging. |
