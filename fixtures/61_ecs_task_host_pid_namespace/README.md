# 61. Ensure ECS task definitions do not share the host process namespace

`MOOLE_CR_AWS_335` | CKV_AWS_335 | MEDIUM | SECURITY_FINDING

This rule identifies ECS task definitions configured to share the underlying host process namespace. Host PID namespace sharing reduces process isolation and can expose host process information to task containers. The rule evaluates the task-level pid_mode setting and applicable ECS platform evidence; a finding does not prove that a task or container has been compromised.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF61_TP01](CF61_TP01.yaml) | TP_baseline | Finding | Direct configuration | The EC2 Linux task shares the host process namespace. |
| [CF61_TP02](CF61_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The EC2 Linux task shares the host process namespace. |
| [CF61_TP03](CF61_TP03.yaml) | TP_baseline | Finding | Parameter default | The EC2 Linux task shares the host process namespace. |
| [CF61_TP04](CF61_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The EC2 Linux task shares the host process namespace. |
| [CF61_TP05](CF61_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The EC2 Linux task shares the host process namespace. |
| [CF61_TN01](CF61_TN01.yaml) | TN_baseline | No finding | Direct configuration | The task uses its own process namespace. |
| [CF61_TN02](CF61_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The task uses its own process namespace. |
| [CF61_TN03](CF61_TN03.yaml) | TN_baseline | No finding | Parameter default | The task uses its own process namespace. |
| [CF61_TN04](CF61_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The task uses its own process namespace. |
| [CF61_TN05](CF61_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The task uses its own process namespace. |
| [CF61_FP01](CF61_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF61_FP02](CF61_FP02.yaml) | FP_challenge | No finding | PID namespace independence | Omitting PidMode avoids sharing the host process namespace. |
| [CF61_FP03](CF61_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The task uses its own process namespace. |
| [CF61_FP04](CF61_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The task uses its own process namespace. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF61_FP05](CF61_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The task uses its own process namespace. |
| [CF61_FN01](CF61_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The EC2 Linux task shares the host process namespace. |
| [CF61_FN02](CF61_FN02.yaml) | FN_challenge | Finding | PID namespace independence | Nonprivileged containers can still share the host PID namespace. |
| [CF61_FN03](CF61_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The EC2 Linux task shares the host process namespace. |
| [CF61_FN04](CF61_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The EC2 Linux task shares the host process namespace. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF61_FN05](CF61_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The EC2 Linux task shares the host process namespace. |
