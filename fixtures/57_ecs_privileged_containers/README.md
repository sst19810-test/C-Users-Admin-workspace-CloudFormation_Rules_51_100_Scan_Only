# 57. Ensure ECS task definitions do not use privileged containers

`MOOLE_CR_AWS_334` | CKV_AWS_334 | HIGH | SECURITY_FINDING

This rule identifies ECS task definitions containing containers configured to run in privileged mode. Privileged containers can receive broad host-level capabilities and weaken container isolation, increasing the impact of malicious or compromised workloads. A finding identifies a high-risk configuration; it does not prove that a container or host has been compromised.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF57_TP01](CF57_TP01.yaml) | TP_baseline | Finding | Direct configuration | The EC2 Linux container requests privileged access. |
| [CF57_TP02](CF57_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The EC2 Linux container requests privileged access. |
| [CF57_TP03](CF57_TP03.yaml) | TP_baseline | Finding | Parameter default | The EC2 Linux container requests privileged access. |
| [CF57_TP04](CF57_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The EC2 Linux container requests privileged access. |
| [CF57_TP05](CF57_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The EC2 Linux container requests privileged access. |
| [CF57_TN01](CF57_TN01.yaml) | TN_baseline | No finding | Direct configuration | The container explicitly disables privileged access. |
| [CF57_TN02](CF57_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The container explicitly disables privileged access. |
| [CF57_TN03](CF57_TN03.yaml) | TN_baseline | No finding | Parameter default | The container explicitly disables privileged access. |
| [CF57_TN04](CF57_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The container explicitly disables privileged access. |
| [CF57_TN05](CF57_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The container explicitly disables privileged access. |
| [CF57_FP01](CF57_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF57_FP02](CF57_FP02.yaml) | FP_challenge | No finding | Container defaults and writable mounts | Omitted Privileged defaults to false. |
| [CF57_FP03](CF57_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The container explicitly disables privileged access. |
| [CF57_FP04](CF57_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The container explicitly disables privileged access. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF57_FP05](CF57_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The container explicitly disables privileged access. |
| [CF57_FN01](CF57_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The EC2 Linux container requests privileged access. |
| [CF57_FN02](CF57_FN02.yaml) | FN_challenge | Finding | Container defaults and writable mounts | A later container has the noncompliant setting. |
| [CF57_FN03](CF57_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The EC2 Linux container requests privileged access. |
| [CF57_FN04](CF57_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The EC2 Linux container requests privileged access. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF57_FN05](CF57_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The EC2 Linux container requests privileged access. |
