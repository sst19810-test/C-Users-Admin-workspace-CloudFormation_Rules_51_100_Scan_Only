# 76. Ensure node-to-node encryption is enabled for OpenSearch and Elasticsearch domains

`MOOLE_CR_AWS_6` | CKV_AWS_6 | MEDIUM | RECOMMENDATION

Node-to-node encryption is disabled, or omitted and therefore disabled, for this domain. Enable it to protect internal domain communications. Elasticsearch versions before 6.0 do not support it and are reported as unknown. This finding does not establish public exposure or active interception. Encryption at rest and HTTPS are covered by MOOLE_CR_AWS_5 and MOOLE_CR_AWS_83.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF76_TP01](CF76_TP01.yaml) | TP_baseline | Finding | Direct configuration | Traffic between search nodes is not encrypted. |
| [CF76_TP02](CF76_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | Traffic between search nodes is not encrypted. |
| [CF76_TP03](CF76_TP03.yaml) | TP_baseline | Finding | Parameter default | Traffic between search nodes is not encrypted. |
| [CF76_TP04](CF76_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | Traffic between search nodes is not encrypted. |
| [CF76_TP05](CF76_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | Traffic between search nodes is not encrypted. |
| [CF76_TN01](CF76_TN01.yaml) | TN_baseline | No finding | Direct configuration | Traffic between search nodes is encrypted. |
| [CF76_TN02](CF76_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | Traffic between search nodes is encrypted. |
| [CF76_TN03](CF76_TN03.yaml) | TN_baseline | No finding | Parameter default | Traffic between search nodes is encrypted. |
| [CF76_TN04](CF76_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | Traffic between search nodes is encrypted. |
| [CF76_TN05](CF76_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | Traffic between search nodes is encrypted. |
| [CF76_FP01](CF76_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF76_FP02](CF76_FP02.yaml) | FP_challenge | No finding | Legacy Elasticsearch resource | The legacy Elasticsearch resource configures the required protection. |
| [CF76_FP03](CF76_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | Traffic between search nodes is encrypted. |
| [CF76_FP04](CF76_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | Traffic between search nodes is encrypted. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF76_FP05](CF76_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | Traffic between search nodes is encrypted. |
| [CF76_FN01](CF76_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | Traffic between search nodes is not encrypted. |
| [CF76_FN02](CF76_FN02.yaml) | FN_challenge | Finding | Legacy Elasticsearch resource | The legacy Elasticsearch resource has the same noncompliant setting. |
| [CF76_FN03](CF76_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | Traffic between search nodes is not encrypted. |
| [CF76_FN04](CF76_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | Traffic between search nodes is not encrypted. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF76_FN05](CF76_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | Traffic between search nodes is not encrypted. |
