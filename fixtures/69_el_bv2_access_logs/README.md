# 69. Configure load balancer access logs

`MOOLE_CR_AWS_91` | CKV_AWS_91 | MEDIUM | RECOMMENDATION

Access logs support request investigations for Application Load Balancers and TLS traffic on Network Load Balancers.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF69_TP01](CF69_TP01.yaml) | TP_baseline | Finding | Direct configuration | ALB access logging is disabled. |
| [CF69_TP02](CF69_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | ALB access logging is disabled. |
| [CF69_TP03](CF69_TP03.yaml) | TP_baseline | Finding | Parameter default | ALB access logging is disabled. |
| [CF69_TP04](CF69_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | ALB access logging is disabled. |
| [CF69_TP05](CF69_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | ALB access logging is disabled. |
| [CF69_TN01](CF69_TN01.yaml) | TN_baseline | No finding | Direct configuration | ALB access logging is enabled with an S3 destination. |
| [CF69_TN02](CF69_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | ALB access logging is enabled with an S3 destination. |
| [CF69_TN03](CF69_TN03.yaml) | TN_baseline | No finding | Parameter default | ALB access logging is enabled with an S3 destination. |
| [CF69_TN04](CF69_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | ALB access logging is enabled with an S3 destination. |
| [CF69_TN05](CF69_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | ALB access logging is enabled with an S3 destination. |
| [CF69_FP01](CF69_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF69_FP02](CF69_FP02.yaml) | FP_challenge | No finding | Network load balancer listener type | The TCP-only NLB has no TLS listener eligible for these access logs. |
| [CF69_FP03](CF69_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | ALB access logging is enabled with an S3 destination. |
| [CF69_FP04](CF69_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | ALB access logging is enabled with an S3 destination. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF69_FP05](CF69_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | ALB access logging is enabled with an S3 destination. |
| [CF69_FN01](CF69_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | ALB access logging is disabled. |
| [CF69_FN02](CF69_FN02.yaml) | FN_challenge | Finding | Network load balancer listener type | The TLS listener needs NLB access logging but none is configured. |
| [CF69_FN03](CF69_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | ALB access logging is disabled. |
| [CF69_FN04](CF69_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | ALB access logging is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF69_FN05](CF69_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | ALB access logging is disabled. |
