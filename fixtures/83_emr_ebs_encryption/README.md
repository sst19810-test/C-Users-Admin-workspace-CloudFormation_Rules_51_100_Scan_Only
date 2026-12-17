# 83. Ensure EMR Security Configuration Enables EBS Encryption

`MOOLE_CR_AWS_350` | CKV_AWS_350 | MEDIUM | SECURITY_FINDING

Identify EMR security configurations without explicitly enabled EBS encryption.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF83_TP01](CF83_TP01.yaml) | TP_baseline | Finding | Direct configuration | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_TP02](CF83_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_TP03](CF83_TP03.yaml) | TP_baseline | Finding | Parameter default | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_TP04](CF83_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template for the encryption key or certificate location | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_TP05](CF83_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_TN01](CF83_TN01.yaml) | TN_baseline | No finding | Direct configuration | EMR EBS encryption is enabled with its KMS key. |
| [CF83_TN02](CF83_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | EMR EBS encryption is enabled with its KMS key. |
| [CF83_TN03](CF83_TN03.yaml) | TN_baseline | No finding | Parameter default | EMR EBS encryption is enabled with its KMS key. |
| [CF83_TN04](CF83_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template for the encryption key or certificate location | EMR EBS encryption is enabled with its KMS key. |
| [CF83_TN05](CF83_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | EMR EBS encryption is enabled with its KMS key. |
| [CF83_FP01](CF83_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF83_FP02](CF83_FP02.yaml) | FP_challenge | No finding | EMR provider or omitted flag | A valid linked key or custom encryption/certificate provider supplies the protection. |
| [CF83_FP03](CF83_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | EMR EBS encryption is enabled with its KMS key. |
| [CF83_FP04](CF83_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | EMR EBS encryption is enabled with its KMS key. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF83_FP05](CF83_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | EMR EBS encryption is enabled with its KMS key. |
| [CF83_FN01](CF83_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value for the encryption key or certificate location | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_FN02](CF83_FN02.yaml) | FN_challenge | Finding | EMR provider or omitted flag | An omitted required encryption flag or disabled outer encryption remains noncompliant. |
| [CF83_FN03](CF83_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_FN04](CF83_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | EMR EBS encryption is disabled while local-disk encryption remains configured. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF83_FN05](CF83_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | EMR EBS encryption is disabled while local-disk encryption remains configured. |
