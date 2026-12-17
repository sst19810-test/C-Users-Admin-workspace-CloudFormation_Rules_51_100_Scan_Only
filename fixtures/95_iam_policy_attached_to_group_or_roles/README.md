# 95. Attach IAM policies through groups or roles

`MOOLE_CR_AWS_40` | CKV_AWS_40 | MEDIUM | RECOMMENDATION

Direct attachment to individual users makes permission reviews harder. A nonempty Users list declares a direct user attachment.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF95_TP01](CF95_TP01.yaml) | TP_baseline | Finding | Direct configuration | The identity policy is attached directly to an IAM user. |
| [CF95_TP02](CF95_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The identity policy is attached directly to an IAM user. |
| [CF95_TP03](CF95_TP03.yaml) | TP_baseline | Finding | Parameter default | The identity policy is attached directly to an IAM user. |
| [CF95_TP04](CF95_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The identity policy is attached directly to an IAM user. |
| [CF95_TP05](CF95_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The identity policy is attached directly to an IAM user. |
| [CF95_TN01](CF95_TN01.yaml) | TN_baseline | No finding | Direct configuration | The policy is attached to a role and has no direct user attachment. |
| [CF95_TN02](CF95_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The policy is attached to a role and has no direct user attachment. |
| [CF95_TN03](CF95_TN03.yaml) | TN_baseline | No finding | Parameter default | The policy is attached to a role and has no direct user attachment. |
| [CF95_TN04](CF95_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The policy is attached to a role and has no direct user attachment. |
| [CF95_TN05](CF95_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The policy is attached to a role and has no direct user attachment. |
| [CF95_FP01](CF95_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF95_FP02](CF95_FP02.yaml) | FP_challenge | No finding | Group versus user attachment | The policy attaches only to a group. |
| [CF95_FP03](CF95_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The policy is attached to a role and has no direct user attachment. |
| [CF95_FP04](CF95_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The policy is attached to a role and has no direct user attachment. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF95_FP05](CF95_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The policy is attached to a role and has no direct user attachment. |
| [CF95_FN01](CF95_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The identity policy is attached directly to an IAM user. |
| [CF95_FN02](CF95_FN02.yaml) | FN_challenge | Finding | Group versus user attachment | Adding a group attachment does not remove the direct user attachment. |
| [CF95_FN03](CF95_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The identity policy is attached directly to an IAM user. |
| [CF95_FN04](CF95_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The identity policy is attached directly to an IAM user. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF95_FN05](CF95_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The identity policy is attached directly to an IAM user. |
