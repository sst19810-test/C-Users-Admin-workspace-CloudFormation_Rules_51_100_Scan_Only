# 60. Encrypt every ECS EFS connection

`MOOLE_CR_AWS_97` | CKV_AWS_97 | MEDIUM | RECOMMENDATION

Encryption in transit protects data exchanged between ECS tasks and their EFS volumes.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF60_TP01](CF60_TP01.yaml) | TP_baseline | Finding | Direct configuration | The EFS volume connection disables transport encryption. |
| [CF60_TP02](CF60_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The EFS volume connection disables transport encryption. |
| [CF60_TP03](CF60_TP03.yaml) | TP_baseline | Finding | Parameter default | The EFS volume connection disables transport encryption. |
| [CF60_TP04](CF60_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The EFS volume connection disables transport encryption. |
| [CF60_TP05](CF60_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The EFS volume connection disables transport encryption. |
| [CF60_TN01](CF60_TN01.yaml) | TN_baseline | No finding | Direct configuration | The EFS volume connection enables transport encryption. |
| [CF60_TN02](CF60_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The EFS volume connection enables transport encryption. |
| [CF60_TN03](CF60_TN03.yaml) | TN_baseline | No finding | Parameter default | The EFS volume connection enables transport encryption. |
| [CF60_TN04](CF60_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The EFS volume connection enables transport encryption. |
| [CF60_TN05](CF60_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The EFS volume connection enables transport encryption. |
| [CF60_FP01](CF60_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF60_FP02](CF60_FP02.yaml) | FP_challenge | No finding | EFS applicability across volumes | A host volume is outside the EFS encryption control. |
| [CF60_FP03](CF60_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The EFS volume connection enables transport encryption. |
| [CF60_FP04](CF60_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The EFS volume connection enables transport encryption. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF60_FP05](CF60_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The EFS volume connection enables transport encryption. |
| [CF60_FN01](CF60_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The EFS volume connection disables transport encryption. |
| [CF60_FN02](CF60_FN02.yaml) | FN_challenge | Finding | EFS applicability across volumes | A later EFS volume disables transit encryption. |
| [CF60_FN03](CF60_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The EFS volume connection disables transport encryption. |
| [CF60_FN04](CF60_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The EFS volume connection disables transport encryption. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF60_FN05](CF60_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The EFS volume connection disables transport encryption. |
