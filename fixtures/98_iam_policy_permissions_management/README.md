# 98. Ensure IAM policies do not allow permissions management without constraints

`MOOLE_CR_AWS_289` | CKV_AWS_289 | MEDIUM | RECOMMENDATION

Identifies IAM policies granting broadly scoped permissions-management capabilities using Cloudsplaining's analysis. These permissions may allow modification of access controls or resource policies. This is a least-privilege hardening recommendation and does not establish that privilege escalation or unauthorized access has occurred.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF98_TP01](CF98_TP01.yaml) | TP_baseline | Finding | Direct configuration | The policy allows changing user policy attachments without resource limits. |
| [CF98_TP02](CF98_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The policy allows changing user policy attachments without resource limits. |
| [CF98_TP03](CF98_TP03.yaml) | TP_baseline | Finding | Parameter default | The policy allows changing user policy attachments without resource limits. |
| [CF98_TP04](CF98_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The policy allows changing user policy attachments without resource limits. |
| [CF98_TP05](CF98_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The policy allows changing user policy attachments without resource limits. |
| [CF98_TN01](CF98_TN01.yaml) | TN_baseline | No finding | Direct configuration | The policy grants only the unrelated bucket-listing action. |
| [CF98_TN02](CF98_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The policy grants only the unrelated bucket-listing action. |
| [CF98_TN03](CF98_TN03.yaml) | TN_baseline | No finding | Parameter default | The policy grants only the unrelated bucket-listing action. |
| [CF98_TN04](CF98_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The policy grants only the unrelated bucket-listing action. |
| [CF98_TN05](CF98_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The policy grants only the unrelated bucket-listing action. |
| [CF98_FP01](CF98_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF98_FP02](CF98_FP02.yaml) | FP_challenge | No finding | Later grant or effective explicit Deny | An unconditional matching Deny removes the grant for this control. |
| [CF98_FP03](CF98_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The policy grants only the unrelated bucket-listing action. |
| [CF98_FP04](CF98_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The policy grants only the unrelated bucket-listing action. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF98_FP05](CF98_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The policy grants only the unrelated bucket-listing action. |
| [CF98_FN01](CF98_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The policy allows changing user policy attachments without resource limits. |
| [CF98_FN02](CF98_FN02.yaml) | FN_challenge | Finding | Later grant or effective explicit Deny | The dangerous grant occurs after an unrelated safe statement. |
| [CF98_FN03](CF98_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The policy allows changing user policy attachments without resource limits. |
| [CF98_FN04](CF98_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The policy allows changing user policy attachments without resource limits. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF98_FN05](CF98_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The policy allows changing user policy attachments without resource limits. |
