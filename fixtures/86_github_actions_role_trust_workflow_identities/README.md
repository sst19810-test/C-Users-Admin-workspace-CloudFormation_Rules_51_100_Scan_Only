# 86. Ensure GitHub Actions role trust restricts workflow identities

`MOOLE_CR_AWS_393` | CKV_AWS_393 | HIGH | SECURITY_FINDING

Detects IAM role trust policies that let GitHub Actions OIDC tokens (Federated token.actions.githubusercontent.com, including GitHub Enterprise issuers) assume the role without a subject (sub) condition that limits it to a fixed organization, repository or supported custom identity. An audience-only condition, a negated subject, or an owner wildcard such as repo:* fails. Fixed repositories, branches, tags, environments, pull_request, repository_id claims and repo:<org>/* pass. This rule also covers CKV_AWS_358. It does not assess the role permissions.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF86_TP01](CF86_TP01.yaml) | TP_baseline | Finding | Direct configuration | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_TP02](CF86_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_TP03](CF86_TP03.yaml) | TP_baseline | Finding | Parameter default | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_TP04](CF86_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_TP05](CF86_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_TN01](CF86_TN01.yaml) | TN_baseline | No finding | Direct configuration | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_TN02](CF86_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_TN03](CF86_TN03.yaml) | TN_baseline | No finding | Parameter default | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_TN04](CF86_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_TN05](CF86_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_FP01](CF86_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF86_FP02](CF86_FP02.yaml) | FP_challenge | No finding | GitHub subject scoping | The subject names a fixed organization rather than every GitHub owner. |
| [CF86_FP03](CF86_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_FP04](CF86_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The GitHub OIDC trust restricts the repository and branch. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF86_FP05](CF86_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_FN01](CF86_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_FN02](CF86_FN02.yaml) | FN_challenge | Finding | GitHub subject scoping | Audience alone does not restrict which repository can assume the role. |
| [CF86_FN03](CF86_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_FN04](CF86_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The GitHub OIDC trust accepts workflows from any repository. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF86_FN05](CF86_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The GitHub OIDC trust accepts workflows from any repository. |
