# 70. Ensure all data stored in the ElastiCache Replication Group is securely encrypted at rest

`MOOLE_CR_AWS_29` | CKV_AWS_29 | MEDIUM | SECURITY_FINDING

ElastiCache storage encryption protects persisted cache data. This rule evaluates AtRestEncryptionEnabled, engine defaults, and configurations requiring encryption. Disabled encryption and omitted settings on new Redis OSS groups are flagged unless mandatory encryption applies. Omitted Valkey settings require review and require verification. Supported encryption settings or mandatory encryption satisfy the check.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF70_TP01](CF70_TP01.yaml) | TP_baseline | Finding | Direct configuration | Redis OSS encryption at rest is disabled. |
| [CF70_TP02](CF70_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | Redis OSS encryption at rest is disabled. |
| [CF70_TP03](CF70_TP03.yaml) | TP_baseline | Finding | Parameter default | Redis OSS encryption at rest is disabled. |
| [CF70_TP04](CF70_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | Redis OSS encryption at rest is disabled. |
| [CF70_TP05](CF70_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | Redis OSS encryption at rest is disabled. |
| [CF70_TN01](CF70_TN01.yaml) | TN_baseline | No finding | Direct configuration | Redis OSS encryption at rest is enabled. |
| [CF70_TN02](CF70_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | Redis OSS encryption at rest is enabled. |
| [CF70_TN03](CF70_TN03.yaml) | TN_baseline | No finding | Parameter default | Redis OSS encryption at rest is enabled. |
| [CF70_TN04](CF70_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | Redis OSS encryption at rest is enabled. |
| [CF70_TN05](CF70_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | Redis OSS encryption at rest is enabled. |
| [CF70_FP01](CF70_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF70_FP02](CF70_FP02.yaml) | FP_challenge | No finding | Storage encryption default and KMS | Explicit encryption with a named KMS key satisfies the control. |
| [CF70_FP03](CF70_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | Redis OSS encryption at rest is enabled. |
| [CF70_FP04](CF70_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | Redis OSS encryption at rest is enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF70_FP05](CF70_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | Redis OSS encryption at rest is enabled. |
| [CF70_FN01](CF70_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | Redis OSS encryption at rest is disabled. |
| [CF70_FN02](CF70_FN02.yaml) | FN_challenge | Finding | Storage encryption default and KMS | Omission does not enable encryption for this new filesystem or Redis OSS group. |
| [CF70_FN03](CF70_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | Redis OSS encryption at rest is disabled. |
| [CF70_FN04](CF70_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | Redis OSS encryption at rest is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF70_FN05](CF70_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | Redis OSS encryption at rest is disabled. |
