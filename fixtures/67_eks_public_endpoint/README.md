# 67. Ensure Amazon EKS public endpoint is disabled

`MOOLE_CR_AWS_39` | CKV_AWS_39 | MEDIUM | RECOMMENDATION

Identifies EKS clusters with public API endpoint access enabled. Private-only access reduces exposure of the cluster management endpoint. An endpoint allowing 0.0.0.0/0 is also reported by rule 38.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF67_TP01](CF67_TP01.yaml) | TP_baseline | Finding | Direct configuration | The cluster enables the public Kubernetes API endpoint. |
| [CF67_TP02](CF67_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The cluster enables the public Kubernetes API endpoint. |
| [CF67_TP03](CF67_TP03.yaml) | TP_baseline | Finding | Parameter default | The cluster enables the public Kubernetes API endpoint. |
| [CF67_TP04](CF67_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The cluster enables the public Kubernetes API endpoint. |
| [CF67_TP05](CF67_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The cluster enables the public Kubernetes API endpoint. |
| [CF67_TN01](CF67_TN01.yaml) | TN_baseline | No finding | Direct configuration | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_TN02](CF67_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_TN03](CF67_TN03.yaml) | TN_baseline | No finding | Parameter default | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_TN04](CF67_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_TN05](CF67_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_FP01](CF67_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF67_FP02](CF67_FP02.yaml) | FP_challenge | No finding | Private endpoint versus CIDRs | The public endpoint is disabled, so its CIDR setting is inactive. |
| [CF67_FP03](CF67_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_FP04](CF67_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The cluster disables the public endpoint and enables the private endpoint. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF67_FP05](CF67_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_FN01](CF67_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The cluster enables the public Kubernetes API endpoint. |
| [CF67_FN02](CF67_FN02.yaml) | FN_challenge | Finding | Private endpoint versus CIDRs | Restricted public CIDRs do not satisfy a private-only endpoint control. |
| [CF67_FN03](CF67_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The cluster enables the public Kubernetes API endpoint. |
| [CF67_FN04](CF67_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The cluster enables the public Kubernetes API endpoint. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF67_FN05](CF67_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The cluster enables the public Kubernetes API endpoint. |
