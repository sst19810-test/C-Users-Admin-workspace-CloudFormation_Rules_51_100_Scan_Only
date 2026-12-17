# 94. Ensure AWS managed IAMFullAccess policy is not attached

`MOOLE2_CR_AWS_56` | CKV2_AWS_56 | MEDIUM | RECOMMENDATION

Identifies attachments of the AWS-managed IAMFullAccess policy to IAM users, groups, roles or IAM Identity Center permission sets. This policy grants broad IAM administration permissions and can increase privilege-escalation and persistence risk. Some dedicated administrative or emergency-access roles may legitimately require it. Such assignments should be reviewed and justified.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF94_TP01](CF94_TP01.yaml) | TP_baseline | Finding | Direct configuration | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_TP02](CF94_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_TP03](CF94_TP03.yaml) | TP_baseline | Finding | Parameter default | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_TP04](CF94_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_TP05](CF94_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_TN01](CF94_TN01.yaml) | TN_baseline | No finding | Direct configuration | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_TN02](CF94_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_TN03](CF94_TN03.yaml) | TN_baseline | No finding | Parameter default | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_TN04](CF94_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_TN05](CF94_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_FP01](CF94_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF94_FP02](CF94_FP02.yaml) | FP_challenge | No finding | AWS policy identity | A customer policy with the same name is not the AWS-managed IAMFullAccess policy. |
| [CF94_FP03](CF94_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_FP04](CF94_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The role does not attach the AWS-managed IAMFullAccess policy. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF94_FP05](CF94_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_FN01](CF94_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_FN02](CF94_FN02.yaml) | FN_challenge | Finding | AWS policy identity | An Identity Center permission set attaches AWS-managed IAMFullAccess. |
| [CF94_FN03](CF94_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_FN04](CF94_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The role attaches the AWS-managed IAMFullAccess policy. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF94_FN05](CF94_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The role attaches the AWS-managed IAMFullAccess policy. |
