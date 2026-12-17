# 62. Recommend using a dedicated root directory for EFS access points

`MOOLE_CR_AWS_329` | CKV_AWS_329 | LOW | RECOMMENDATION

This recommendation identifies Amazon EFS access points configured to expose the file-system root directory instead of a dedicated application-specific directory. A dedicated directory can improve directory-level isolation between applications or workloads. A failed recommendation does not prove unauthorized access, and a passing result does not verify IAM policies, POSIX permissions, directory existence, or the deployed file system.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF62_TP01](CF62_TP01.yaml) | TP_baseline | Finding | Direct configuration | The access point exposes the filesystem root. |
| [CF62_TP02](CF62_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The access point exposes the filesystem root. |
| [CF62_TP03](CF62_TP03.yaml) | TP_baseline | Finding | Parameter default | The access point exposes the filesystem root. |
| [CF62_TP04](CF62_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The access point exposes the filesystem root. |
| [CF62_TP05](CF62_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The access point exposes the filesystem root. |
| [CF62_TN01](CF62_TN01.yaml) | TN_baseline | No finding | Direct configuration | The access point confines access to an application directory. |
| [CF62_TN02](CF62_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The access point confines access to an application directory. |
| [CF62_TN03](CF62_TN03.yaml) | TN_baseline | No finding | Parameter default | The access point confines access to an application directory. |
| [CF62_TN04](CF62_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The access point confines access to an application directory. |
| [CF62_TN05](CF62_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The access point confines access to an application directory. |
| [CF62_FP01](CF62_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF62_FP02](CF62_FP02.yaml) | FP_challenge | No finding | Directory permissions versus scope | The non-root path is retained with explicit creation permissions. |
| [CF62_FP03](CF62_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The access point confines access to an application directory. |
| [CF62_FP04](CF62_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The access point confines access to an application directory. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF62_FP05](CF62_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The access point confines access to an application directory. |
| [CF62_FN01](CF62_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The access point exposes the filesystem root. |
| [CF62_FN02](CF62_FN02.yaml) | FN_challenge | Finding | Directory permissions versus scope | Restrictive creation permissions do not change the root path. |
| [CF62_FN03](CF62_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The access point exposes the filesystem root. |
| [CF62_FN04](CF62_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The access point exposes the filesystem root. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF62_FN05](CF62_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The access point exposes the filesystem root. |
