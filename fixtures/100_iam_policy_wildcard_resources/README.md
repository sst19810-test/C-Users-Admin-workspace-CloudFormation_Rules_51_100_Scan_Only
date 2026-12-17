# 100. Recommend Restricting IAM Policy Wildcard Resources

`MOOLE_CR_AWS_355` | CKV_AWS_355 | MEDIUM | RECOMMENDATION

Identify IAM Allow statements using wildcard resources for actions that support resource-level restrictions.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF100_TP01](CF100_TP01.yaml) | TP_baseline | Finding | Direct configuration | GetObject is allowed on every S3 resource. |
| [CF100_TP02](CF100_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | GetObject is allowed on every S3 resource. |
| [CF100_TP03](CF100_TP03.yaml) | TP_baseline | Finding | Parameter default | GetObject is allowed on every S3 resource. |
| [CF100_TP04](CF100_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | GetObject is allowed on every S3 resource. |
| [CF100_TP05](CF100_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | GetObject is allowed on every S3 resource. |
| [CF100_TN01](CF100_TN01.yaml) | TN_baseline | No finding | Direct configuration | GetObject is limited to objects in a named bucket. |
| [CF100_TN02](CF100_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | GetObject is limited to objects in a named bucket. |
| [CF100_TN03](CF100_TN03.yaml) | TN_baseline | No finding | Parameter default | GetObject is limited to objects in a named bucket. |
| [CF100_TN04](CF100_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | GetObject is limited to objects in a named bucket. |
| [CF100_TN05](CF100_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | GetObject is limited to objects in a named bucket. |
| [CF100_FP01](CF100_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF100_FP02](CF100_FP02.yaml) | FP_challenge | No finding | Resource lists and nonrestrictable actions | DescribeInstances does not support resource-level permissions, so its wildcard is expected. |
| [CF100_FP03](CF100_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | GetObject is limited to objects in a named bucket. |
| [CF100_FP04](CF100_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | GetObject is limited to objects in a named bucket. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF100_FP05](CF100_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | GetObject is limited to objects in a named bucket. |
| [CF100_FN01](CF100_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | GetObject is allowed on every S3 resource. |
| [CF100_FN02](CF100_FN02.yaml) | FN_challenge | Finding | Resource lists and nonrestrictable actions | A wildcard later in Resource still grants access to all buckets. |
| [CF100_FN03](CF100_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | GetObject is allowed on every S3 resource. |
| [CF100_FN04](CF100_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | GetObject is allowed on every S3 resource. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF100_FN05](CF100_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | GetObject is allowed on every S3 resource. |
