# 54. Ensure ECR repository policies do not grant broad access to AWS principals

`MOOLE_CR_AWS_32` | CKV_AWS_32 | HIGH | SECURITY_FINDING

This rule identifies private Amazon ECR repository policies that grant overly broad access to AWS principals. Wildcard Allow statements can let authenticated principals outside the intended accounts or organization pull, push, or manage repository content when no effective identity, organization, account, or source restriction applies. The check evaluates named and wildcard principals, ECR actions, supported conditions, local IAM policy documents, and a narrow compensating-Deny pattern. It reports broad access by AWS principals, not anonymous public internet access, and does not prove that a policy was deployed or exercised.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF54_TP01](CF54_TP01.yaml) | TP_baseline | Finding | Direct configuration | The repository grants image retrieval to any principal. |
| [CF54_TP02](CF54_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The repository grants image retrieval to any principal. |
| [CF54_TP03](CF54_TP03.yaml) | TP_baseline | Finding | Parameter default | The repository grants image retrieval to any principal. |
| [CF54_TP04](CF54_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The repository grants image retrieval to any principal. |
| [CF54_TP05](CF54_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The repository grants image retrieval to any principal. |
| [CF54_TN01](CF54_TN01.yaml) | TN_baseline | No finding | Direct configuration | The repository grant names one trusted role. |
| [CF54_TN02](CF54_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The repository grant names one trusted role. |
| [CF54_TN03](CF54_TN03.yaml) | TN_baseline | No finding | Parameter default | The repository grant names one trusted role. |
| [CF54_TN04](CF54_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The repository grant names one trusted role. |
| [CF54_TN05](CF54_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The repository grant names one trusted role. |
| [CF54_FP01](CF54_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF54_FP02](CF54_FP02.yaml) | FP_challenge | No finding | Principal restriction versus HTTPS | The grant is limited to principals in the specified organization. |
| [CF54_FP03](CF54_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The repository grant names one trusted role. |
| [CF54_FP04](CF54_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The repository grant names one trusted role. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF54_FP05](CF54_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The repository grant names one trusted role. |
| [CF54_FN01](CF54_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The repository grants image retrieval to any principal. |
| [CF54_FN02](CF54_FN02.yaml) | FN_challenge | Finding | Principal restriction versus HTTPS | Requiring HTTPS does not restrict who receives the public grant. |
| [CF54_FN03](CF54_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The repository grants image retrieval to any principal. |
| [CF54_FN04](CF54_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The repository grants image retrieval to any principal. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF54_FN05](CF54_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The repository grants image retrieval to any principal. |
