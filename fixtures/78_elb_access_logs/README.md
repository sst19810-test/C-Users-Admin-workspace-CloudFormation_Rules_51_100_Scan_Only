# 78. Configure Classic Load Balancer access logs

`MOOLE_CR_AWS_92` | CKV_AWS_92 | MEDIUM | RECOMMENDATION

Access logs support monitoring and investigation of requests handled by a Classic Load Balancer.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF78_TP01](CF78_TP01.yaml) | TP_baseline | Finding | Direct configuration | Classic ELB access logging is disabled. |
| [CF78_TP02](CF78_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | Classic ELB access logging is disabled. |
| [CF78_TP03](CF78_TP03.yaml) | TP_baseline | Finding | Parameter default | Classic ELB access logging is disabled. |
| [CF78_TP04](CF78_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | Classic ELB access logging is disabled. |
| [CF78_TP05](CF78_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | Classic ELB access logging is disabled. |
| [CF78_TN01](CF78_TN01.yaml) | TN_baseline | No finding | Direct configuration | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_TN02](CF78_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_TN03](CF78_TN03.yaml) | TN_baseline | No finding | Parameter default | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_TN04](CF78_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_TN05](CF78_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_FP01](CF78_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF78_FP02](CF78_FP02.yaml) | FP_challenge | No finding | Log interval versus enabled state | The supported 60-minute interval retains enabled access logging. |
| [CF78_FP03](CF78_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_FP04](CF78_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | Classic ELB access logging is enabled with a bucket destination. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF78_FP05](CF78_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_FN01](CF78_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | Classic ELB access logging is disabled. |
| [CF78_FN02](CF78_FN02.yaml) | FN_challenge | Finding | Log interval versus enabled state | A different log interval does not enable disabled logging. |
| [CF78_FN03](CF78_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | Classic ELB access logging is disabled. |
| [CF78_FN04](CF78_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | Classic ELB access logging is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF78_FN05](CF78_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | Classic ELB access logging is disabled. |
