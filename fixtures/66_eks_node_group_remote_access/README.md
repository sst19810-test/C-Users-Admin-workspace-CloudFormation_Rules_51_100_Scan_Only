# 66. Ensure EKS managed node groups do not implicitly allow unrestricted remote access

`MOOLE_CR_AWS_100` | CKV_AWS_100 | CRITICAL | SECURITY_FINDING

Detects EKS managed node groups that configure a remote-access key without source security group restrictions. With no source groups, EKS allows SSH on Linux port 22 or RDP on Windows port 3389 from 0.0.0.0/0. Specify permitted source security groups, or omit RemoteAccess when direct node administration is unnecessary.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF66_TP01](CF66_TP01.yaml) | TP_baseline | Finding | Direct configuration | An SSH key is configured without source security group restrictions. |
| [CF66_TP02](CF66_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | An SSH key is configured without source security group restrictions. |
| [CF66_TP03](CF66_TP03.yaml) | TP_baseline | Finding | Parameter default | An SSH key is configured without source security group restrictions. |
| [CF66_TP04](CF66_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | An SSH key is configured without source security group restrictions. |
| [CF66_TP05](CF66_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | An SSH key is configured without source security group restrictions. |
| [CF66_TN01](CF66_TN01.yaml) | TN_baseline | No finding | Direct configuration | Remote access is limited to the specified source security group. |
| [CF66_TN02](CF66_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | Remote access is limited to the specified source security group. |
| [CF66_TN03](CF66_TN03.yaml) | TN_baseline | No finding | Parameter default | Remote access is limited to the specified source security group. |
| [CF66_TN04](CF66_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | Remote access is limited to the specified source security group. |
| [CF66_TN05](CF66_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | Remote access is limited to the specified source security group. |
| [CF66_FP01](CF66_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF66_FP02](CF66_FP02.yaml) | FP_challenge | No finding | Remote access applicability | No remote-access key or remote-access configuration is requested. |
| [CF66_FP03](CF66_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | Remote access is limited to the specified source security group. |
| [CF66_FP04](CF66_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | Remote access is limited to the specified source security group. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF66_FP05](CF66_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | Remote access is limited to the specified source security group. |
| [CF66_FN01](CF66_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | An SSH key is configured without source security group restrictions. |
| [CF66_FN02](CF66_FN02.yaml) | FN_challenge | Finding | Remote access applicability | An empty source-group list does not restrict remote access. |
| [CF66_FN03](CF66_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | An SSH key is configured without source security group restrictions. |
| [CF66_FN04](CF66_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | An SSH key is configured without source security group restrictions. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF66_FN05](CF66_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | An SSH key is configured without source security group restrictions. |
