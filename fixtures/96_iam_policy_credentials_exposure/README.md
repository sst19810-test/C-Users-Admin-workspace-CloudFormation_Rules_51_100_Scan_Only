# 96. Ensure IAM policies do not expose credentials

`MOOLE_CR_AWS_287` | CKV_AWS_287 | HIGH | SECURITY_FINDING

Detects IAM policy permissions associated with potential credential exposure, including supported access-key, password, token and role-credential actions identified by Cloudsplaining. Findings do not prove exploitation or complete effective permissions in the deployed AWS account.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF96_TP01](CF96_TP01.yaml) | TP_baseline | Finding | Direct configuration | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_TP02](CF96_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_TP03](CF96_TP03.yaml) | TP_baseline | Finding | Parameter default | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_TP04](CF96_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_TP05](CF96_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_TN01](CF96_TN01.yaml) | TN_baseline | No finding | Direct configuration | The policy grants only the unrelated bucket-listing action. |
| [CF96_TN02](CF96_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The policy grants only the unrelated bucket-listing action. |
| [CF96_TN03](CF96_TN03.yaml) | TN_baseline | No finding | Parameter default | The policy grants only the unrelated bucket-listing action. |
| [CF96_TN04](CF96_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The policy grants only the unrelated bucket-listing action. |
| [CF96_TN05](CF96_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The policy grants only the unrelated bucket-listing action. |
| [CF96_FP01](CF96_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF96_FP02](CF96_FP02.yaml) | FP_challenge | No finding | Later grant or effective explicit Deny | ECR authorization tokens are outside this curated credential-exposure control. |
| [CF96_FP03](CF96_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The policy grants only the unrelated bucket-listing action. |
| [CF96_FP04](CF96_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The policy grants only the unrelated bucket-listing action. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF96_FP05](CF96_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The policy grants only the unrelated bucket-listing action. |
| [CF96_FN01](CF96_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_FN02](CF96_FN02.yaml) | FN_challenge | Finding | Later grant or effective explicit Deny | The dangerous grant occurs after an unrelated safe statement. |
| [CF96_FN03](CF96_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_FN04](CF96_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The policy allows creating and receiving access-key credentials for unrestricted IAM users. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF96_FN05](CF96_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
