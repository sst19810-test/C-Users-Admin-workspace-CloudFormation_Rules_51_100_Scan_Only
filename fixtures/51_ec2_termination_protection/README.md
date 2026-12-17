# 51. Ensure EC2 instances have termination protection enabled

`MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | Custom Moole control; no exact Checkov ID | LOW | RECOMMENDATION

Termination protection helps prevent accidental EC2 deletion through the console, command line, or API. This rule checks DisableApiTermination on directly configured CloudFormation instances. Enabled protection passes; disabled or omitted protection generates a recommendation. Supported template expressions and resource conditions are evaluated; unresolved values and launch-template inheritance require resolution before assessment.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF51_TP01](CF51_TP01.yaml) | TP_baseline | Finding | Direct configuration | API termination protection is disabled. |
| [CF51_TP02](CF51_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | API termination protection is disabled. |
| [CF51_TP03](CF51_TP03.yaml) | TP_baseline | Finding | Parameter default | API termination protection is disabled. |
| [CF51_TP04](CF51_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | API termination protection is disabled. |
| [CF51_TP05](CF51_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | API termination protection is disabled. |
| [CF51_TN01](CF51_TN01.yaml) | TN_baseline | No finding | Direct configuration | API termination protection is enabled. |
| [CF51_TN02](CF51_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | API termination protection is enabled. |
| [CF51_TN03](CF51_TN03.yaml) | TN_baseline | No finding | Parameter default | API termination protection is enabled. |
| [CF51_TN04](CF51_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | API termination protection is enabled. |
| [CF51_TN05](CF51_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | API termination protection is enabled. |
| [CF51_FP01](CF51_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF51_FP02](CF51_FP02.yaml) | FP_challenge | No finding | Termination versus stopping | Stopping protection is independent; termination protection remains enabled. |
| [CF51_FP03](CF51_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | API termination protection is enabled. |
| [CF51_FP04](CF51_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | API termination protection is enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF51_FP05](CF51_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | API termination protection is enabled. |
| [CF51_FN01](CF51_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | API termination protection is disabled. |
| [CF51_FN02](CF51_FN02.yaml) | FN_challenge | Finding | Termination versus stopping | Omitted termination protection defaults to disabled. |
| [CF51_FN03](CF51_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | API termination protection is disabled. |
| [CF51_FN04](CF51_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | API termination protection is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF51_FN05](CF51_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | API termination protection is disabled. |
