# 85. Ensure Amazon EMR security configuration encrypts local disks

`MOOLE_CR_AWS_349` | CKV_AWS_349 | MEDIUM | SECURITY_FINDING

This rule identifies Amazon EMR security configurations that do not enable local-disk encryption, potentially leaving locally stored processing data without the intended encryption-at-rest protection. It verifies the declared at-rest setting, local-disk configuration, and required AWS KMS or custom provider details without evaluating separate Amazon S3 or EBS encryption settings.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF85_TP01](CF85_TP01.yaml) | TP_baseline | Finding | Direct configuration | EMR encryption at rest is disabled. |
| [CF85_TP02](CF85_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | EMR encryption at rest is disabled. |
| [CF85_TP03](CF85_TP03.yaml) | TP_baseline | Finding | Parameter default | EMR encryption at rest is disabled. |
| [CF85_TP04](CF85_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template for the encryption key or certificate location | EMR encryption at rest is disabled. |
| [CF85_TP05](CF85_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | EMR encryption at rest is disabled. |
| [CF85_TN01](CF85_TN01.yaml) | TN_baseline | No finding | Direct configuration | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_TN02](CF85_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_TN03](CF85_TN03.yaml) | TN_baseline | No finding | Parameter default | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_TN04](CF85_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template for the encryption key or certificate location | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_TN05](CF85_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_FP01](CF85_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF85_FP02](CF85_FP02.yaml) | FP_challenge | No finding | EMR provider or omitted flag | A valid linked key or custom encryption/certificate provider supplies the protection. |
| [CF85_FP03](CF85_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_FP04](CF85_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | EMR local-disk encryption is enabled with a KMS key. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF85_FP05](CF85_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_FN01](CF85_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value for the encryption key or certificate location | EMR encryption at rest is disabled. |
| [CF85_FN02](CF85_FN02.yaml) | FN_challenge | Finding | EMR provider or omitted flag | An omitted required encryption flag or disabled outer encryption remains noncompliant. |
| [CF85_FN03](CF85_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | EMR encryption at rest is disabled. |
| [CF85_FN04](CF85_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | EMR encryption at rest is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF85_FN05](CF85_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | EMR encryption at rest is disabled. |
