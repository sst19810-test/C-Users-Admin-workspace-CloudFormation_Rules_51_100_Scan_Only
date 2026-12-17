# 52. Configure automatic ECR image scanning

`MOOLE_CR_AWS_163` | CKV_AWS_163 | LOW | RECOMMENDATION

Automatic scanning identifies vulnerabilities in repository images. Registry scanning rules can provide scan-on-push or continuous coverage.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF52_TP01](CF52_TP01.yaml) | TP_baseline | Finding | Direct configuration | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_TP02](CF52_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_TP03](CF52_TP03.yaml) | TP_baseline | Finding | Parameter default | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_TP04](CF52_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_TP05](CF52_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_TN01](CF52_TN01.yaml) | TN_baseline | No finding | Direct configuration | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_TN02](CF52_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_TN03](CF52_TN03.yaml) | TN_baseline | No finding | Parameter default | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_TN04](CF52_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_TN05](CF52_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_FP01](CF52_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF52_FP02](CF52_FP02.yaml) | FP_challenge | No finding | Registry scanning precedence | Matching registry scanning covers this repository even when its local flag is false. |
| [CF52_FP03](CF52_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_FP04](CF52_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | Repository scan-on-push is enabled; no registry override is declared. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF52_FP05](CF52_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_FN01](CF52_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_FN02](CF52_FN02.yaml) | FN_challenge | Finding | Registry scanning precedence | The registry configuration does not cover this repository, despite its local flag. |
| [CF52_FN03](CF52_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_FN04](CF52_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | No registry scanning configuration exists and repository scan-on-push is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF52_FN05](CF52_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | No registry scanning configuration exists and repository scan-on-push is disabled. |
