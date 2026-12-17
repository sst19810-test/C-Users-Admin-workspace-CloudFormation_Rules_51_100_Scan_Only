# 99. Ensure IAM policies do not allow privilege escalation

`MOOLE_CR_AWS_286` | CKV_AWS_286 | HIGH | SECURITY_FINDING

Detects IAM policy permissions associated with potential privilege-escalation techniques using Cloudsplaining. Findings consider supported policy constraints and do not prove that privilege escalation is exploitable in the deployed AWS account.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF99_TP01](CF99_TP01.yaml) | TP_baseline | Finding | Direct configuration | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_TP02](CF99_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_TP03](CF99_TP03.yaml) | TP_baseline | Finding | Parameter default | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_TP04](CF99_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_TP05](CF99_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_TN01](CF99_TN01.yaml) | TN_baseline | No finding | Direct configuration | The policy grants only the unrelated bucket-listing action. |
| [CF99_TN02](CF99_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The policy grants only the unrelated bucket-listing action. |
| [CF99_TN03](CF99_TN03.yaml) | TN_baseline | No finding | Parameter default | The policy grants only the unrelated bucket-listing action. |
| [CF99_TN04](CF99_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The policy grants only the unrelated bucket-listing action. |
| [CF99_TN05](CF99_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The policy grants only the unrelated bucket-listing action. |
| [CF99_FP01](CF99_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF99_FP02](CF99_FP02.yaml) | FP_challenge | No finding | Later grant or effective explicit Deny | An unconditional matching Deny removes the grant for this control. |
| [CF99_FP03](CF99_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The policy grants only the unrelated bucket-listing action. |
| [CF99_FP04](CF99_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The policy grants only the unrelated bucket-listing action. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF99_FP05](CF99_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The policy grants only the unrelated bucket-listing action. |
| [CF99_FN01](CF99_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_FN02](CF99_FN02.yaml) | FN_challenge | Finding | Later grant or effective explicit Deny | The dangerous grant occurs after an unrelated safe statement. |
| [CF99_FN03](CF99_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_FN04](CF99_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The policy permits creating a new managed-policy version without resource limits, an escalation path. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF99_FN05](CF99_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
