# 84. Ensure EMR Security Configuration Enables Encryption in Transit

`MOOLE_CR_AWS_351` | CKV_AWS_351 | MEDIUM | SECURITY_FINDING

Identify EMR security configurations that do not enable encryption in transit.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF84_TP01](CF84_TP01.yaml) | TP_baseline | Finding | Direct configuration | EMR transport encryption is disabled. |
| [CF84_TP02](CF84_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | EMR transport encryption is disabled. |
| [CF84_TP03](CF84_TP03.yaml) | TP_baseline | Finding | Parameter default | EMR transport encryption is disabled. |
| [CF84_TP04](CF84_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template for the encryption key or certificate location | EMR transport encryption is disabled. |
| [CF84_TP05](CF84_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | EMR transport encryption is disabled. |
| [CF84_TN01](CF84_TN01.yaml) | TN_baseline | No finding | Direct configuration | EMR transport encryption is enabled with certificate configuration. |
| [CF84_TN02](CF84_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | EMR transport encryption is enabled with certificate configuration. |
| [CF84_TN03](CF84_TN03.yaml) | TN_baseline | No finding | Parameter default | EMR transport encryption is enabled with certificate configuration. |
| [CF84_TN04](CF84_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template for the encryption key or certificate location | EMR transport encryption is enabled with certificate configuration. |
| [CF84_TN05](CF84_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | EMR transport encryption is enabled with certificate configuration. |
| [CF84_FP01](CF84_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF84_FP02](CF84_FP02.yaml) | FP_challenge | No finding | EMR provider or omitted flag | A valid linked key or custom encryption/certificate provider supplies the protection. |
| [CF84_FP03](CF84_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | EMR transport encryption is enabled with certificate configuration. |
| [CF84_FP04](CF84_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | EMR transport encryption is enabled with certificate configuration. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF84_FP05](CF84_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | EMR transport encryption is enabled with certificate configuration. |
| [CF84_FN01](CF84_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value for the encryption key or certificate location | EMR transport encryption is disabled. |
| [CF84_FN02](CF84_FN02.yaml) | FN_challenge | Finding | EMR provider or omitted flag | An omitted required encryption flag or disabled outer encryption remains noncompliant. |
| [CF84_FN03](CF84_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | EMR transport encryption is disabled. |
| [CF84_FN04](CF84_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | EMR transport encryption is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF84_FN05](CF84_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | EMR transport encryption is disabled. |
