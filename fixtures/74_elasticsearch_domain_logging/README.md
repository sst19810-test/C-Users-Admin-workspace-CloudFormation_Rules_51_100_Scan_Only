# 74. Configure OpenSearch log publishing

`MOOLE_CR_AWS_84` | CKV_AWS_84 | MEDIUM | RECOMMENDATION

CloudWatch log publishing supports detection and troubleshooting. Enable at least one supported log type with a destination log-group ARN.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF74_TP01](CF74_TP01.yaml) | TP_baseline | Finding | Direct configuration | No OpenSearch log category is enabled for publishing. |
| [CF74_TP02](CF74_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | No OpenSearch log category is enabled for publishing. |
| [CF74_TP03](CF74_TP03.yaml) | TP_baseline | Finding | Parameter default | No OpenSearch log category is enabled for publishing. |
| [CF74_TP04](CF74_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | No OpenSearch log category is enabled for publishing. |
| [CF74_TP05](CF74_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | No OpenSearch log category is enabled for publishing. |
| [CF74_TN01](CF74_TN01.yaml) | TN_baseline | No finding | Direct configuration | Search slow logs are published to CloudWatch. |
| [CF74_TN02](CF74_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | Search slow logs are published to CloudWatch. |
| [CF74_TN03](CF74_TN03.yaml) | TN_baseline | No finding | Parameter default | Search slow logs are published to CloudWatch. |
| [CF74_TN04](CF74_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | Search slow logs are published to CloudWatch. |
| [CF74_TN05](CF74_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | Search slow logs are published to CloudWatch. |
| [CF74_FP01](CF74_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF74_FP02](CF74_FP02.yaml) | FP_challenge | No finding | Alternate log category | Index slow-log publishing satisfies the any-enabled-category control. |
| [CF74_FP03](CF74_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | Search slow logs are published to CloudWatch. |
| [CF74_FP04](CF74_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | Search slow logs are published to CloudWatch. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF74_FP05](CF74_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | Search slow logs are published to CloudWatch. |
| [CF74_FN01](CF74_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | No OpenSearch log category is enabled for publishing. |
| [CF74_FN02](CF74_FN02.yaml) | FN_challenge | Finding | Alternate log category | A destination alone does not enable log publishing. |
| [CF74_FN03](CF74_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | No OpenSearch log category is enabled for publishing. |
| [CF74_FN04](CF74_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | No OpenSearch log category is enabled for publishing. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF74_FN05](CF74_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | No OpenSearch log category is enabled for publishing. |
