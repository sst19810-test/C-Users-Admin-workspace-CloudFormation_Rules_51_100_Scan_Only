# 93. Ensure IAM policy statements do not allow all actions on all resources

`MOOLE_CR_AWS_62` | CKV_AWS_62 | CRITICAL | SECURITY_FINDING

Unrestricted administrative policy statements can grant excessive access across AWS services and resources. This rule examines standalone and embedded IAM permission policies. Statements with explicit Effect Allow, Action *, and Resource * are flagged, including statements with conditions. Replace wildcard administrative grants with the actions and resources required by workloads.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF93_TP01](CF93_TP01.yaml) | TP_baseline | Finding | Direct configuration | An explicit Allow grants every action on every resource. |
| [CF93_TP02](CF93_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | An explicit Allow grants every action on every resource. |
| [CF93_TP03](CF93_TP03.yaml) | TP_baseline | Finding | Parameter default | An explicit Allow grants every action on every resource. |
| [CF93_TP04](CF93_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | An explicit Allow grants every action on every resource. |
| [CF93_TP05](CF93_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | An explicit Allow grants every action on every resource. |
| [CF93_TN01](CF93_TN01.yaml) | TN_baseline | No finding | Direct configuration | The policy allows a specific action rather than full administrative access. |
| [CF93_TN02](CF93_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The policy allows a specific action rather than full administrative access. |
| [CF93_TN03](CF93_TN03.yaml) | TN_baseline | No finding | Parameter default | The policy allows a specific action rather than full administrative access. |
| [CF93_TN04](CF93_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The policy allows a specific action rather than full administrative access. |
| [CF93_TN05](CF93_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The policy allows a specific action rather than full administrative access. |
| [CF93_FP01](CF93_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF93_FP02](CF93_FP02.yaml) | FP_challenge | No finding | Effect and conditional administrator grant | An explicit Deny does not grant administrative permissions. |
| [CF93_FP03](CF93_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The policy allows a specific action rather than full administrative access. |
| [CF93_FP04](CF93_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The policy allows a specific action rather than full administrative access. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF93_FP05](CF93_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The policy allows a specific action rather than full administrative access. |
| [CF93_FN01](CF93_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | An explicit Allow grants every action on every resource. |
| [CF93_FN02](CF93_FN02.yaml) | FN_challenge | Finding | Effect and conditional administrator grant | MFA restricts when full admin access applies; it does not reduce the granted actions or resources. |
| [CF93_FN03](CF93_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | An explicit Allow grants every action on every resource. |
| [CF93_FN04](CF93_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | An explicit Allow grants every action on every resource. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF93_FN05](CF93_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | An explicit Allow grants every action on every resource. |
