# 90. Associate Glue components with a security configuration

`MOOLE_CR_AWS_195` | CKV_AWS_195 | MEDIUM | RECOMMENDATION

Associating supported Glue components with a security configuration applies centrally declared encryption settings.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF90_TP01](CF90_TP01.yaml) | TP_baseline | Finding | Direct configuration | The Glue ETL job does not attach a security configuration. |
| [CF90_TP02](CF90_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The Glue ETL job does not attach a security configuration. |
| [CF90_TP03](CF90_TP03.yaml) | TP_baseline | Finding | Parameter default | The Glue ETL job does not attach a security configuration. |
| [CF90_TP04](CF90_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The Glue ETL job does not attach a security configuration. |
| [CF90_TP05](CF90_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The Glue ETL job does not attach a security configuration. |
| [CF90_TN01](CF90_TN01.yaml) | TN_baseline | No finding | Direct configuration | The Glue ETL job attaches its declared security configuration. |
| [CF90_TN02](CF90_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The Glue ETL job attaches its declared security configuration. |
| [CF90_TN03](CF90_TN03.yaml) | TN_baseline | No finding | Parameter default | The Glue ETL job attaches its declared security configuration. |
| [CF90_TN04](CF90_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The Glue ETL job attaches its declared security configuration. |
| [CF90_TN05](CF90_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The Glue ETL job attaches its declared security configuration. |
| [CF90_FP01](CF90_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF90_FP02](CF90_FP02.yaml) | FP_challenge | No finding | Glue component applicability | Ray jobs do not support Glue security configurations and are excluded. |
| [CF90_FP03](CF90_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The Glue ETL job attaches its declared security configuration. |
| [CF90_FP04](CF90_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The Glue ETL job attaches its declared security configuration. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF90_FP05](CF90_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The Glue ETL job attaches its declared security configuration. |
| [CF90_FN01](CF90_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The Glue ETL job does not attach a security configuration. |
| [CF90_FN02](CF90_FN02.yaml) | FN_challenge | Finding | Glue component applicability | The crawler has no CrawlerSecurityConfiguration attachment. |
| [CF90_FN03](CF90_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The Glue ETL job does not attach a security configuration. |
| [CF90_FN04](CF90_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The Glue ETL job does not attach a security configuration. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF90_FN05](CF90_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The Glue ETL job does not attach a security configuration. |
