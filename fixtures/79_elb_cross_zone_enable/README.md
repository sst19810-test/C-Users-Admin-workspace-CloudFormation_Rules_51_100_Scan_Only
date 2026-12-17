# 79. Ensure multi-zone Classic Load Balancers enable cross-zone balancing

`MOOLE_CR_AWS_138` | CKV_AWS_138 | LOW | RECOMMENDATION

Cross-zone balancing distributes requests across healthy instances in enabled Availability Zones. This recommendation flags multi-zone Classic Load Balancers when CrossZone is false or omitted. Load balancers with one established zone do not require cross-zone balancing. The rule evaluates declared subnets, AvailabilityZones, supported references and conditions; invalid settings fail and unresolved applicability remains unknown.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF79_TP01](CF79_TP01.yaml) | TP_baseline | Finding | Direct configuration | Cross-zone load balancing is disabled. |
| [CF79_TP02](CF79_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | Cross-zone load balancing is disabled. |
| [CF79_TP03](CF79_TP03.yaml) | TP_baseline | Finding | Parameter default | Cross-zone load balancing is disabled. |
| [CF79_TP04](CF79_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | Cross-zone load balancing is disabled. |
| [CF79_TP05](CF79_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | Cross-zone load balancing is disabled. |
| [CF79_TN01](CF79_TN01.yaml) | TN_baseline | No finding | Direct configuration | Cross-zone load balancing is enabled. |
| [CF79_TN02](CF79_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | Cross-zone load balancing is enabled. |
| [CF79_TN03](CF79_TN03.yaml) | TN_baseline | No finding | Parameter default | Cross-zone load balancing is enabled. |
| [CF79_TN04](CF79_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | Cross-zone load balancing is enabled. |
| [CF79_TN05](CF79_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | Cross-zone load balancing is enabled. |
| [CF79_FP01](CF79_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF79_FP02](CF79_FP02.yaml) | FP_challenge | No finding | Independent ELB feature | Cross-zone balancing remains enabled alongside connection draining. |
| [CF79_FP03](CF79_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | Cross-zone load balancing is enabled. |
| [CF79_FP04](CF79_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | Cross-zone load balancing is enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF79_FP05](CF79_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | Cross-zone load balancing is enabled. |
| [CF79_FN01](CF79_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | Cross-zone load balancing is disabled. |
| [CF79_FN02](CF79_FN02.yaml) | FN_challenge | Finding | Independent ELB feature | Connection draining does not enable cross-zone balancing. |
| [CF79_FN03](CF79_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | Cross-zone load balancing is disabled. |
| [CF79_FN04](CF79_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | Cross-zone load balancing is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF79_FN05](CF79_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | Cross-zone load balancing is disabled. |
