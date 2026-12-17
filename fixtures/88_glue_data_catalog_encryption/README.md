# 88. Ensure Glue Data Catalog Encryption is enabled

`MOOLE_CR_AWS_94` | CKV_AWS_94 | MEDIUM | SECURITY_FINDING

Glue Data Catalog encryption protects metadata and connection-password returns. This rule requires CatalogEncryptionMode SSE-KMS or SSE-KMS-WITH-SERVICE-ROLE and ReturnConnectionPasswordEncrypted true. Missing or disabled settings are flagged. Service-role mode also requires declared customer managed KMS key and IAM role references. Necessary unresolved or invalid settings require verification unless another setting proves failure.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF88_TP01](CF88_TP01.yaml) | TP_baseline | Finding | Direct configuration | Catalog connection passwords are not returned encrypted. |
| [CF88_TP02](CF88_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | Catalog connection passwords are not returned encrypted. |
| [CF88_TP03](CF88_TP03.yaml) | TP_baseline | Finding | Parameter default | Catalog connection passwords are not returned encrypted. |
| [CF88_TP04](CF88_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | Catalog connection passwords are not returned encrypted. |
| [CF88_TP05](CF88_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | Catalog connection passwords are not returned encrypted. |
| [CF88_TN01](CF88_TN01.yaml) | TN_baseline | No finding | Direct configuration | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_TN02](CF88_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_TN03](CF88_TN03.yaml) | TN_baseline | No finding | Parameter default | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_TN04](CF88_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_TN05](CF88_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_FP01](CF88_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF88_FP02](CF88_FP02.yaml) | FP_challenge | No finding | Both catalog encryption components | SSE-KMS may use the service-managed key when no custom key is supplied. |
| [CF88_FP03](CF88_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_FP04](CF88_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The catalog encrypts metadata and returns connection passwords encrypted. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF88_FP05](CF88_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_FN01](CF88_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | Catalog connection passwords are not returned encrypted. |
| [CF88_FN02](CF88_FN02.yaml) | FN_challenge | Finding | Both catalog encryption components | Encrypted connection passwords do not replace metadata encryption. |
| [CF88_FN03](CF88_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | Catalog connection passwords are not returned encrypted. |
| [CF88_FN04](CF88_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | Catalog connection passwords are not returned encrypted. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF88_FN05](CF88_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | Catalog connection passwords are not returned encrypted. |
