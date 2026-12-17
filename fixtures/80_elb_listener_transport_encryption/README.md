# 80. Ensure Classic Load Balancer client-facing listeners use encryption

`MOOLE_CR_AWS_376` | CKV_AWS_376 | MEDIUM | SECURITY_FINDING

Checks whether Classic Load Balancer client-facing listeners use HTTPS or SSL. HTTP and TCP listeners fail; unresolved listener protocols are unknown. Backend instance protocol, certificate validity, and cipher policy are outside this rule.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF80_TP01](CF80_TP01.yaml) | TP_baseline | Finding | Direct configuration | A client-facing listener accepts unencrypted HTTP. |
| [CF80_TP02](CF80_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | A client-facing listener accepts unencrypted HTTP. |
| [CF80_TP03](CF80_TP03.yaml) | TP_baseline | Finding | Parameter default | A client-facing listener accepts unencrypted HTTP. |
| [CF80_TP04](CF80_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | A client-facing listener accepts unencrypted HTTP. |
| [CF80_TP05](CF80_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | A client-facing listener accepts unencrypted HTTP. |
| [CF80_TN01](CF80_TN01.yaml) | TN_baseline | No finding | Direct configuration | The client-facing listener accepts HTTPS. |
| [CF80_TN02](CF80_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The client-facing listener accepts HTTPS. |
| [CF80_TN03](CF80_TN03.yaml) | TN_baseline | No finding | Parameter default | The client-facing listener accepts HTTPS. |
| [CF80_TN04](CF80_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The client-facing listener accepts HTTPS. |
| [CF80_TN05](CF80_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The client-facing listener accepts HTTPS. |
| [CF80_FP01](CF80_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF80_FP02](CF80_FP02.yaml) | FP_challenge | No finding | Frontend and backend protocols | SSL encrypts the frontend even when the backend uses TCP. |
| [CF80_FP03](CF80_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The client-facing listener accepts HTTPS. |
| [CF80_FP04](CF80_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The client-facing listener accepts HTTPS. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF80_FP05](CF80_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The client-facing listener accepts HTTPS. |
| [CF80_FN01](CF80_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | A client-facing listener accepts unencrypted HTTP. |
| [CF80_FN02](CF80_FN02.yaml) | FN_challenge | Finding | Frontend and backend protocols | A later client-facing listener accepts HTTP. |
| [CF80_FN03](CF80_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | A client-facing listener accepts unencrypted HTTP. |
| [CF80_FN04](CF80_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | A client-facing listener accepts unencrypted HTTP. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF80_FN05](CF80_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | A client-facing listener accepts unencrypted HTTP. |
