# 58. Recommend read-only root filesystems for ECS containers

`MOOLE_CR_AWS_336` | CKV_AWS_336 | LOW | RECOMMENDATION

This recommendation identifies ECS containers without a read-only root filesystem, which can make unauthorized filesystem changes easier after a compromise. It evaluates every container definition on supported Linux task platforms. A writable root filesystem is not proof of compromise, and some applications have legitimate write requirements.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF58_TP01](CF58_TP01.yaml) | TP_baseline | Finding | Direct configuration | The Linux container root filesystem is writable. |
| [CF58_TP02](CF58_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The Linux container root filesystem is writable. |
| [CF58_TP03](CF58_TP03.yaml) | TP_baseline | Finding | Parameter default | The Linux container root filesystem is writable. |
| [CF58_TP04](CF58_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The Linux container root filesystem is writable. |
| [CF58_TP05](CF58_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The Linux container root filesystem is writable. |
| [CF58_TN01](CF58_TN01.yaml) | TN_baseline | No finding | Direct configuration | The Linux container root filesystem is read-only. |
| [CF58_TN02](CF58_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The Linux container root filesystem is read-only. |
| [CF58_TN03](CF58_TN03.yaml) | TN_baseline | No finding | Parameter default | The Linux container root filesystem is read-only. |
| [CF58_TN04](CF58_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The Linux container root filesystem is read-only. |
| [CF58_TN05](CF58_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The Linux container root filesystem is read-only. |
| [CF58_FP01](CF58_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF58_FP02](CF58_FP02.yaml) | FP_challenge | No finding | Container defaults and writable mounts | A writable scratch mount does not make the root filesystem writable. |
| [CF58_FP03](CF58_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The Linux container root filesystem is read-only. |
| [CF58_FP04](CF58_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The Linux container root filesystem is read-only. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF58_FP05](CF58_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The Linux container root filesystem is read-only. |
| [CF58_FN01](CF58_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The Linux container root filesystem is writable. |
| [CF58_FN02](CF58_FN02.yaml) | FN_challenge | Finding | Container defaults and writable mounts | A later container has the noncompliant setting. |
| [CF58_FN03](CF58_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The Linux container root filesystem is writable. |
| [CF58_FN04](CF58_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The Linux container root filesystem is writable. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF58_FN05](CF58_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The Linux container root filesystem is writable. |
