# 97. Ensure AWS IAM policies do not grant broad IAM privileges across all resources

`MOOLE2_CR_AWS_40` | CKV2_AWS_40 | HIGH | SECURITY_FINDING

Broad IAM permissions can allow unauthorized changes to identities, credentials, and access policies. This rule checks Allow statements granting all IAM actions across unrestricted resources, including equivalent NotAction grants. Broad grants are flagged unless applicable explicit Denies fully block them. Resource-scoped permissions pass. Unresolved content or unsupported combinations require verification.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF97_TP01](CF97_TP01.yaml) | TP_baseline | Finding | Direct configuration | The policy grants every IAM action on every resource. |
| [CF97_TP02](CF97_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The policy grants every IAM action on every resource. |
| [CF97_TP03](CF97_TP03.yaml) | TP_baseline | Finding | Parameter default | The policy grants every IAM action on every resource. |
| [CF97_TP04](CF97_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The policy grants every IAM action on every resource. |
| [CF97_TP05](CF97_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The policy grants every IAM action on every resource. |
| [CF97_TN01](CF97_TN01.yaml) | TN_baseline | No finding | Direct configuration | The policy grants only the unrelated bucket-listing action. |
| [CF97_TN02](CF97_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The policy grants only the unrelated bucket-listing action. |
| [CF97_TN03](CF97_TN03.yaml) | TN_baseline | No finding | Parameter default | The policy grants only the unrelated bucket-listing action. |
| [CF97_TN04](CF97_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The policy grants only the unrelated bucket-listing action. |
| [CF97_TN05](CF97_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The policy grants only the unrelated bucket-listing action. |
| [CF97_FP01](CF97_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF97_FP02](CF97_FP02.yaml) | FP_challenge | No finding | NotAction and effect | Denying IAM actions does not grant full IAM access. |
| [CF97_FP03](CF97_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The policy grants only the unrelated bucket-listing action. |
| [CF97_FP04](CF97_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The policy grants only the unrelated bucket-listing action. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF97_FP05](CF97_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The policy grants only the unrelated bucket-listing action. |
| [CF97_FN01](CF97_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The policy grants every IAM action on every resource. |
| [CF97_FN02](CF97_FN02.yaml) | FN_challenge | Finding | NotAction and effect | Allowing everything except GetObject still permits every IAM action. |
| [CF97_FN03](CF97_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The policy grants every IAM action on every resource. |
| [CF97_FN04](CF97_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The policy grants every IAM action on every resource. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF97_FN05](CF97_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The policy grants every IAM action on every resource. |
