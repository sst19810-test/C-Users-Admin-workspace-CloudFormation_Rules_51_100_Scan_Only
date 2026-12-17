# 72. Configure OpenSearch audit log publishing

`MOOLE_CR_AWS_317` | CKV_AWS_317 | LOW | RECOMMENDATION

Audit log publishing supports investigations of domain access. Declare an enabled AUDIT_LOGS destination.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF72_TP01](CF72_TP01.yaml) | TP_baseline | Finding | Direct configuration | OpenSearch audit-log publishing is disabled. |
| [CF72_TP02](CF72_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | OpenSearch audit-log publishing is disabled. |
| [CF72_TP03](CF72_TP03.yaml) | TP_baseline | Finding | Parameter default | OpenSearch audit-log publishing is disabled. |
| [CF72_TP04](CF72_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | OpenSearch audit-log publishing is disabled. |
| [CF72_TP05](CF72_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | OpenSearch audit-log publishing is disabled. |
| [CF72_TN01](CF72_TN01.yaml) | TN_baseline | No finding | Direct configuration | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_TN02](CF72_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_TN03](CF72_TN03.yaml) | TN_baseline | No finding | Parameter default | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_TN04](CF72_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_TN05](CF72_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_FP01](CF72_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF72_FP02](CF72_FP02.yaml) | FP_challenge | No finding | Legacy Elasticsearch resource | The legacy Elasticsearch resource configures the required protection. |
| [CF72_FP03](CF72_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_FP04](CF72_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | OpenSearch audit-log publishing has an enabled destination. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF72_FP05](CF72_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_FN01](CF72_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | OpenSearch audit-log publishing is disabled. |
| [CF72_FN02](CF72_FN02.yaml) | FN_challenge | Finding | Legacy Elasticsearch resource | The legacy Elasticsearch resource has the same noncompliant setting. |
| [CF72_FN03](CF72_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | OpenSearch audit-log publishing is disabled. |
| [CF72_FN04](CF72_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | OpenSearch audit-log publishing is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF72_FN05](CF72_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | OpenSearch audit-log publishing is disabled. |
