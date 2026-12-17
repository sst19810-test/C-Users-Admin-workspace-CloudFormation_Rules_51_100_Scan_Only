# 56. Ensure ECS container environment configuration does not expose hardcoded secrets

`MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | Custom Moole control; no exact Checkov ID | HIGH | SECURITY_FINDING

Passwords, tokens and private keys embedded in ECS container environment configuration can expose application access. This rule inspects every container for declared credential values, including supported template expressions and parameter defaults. Hardcoded credentials, invalid relevant settings and unresolved inputs needed for the assessment are flagged. Findings distinguish detected secret material from incomplete assessment.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF56_TP01](CF56_TP01.yaml) | TP_baseline | Finding | Direct configuration | A container environment variable embeds a synthetic password literal. |
| [CF56_TP02](CF56_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | A container environment variable embeds a synthetic password literal. |
| [CF56_TP03](CF56_TP03.yaml) | TP_baseline | Finding | Parameter default | A container environment variable embeds a synthetic password literal. |
| [CF56_TP04](CF56_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | A container environment variable embeds a synthetic password literal. |
| [CF56_TP05](CF56_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | A container environment variable embeds a synthetic password literal. |
| [CF56_TN01](CF56_TN01.yaml) | TN_baseline | No finding | Direct configuration | The environment contains only a non-secret log-level value. |
| [CF56_TN02](CF56_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The environment contains only a non-secret log-level value. |
| [CF56_TN03](CF56_TN03.yaml) | TN_baseline | No finding | Parameter default | The environment contains only a non-secret log-level value. |
| [CF56_TN04](CF56_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The environment contains only a non-secret log-level value. |
| [CF56_TN05](CF56_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The environment contains only a non-secret log-level value. |
| [CF56_FP01](CF56_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF56_FP02](CF56_FP02.yaml) | FP_challenge | No finding | Secret source and later container | Secrets.ValueFrom references Secrets Manager instead of embedding a password. |
| [CF56_FP03](CF56_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The environment contains only a non-secret log-level value. |
| [CF56_FP04](CF56_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The environment contains only a non-secret log-level value. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF56_FP05](CF56_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The environment contains only a non-secret log-level value. |
| [CF56_FN01](CF56_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | A container environment variable embeds a synthetic password literal. |
| [CF56_FN02](CF56_FN02.yaml) | FN_challenge | Finding | Secret source and later container | A later container embeds a synthetic secret. |
| [CF56_FN03](CF56_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | A container environment variable embeds a synthetic password literal. |
| [CF56_FN04](CF56_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | A container environment variable embeds a synthetic password literal. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF56_FN05](CF56_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | A container environment variable embeds a synthetic password literal. |
