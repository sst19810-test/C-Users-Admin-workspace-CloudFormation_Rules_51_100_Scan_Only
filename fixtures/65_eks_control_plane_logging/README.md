# 65. Ensure Amazon EKS audit control-plane logging is enabled

`MOOLE_CR_AWS_37` | CKV_AWS_37 | LOW | RECOMMENDATION

EKS audit logs record Kubernetes API activity, helping teams investigate access and changes to a cluster. This recommendation checks that Logging.ClusterLogging.EnabledTypes includes audit. Standard clusters with missing logging, an explicit list without audit, or malformed logging settings are flagged. Unresolved settings remain unknown. Enable audit logging to maintain a useful record of important administrative and application activity.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF65_TP01](CF65_TP01.yaml) | TP_baseline | Finding | Direct configuration | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_TP02](CF65_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_TP03](CF65_TP03.yaml) | TP_baseline | Finding | Parameter default | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_TP04](CF65_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_TP05](CF65_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_TN01](CF65_TN01.yaml) | TN_baseline | No finding | Direct configuration | Kubernetes audit logs are enabled. |
| [CF65_TN02](CF65_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | Kubernetes audit logs are enabled. |
| [CF65_TN03](CF65_TN03.yaml) | TN_baseline | No finding | Parameter default | Kubernetes audit logs are enabled. |
| [CF65_TN04](CF65_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | Kubernetes audit logs are enabled. |
| [CF65_TN05](CF65_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | Kubernetes audit logs are enabled. |
| [CF65_FP01](CF65_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF65_FP02](CF65_FP02.yaml) | FP_challenge | No finding | Audit log category | Audit logs are enabled alongside another log category. |
| [CF65_FP03](CF65_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | Kubernetes audit logs are enabled. |
| [CF65_FP04](CF65_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | Kubernetes audit logs are enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF65_FP05](CF65_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | Kubernetes audit logs are enabled. |
| [CF65_FN01](CF65_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_FN02](CF65_FN02.yaml) | FN_challenge | Finding | Audit log category | Other control-plane log categories do not replace audit logs. |
| [CF65_FN03](CF65_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_FN04](CF65_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | API logs are enabled but Kubernetes audit logs are missing. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF65_FN05](CF65_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | API logs are enabled but Kubernetes audit logs are missing. |
