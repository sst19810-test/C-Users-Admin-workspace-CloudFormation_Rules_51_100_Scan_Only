# 75. Ensure all data stored in the Elasticsearch is securely encrypted at rest

`MOOLE_CR_AWS_5` | CKV_AWS_5 | MEDIUM | SECURITY_FINDING

Encryption at rest protects data stored by Elasticsearch and OpenSearch Service domains, including indexes and automated snapshots. This rule checks EncryptionAtRestOptions.Enabled on the domain resource. False or omission is flagged; true passes. Enable encryption when creating the domain and select a suitable KMS key where your encryption policy requires one.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF75_TP01](CF75_TP01.yaml) | TP_baseline | Finding | Direct configuration | The search domain disables encryption at rest. |
| [CF75_TP02](CF75_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The search domain disables encryption at rest. |
| [CF75_TP03](CF75_TP03.yaml) | TP_baseline | Finding | Parameter default | The search domain disables encryption at rest. |
| [CF75_TP04](CF75_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The search domain disables encryption at rest. |
| [CF75_TP05](CF75_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The search domain disables encryption at rest. |
| [CF75_TN01](CF75_TN01.yaml) | TN_baseline | No finding | Direct configuration | The search domain enables encryption at rest. |
| [CF75_TN02](CF75_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The search domain enables encryption at rest. |
| [CF75_TN03](CF75_TN03.yaml) | TN_baseline | No finding | Parameter default | The search domain enables encryption at rest. |
| [CF75_TN04](CF75_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The search domain enables encryption at rest. |
| [CF75_TN05](CF75_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The search domain enables encryption at rest. |
| [CF75_FP01](CF75_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF75_FP02](CF75_FP02.yaml) | FP_challenge | No finding | Legacy Elasticsearch resource | The legacy Elasticsearch resource configures the required protection. |
| [CF75_FP03](CF75_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The search domain enables encryption at rest. |
| [CF75_FP04](CF75_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The search domain enables encryption at rest. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF75_FP05](CF75_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The search domain enables encryption at rest. |
| [CF75_FN01](CF75_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The search domain disables encryption at rest. |
| [CF75_FN02](CF75_FN02.yaml) | FN_challenge | Finding | Legacy Elasticsearch resource | The legacy Elasticsearch resource has the same noncompliant setting. |
| [CF75_FN03](CF75_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The search domain disables encryption at rest. |
| [CF75_FN04](CF75_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The search domain disables encryption at rest. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF75_FN05](CF75_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The search domain disables encryption at rest. |
