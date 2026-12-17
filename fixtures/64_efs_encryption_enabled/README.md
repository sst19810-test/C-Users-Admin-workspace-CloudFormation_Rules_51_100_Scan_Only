# 64. Ensure EFS file systems are encrypted at rest

`MOOLE_CR_AWS_42` | CKV_AWS_42 | HIGH | SECURITY_FINDING

EFS encryption at rest protects files stored in shared file systems. This rule checks Encrypted on AWS::EFS::FileSystem resources. False or omission for a new file system is flagged; true passes with an optional customer managed key. Supported expressions and conditions are evaluated, while invalid values are reported as configuration findings.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF64_TP01](CF64_TP01.yaml) | TP_baseline | Finding | Direct configuration | Filesystem encryption at rest is disabled. |
| [CF64_TP02](CF64_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | Filesystem encryption at rest is disabled. |
| [CF64_TP03](CF64_TP03.yaml) | TP_baseline | Finding | Parameter default | Filesystem encryption at rest is disabled. |
| [CF64_TP04](CF64_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | Filesystem encryption at rest is disabled. |
| [CF64_TP05](CF64_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | Filesystem encryption at rest is disabled. |
| [CF64_TN01](CF64_TN01.yaml) | TN_baseline | No finding | Direct configuration | Filesystem encryption at rest is enabled. |
| [CF64_TN02](CF64_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | Filesystem encryption at rest is enabled. |
| [CF64_TN03](CF64_TN03.yaml) | TN_baseline | No finding | Parameter default | Filesystem encryption at rest is enabled. |
| [CF64_TN04](CF64_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | Filesystem encryption at rest is enabled. |
| [CF64_TN05](CF64_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | Filesystem encryption at rest is enabled. |
| [CF64_FP01](CF64_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF64_FP02](CF64_FP02.yaml) | FP_challenge | No finding | Storage encryption default and KMS | Explicit encryption with a named KMS key satisfies the control. |
| [CF64_FP03](CF64_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | Filesystem encryption at rest is enabled. |
| [CF64_FP04](CF64_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | Filesystem encryption at rest is enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF64_FP05](CF64_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | Filesystem encryption at rest is enabled. |
| [CF64_FN01](CF64_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | Filesystem encryption at rest is disabled. |
| [CF64_FN02](CF64_FN02.yaml) | FN_challenge | Finding | Storage encryption default and KMS | Omission does not enable encryption for this new filesystem or Redis OSS group. |
| [CF64_FN03](CF64_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | Filesystem encryption at rest is disabled. |
| [CF64_FN04](CF64_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | Filesystem encryption at rest is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF64_FN05](CF64_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | Filesystem encryption at rest is disabled. |
