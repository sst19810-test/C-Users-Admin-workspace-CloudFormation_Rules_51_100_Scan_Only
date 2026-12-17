# 73. Require HTTPS for OpenSearch domain endpoints

`MOOLE_CR_AWS_83` | CKV_AWS_83 | MEDIUM | RECOMMENDATION

HTTPS protects client traffic to the domain, including traffic inside a VPC.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF73_TP01](CF73_TP01.yaml) | TP_baseline | Finding | Direct configuration | The domain does not enforce HTTPS. |
| [CF73_TP02](CF73_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The domain does not enforce HTTPS. |
| [CF73_TP03](CF73_TP03.yaml) | TP_baseline | Finding | Parameter default | The domain does not enforce HTTPS. |
| [CF73_TP04](CF73_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The domain does not enforce HTTPS. |
| [CF73_TP05](CF73_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The domain does not enforce HTTPS. |
| [CF73_TN01](CF73_TN01.yaml) | TN_baseline | No finding | Direct configuration | The domain enforces HTTPS. |
| [CF73_TN02](CF73_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The domain enforces HTTPS. |
| [CF73_TN03](CF73_TN03.yaml) | TN_baseline | No finding | Parameter default | The domain enforces HTTPS. |
| [CF73_TN04](CF73_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The domain enforces HTTPS. |
| [CF73_TN05](CF73_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The domain enforces HTTPS. |
| [CF73_FP01](CF73_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF73_FP02](CF73_FP02.yaml) | FP_challenge | No finding | Legacy Elasticsearch resource | The legacy Elasticsearch resource configures the required protection. |
| [CF73_FP03](CF73_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The domain enforces HTTPS. |
| [CF73_FP04](CF73_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The domain enforces HTTPS. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF73_FP05](CF73_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The domain enforces HTTPS. |
| [CF73_FN01](CF73_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The domain does not enforce HTTPS. |
| [CF73_FN02](CF73_FN02.yaml) | FN_challenge | Finding | Legacy Elasticsearch resource | The legacy Elasticsearch resource has the same noncompliant setting. |
| [CF73_FN03](CF73_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The domain does not enforce HTTPS. |
| [CF73_FN04](CF73_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The domain does not enforce HTTPS. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF73_FN05](CF73_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The domain does not enforce HTTPS. |
