# 53. Prevent ECR image tag overwrites

`MOOLE_CR_AWS_51` | CKV_AWS_51 | LOW | RECOMMENDATION

Immutable tags protect image references from replacement. Exclusions invert mutability for matching tags, so every tag must remain immutable to satisfy this recommendation.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF53_TP01](CF53_TP01.yaml) | TP_baseline | Finding | Direct configuration | Existing image tags may be replaced. |
| [CF53_TP02](CF53_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | Existing image tags may be replaced. |
| [CF53_TP03](CF53_TP03.yaml) | TP_baseline | Finding | Parameter default | Existing image tags may be replaced. |
| [CF53_TP04](CF53_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | Existing image tags may be replaced. |
| [CF53_TP05](CF53_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | Existing image tags may be replaced. |
| [CF53_TN01](CF53_TN01.yaml) | TN_baseline | No finding | Direct configuration | Existing image tags cannot be replaced. |
| [CF53_TN02](CF53_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | Existing image tags cannot be replaced. |
| [CF53_TN03](CF53_TN03.yaml) | TN_baseline | No finding | Parameter default | Existing image tags cannot be replaced. |
| [CF53_TN04](CF53_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | Existing image tags cannot be replaced. |
| [CF53_TN05](CF53_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | Existing image tags cannot be replaced. |
| [CF53_FP01](CF53_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF53_FP02](CF53_FP02.yaml) | FP_challenge | No finding | Tag mutability exclusions | The exclusion covers every tag, making all tags immutable. |
| [CF53_FP03](CF53_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | Existing image tags cannot be replaced. |
| [CF53_FP04](CF53_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | Existing image tags cannot be replaced. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF53_FP05](CF53_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | Existing image tags cannot be replaced. |
| [CF53_FN01](CF53_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | Existing image tags may be replaced. |
| [CF53_FN02](CF53_FN02.yaml) | FN_challenge | Finding | Tag mutability exclusions | The exception makes release tags mutable. |
| [CF53_FN03](CF53_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | Existing image tags may be replaced. |
| [CF53_FN04](CF53_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | Existing image tags may be replaced. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF53_FN05](CF53_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | Existing image tags may be replaced. |
