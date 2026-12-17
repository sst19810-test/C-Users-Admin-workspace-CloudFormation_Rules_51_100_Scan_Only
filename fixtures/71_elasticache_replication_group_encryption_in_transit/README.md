# 71. Ensure ElastiCache replication groups enable encryption in transit

`MOOLE_CR_AWS_30` | CKV_AWS_30 | MEDIUM | SECURITY_FINDING

This rule checks whether an Amazon ElastiCache replication group enables encryption in transit. TLS reduces the risk that sensitive data is exposed while moving between applications and Valkey or Redis OSS nodes. The rule evaluates explicit TLS enablement or encryption reliably inherited by a secondary global-datastore member; a transit_encryption_mode of preferred still permits plaintext client connections and therefore does not prove that every connection is encrypted.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF71_TP01](CF71_TP01.yaml) | TP_baseline | Finding | Direct configuration | Redis OSS transit encryption is disabled. |
| [CF71_TP02](CF71_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | Redis OSS transit encryption is disabled. |
| [CF71_TP03](CF71_TP03.yaml) | TP_baseline | Finding | Parameter default | Redis OSS transit encryption is disabled. |
| [CF71_TP04](CF71_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | Redis OSS transit encryption is disabled. |
| [CF71_TP05](CF71_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | Redis OSS transit encryption is disabled. |
| [CF71_TN01](CF71_TN01.yaml) | TN_baseline | No finding | Direct configuration | Redis OSS transit encryption is enabled. |
| [CF71_TN02](CF71_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | Redis OSS transit encryption is enabled. |
| [CF71_TN03](CF71_TN03.yaml) | TN_baseline | No finding | Parameter default | Redis OSS transit encryption is enabled. |
| [CF71_TN04](CF71_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | Redis OSS transit encryption is enabled. |
| [CF71_TN05](CF71_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | Redis OSS transit encryption is enabled. |
| [CF71_FP01](CF71_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF71_FP02](CF71_FP02.yaml) | FP_challenge | No finding | Encryption support versus enforcement | Preferred mode enables encrypted connections; requiring TLS for every client is a separate control. |
| [CF71_FP03](CF71_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | Redis OSS transit encryption is enabled. |
| [CF71_FP04](CF71_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | Redis OSS transit encryption is enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF71_FP05](CF71_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | Redis OSS transit encryption is enabled. |
| [CF71_FN01](CF71_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | Redis OSS transit encryption is disabled. |
| [CF71_FN02](CF71_FN02.yaml) | FN_challenge | Finding | Encryption support versus enforcement | Omitted transit encryption on this Redis OSS group is disabled. |
| [CF71_FN03](CF71_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | Redis OSS transit encryption is disabled. |
| [CF71_FN04](CF71_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | Redis OSS transit encryption is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF71_FN05](CF71_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | Redis OSS transit encryption is disabled. |
