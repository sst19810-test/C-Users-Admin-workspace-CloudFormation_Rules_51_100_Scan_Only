# 77. Ensure Elasticsearch and OpenSearch domains explicitly configure TLS 1.2 or higher

`MOOLE_CR_AWS_228` | CKV_AWS_228 | LOW | SECURITY_FINDING

Modern TLS policies protect encrypted connections to Elasticsearch and OpenSearch domains. This rule checks DomainEndpointOptions.TLSSecurityPolicy and flags omitted or legacy policies. Supported policies requiring TLS 1.2 or later pass.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF77_TP01](CF77_TP01.yaml) | TP_baseline | Finding | Direct configuration | The endpoint policy permits TLS 1.0. |
| [CF77_TP02](CF77_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The endpoint policy permits TLS 1.0. |
| [CF77_TP03](CF77_TP03.yaml) | TP_baseline | Finding | Parameter default | The endpoint policy permits TLS 1.0. |
| [CF77_TP04](CF77_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The endpoint policy permits TLS 1.0. |
| [CF77_TP05](CF77_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The endpoint policy permits TLS 1.0. |
| [CF77_TN01](CF77_TN01.yaml) | TN_baseline | No finding | Direct configuration | The endpoint policy requires TLS 1.2 or later. |
| [CF77_TN02](CF77_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The endpoint policy requires TLS 1.2 or later. |
| [CF77_TN03](CF77_TN03.yaml) | TN_baseline | No finding | Parameter default | The endpoint policy requires TLS 1.2 or later. |
| [CF77_TN04](CF77_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The endpoint policy requires TLS 1.2 or later. |
| [CF77_TN05](CF77_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The endpoint policy requires TLS 1.2 or later. |
| [CF77_FP01](CF77_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF77_FP02](CF77_FP02.yaml) | FP_challenge | No finding | Legacy Elasticsearch resource | The legacy Elasticsearch resource configures the required protection. |
| [CF77_FP03](CF77_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The endpoint policy requires TLS 1.2 or later. |
| [CF77_FP04](CF77_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The endpoint policy requires TLS 1.2 or later. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF77_FP05](CF77_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The endpoint policy requires TLS 1.2 or later. |
| [CF77_FN01](CF77_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The endpoint policy permits TLS 1.0. |
| [CF77_FN02](CF77_FN02.yaml) | FN_challenge | Finding | Legacy Elasticsearch resource | The legacy Elasticsearch resource has the same noncompliant setting. |
| [CF77_FN03](CF77_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The endpoint policy permits TLS 1.0. |
| [CF77_FN04](CF77_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The endpoint policy permits TLS 1.0. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF77_FN05](CF77_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The endpoint policy permits TLS 1.0. |
