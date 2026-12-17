# 68. Ensure EKS public API endpoint access is restricted

`MOOLE_CR_AWS_38` | CKV_AWS_38 | HIGH | SECURITY_FINDING

Restricting public EKS API endpoints limits the networks that can connect to the Kubernetes control plane. This rule checks EndpointPublicAccess and PublicAccessCidrs. Public endpoints allowing every IPv4 address, individually or through combined ranges, are flagged. Disable public access or configure approved client networks to reduce unnecessary exposure to untrusted networks.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF68_TP01](CF68_TP01.yaml) | TP_baseline | Finding | Direct configuration | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_TP02](CF68_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_TP03](CF68_TP03.yaml) | TP_baseline | Finding | Parameter default | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_TP04](CF68_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_TP05](CF68_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_TN01](CF68_TN01.yaml) | TN_baseline | No finding | Direct configuration | The public API endpoint allows only a specific source network. |
| [CF68_TN02](CF68_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The public API endpoint allows only a specific source network. |
| [CF68_TN03](CF68_TN03.yaml) | TN_baseline | No finding | Parameter default | The public API endpoint allows only a specific source network. |
| [CF68_TN04](CF68_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The public API endpoint allows only a specific source network. |
| [CF68_TN05](CF68_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The public API endpoint allows only a specific source network. |
| [CF68_FP01](CF68_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF68_FP02](CF68_FP02.yaml) | FP_challenge | No finding | Combined CIDRs and endpoint applicability | The public endpoint is disabled; public-source restrictions are not needed for it. |
| [CF68_FP03](CF68_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The public API endpoint allows only a specific source network. |
| [CF68_FP04](CF68_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The public API endpoint allows only a specific source network. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF68_FP05](CF68_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The public API endpoint allows only a specific source network. |
| [CF68_FN01](CF68_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_FN02](CF68_FN02.yaml) | FN_challenge | Finding | Combined CIDRs and endpoint applicability | The two CIDRs together cover every IPv4 address. |
| [CF68_FN03](CF68_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_FN04](CF68_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The enabled public API endpoint allows requests from any IPv4 source. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF68_FN05](CF68_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The enabled public API endpoint allows requests from any IPv4 source. |
