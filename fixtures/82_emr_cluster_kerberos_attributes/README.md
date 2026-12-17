# 82. Ensure configured EMR Kerberos attributes include a realm

`MOOLE_CR_AWS_114` | CKV_AWS_114 | LOW | RECOMMENDATION

A Kerberos realm identifies the authentication domain used by EMR users and services. This rule checks Realm when KerberosAttributes are configured. Missing, null, empty and whitespace-only realm values are flagged. Resolved realms are accepted without requiring uppercase names. Resource conditions and parameter references are evaluated within this conditional authentication recommendation.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

These realm-missing/empty cases test configuration validation, not confirmed exploitable access.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF82_TP01](CF82_TP01.yaml) | TP_baseline | Finding | Direct configuration | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_TP02](CF82_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_TP03](CF82_TP03.yaml) | TP_baseline | Finding | Parameter default | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_TP04](CF82_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_TP05](CF82_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_TN01](CF82_TN01.yaml) | TN_baseline | No finding | Direct configuration | Configured Kerberos attributes name an authentication realm. |
| [CF82_TN02](CF82_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | Configured Kerberos attributes name an authentication realm. |
| [CF82_TN03](CF82_TN03.yaml) | TN_baseline | No finding | Parameter default | Configured Kerberos attributes name an authentication realm. |
| [CF82_TN04](CF82_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | Configured Kerberos attributes name an authentication realm. |
| [CF82_TN05](CF82_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | Configured Kerberos attributes name an authentication realm. |
| [CF82_FP01](CF82_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF82_FP02](CF82_FP02.yaml) | FP_challenge | No finding | Realm value validation | A non-empty lowercase realm satisfies this value-presence control. |
| [CF82_FP03](CF82_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | Configured Kerberos attributes name an authentication realm. |
| [CF82_FP04](CF82_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | Configured Kerberos attributes name an authentication realm. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF82_FP05](CF82_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | Configured Kerberos attributes name an authentication realm. |
| [CF82_FN01](CF82_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_FN02](CF82_FN02.yaml) | FN_challenge | Finding | Realm value validation | Whitespace does not name a Kerberos realm; this is a validation case. |
| [CF82_FN03](CF82_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_FN04](CF82_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF82_FN05](CF82_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
