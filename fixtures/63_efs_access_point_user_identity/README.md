# 63. EFS access points should enforce a user identity

`MOOLE_CR_AWS_330` | CKV_AWS_330 | LOW | RECOMMENDATION

This recommendation identifies Amazon EFS access points that do not enforce a POSIX user identity for file-system operations. Enforcing an application-appropriate UID and GID can provide consistent identity mapping and improve filesystem access control. A failed recommendation does not prove that the file system is insecure, exposed, or compromised.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF63_TP01](CF63_TP01.yaml) | TP_baseline | Finding | Direct configuration | No POSIX user identity is enforced by the access point. |
| [CF63_TP02](CF63_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | No POSIX user identity is enforced by the access point. |
| [CF63_TP03](CF63_TP03.yaml) | TP_baseline | Finding | Parameter default | No POSIX user identity is enforced by the access point. |
| [CF63_TP04](CF63_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | No POSIX user identity is enforced by the access point. |
| [CF63_TP05](CF63_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | No POSIX user identity is enforced by the access point. |
| [CF63_TN01](CF63_TN01.yaml) | TN_baseline | No finding | Direct configuration | A POSIX user and group identity is enforced. |
| [CF63_TN02](CF63_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | A POSIX user and group identity is enforced. |
| [CF63_TN03](CF63_TN03.yaml) | TN_baseline | No finding | Parameter default | A POSIX user and group identity is enforced. |
| [CF63_TN04](CF63_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | A POSIX user and group identity is enforced. |
| [CF63_TN05](CF63_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | A POSIX user and group identity is enforced. |
| [CF63_FP01](CF63_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF63_FP02](CF63_FP02.yaml) | FP_challenge | No finding | Enforced identity versus directory owner | UID/GID zero is still an enforced POSIX identity; this rule is not a non-root-user control. |
| [CF63_FP03](CF63_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | A POSIX user and group identity is enforced. |
| [CF63_FP04](CF63_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | A POSIX user and group identity is enforced. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF63_FP05](CF63_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | A POSIX user and group identity is enforced. |
| [CF63_FN01](CF63_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | No POSIX user identity is enforced by the access point. |
| [CF63_FN02](CF63_FN02.yaml) | FN_challenge | Finding | Enforced identity versus directory owner | CreationInfo does not enforce the access-point user identity. |
| [CF63_FN03](CF63_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | No POSIX user identity is enforced by the access point. |
| [CF63_FN04](CF63_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | No POSIX user identity is enforced by the access point. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF63_FN05](CF63_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | No POSIX user identity is enforced by the access point. |
