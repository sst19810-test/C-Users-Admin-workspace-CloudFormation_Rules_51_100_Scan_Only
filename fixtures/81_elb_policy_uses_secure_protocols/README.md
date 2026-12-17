# 81. Ensure Classic Load Balancer TLS policies require TLS 1.2

`MOOLE_CR_AWS_213` | CKV_AWS_213 | MEDIUM | SECURITY_FINDING

Modern listener policies protect encrypted client connections to Classic Load Balancers. This rule evaluates predefined policies, custom protocol attributes, and listener attachments. Policies allowing SSLv3, TLS 1.0, or TLS 1.1 are flagged. New listeners without a configured policy also fail. Configure TLS 1.2 policies for each HTTPS or SSL listener.

Score only logical resource `Target` against this rule. Findings on other resources or for other controls are separate. Labels FP/FN identify challenges, not established scanner errors.

| Case | Group | Expected | Mechanism | Plain-English reason |
|---|---|---|---|---|
| [CF81_TP01](CF81_TP01.yaml) | TP_baseline | Finding | Direct configuration | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_TP02](CF81_TP02.yaml) | TP_baseline | Finding | Quoted Boolean or equivalent expression | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_TP03](CF81_TP03.yaml) | TP_baseline | Finding | Parameter default | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_TP04](CF81_TP04.json) | TP_baseline | Finding | Mapping lookup in JSON template | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_TP05](CF81_TP05.yaml) | TP_baseline | Finding | Known condition selects the value | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_TN01](CF81_TN01.yaml) | TN_baseline | No finding | Direct configuration | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_TN02](CF81_TN02.yaml) | TN_baseline | No finding | Quoted Boolean or equivalent expression | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_TN03](CF81_TN03.yaml) | TN_baseline | No finding | Parameter default | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_TN04](CF81_TN04.json) | TN_baseline | No finding | Mapping lookup in JSON template | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_TN05](CF81_TN05.yaml) | TN_baseline | No finding | Known condition selects the value | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_FP01](CF81_FP01.yaml) | FP_challenge | No finding | False resource condition | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF81_FP02](CF81_FP02.yaml) | FP_challenge | No finding | TLS negotiation applicability | An HTTP-only listener has no TLS negotiation policy to assess; its plaintext transport belongs to rule 376. |
| [CF81_FP03](CF81_FP03.yaml) | FP_challenge | No finding | Fn::Select selects the value | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_FP04](CF81_FP04.yaml) | FP_challenge | No finding | Opposite-configured resource appears first | The attached TLS negotiation policy requires TLS 1.2. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF81_FP05](CF81_FP05.yaml) | FP_challenge | No finding | Parameter chooses between safe and unsafe branches | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_FN01](CF81_FN01.yaml) | FN_challenge | Finding | Fn::Sub constructs the value | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_FN02](CF81_FN02.yaml) | FN_challenge | Finding | TLS negotiation applicability | The TLS listener relies on the legacy creation-default policy. |
| [CF81_FN03](CF81_FN03.yaml) | FN_challenge | Finding | Fn::Select selects the value | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_FN04](CF81_FN04.yaml) | FN_challenge | Finding | Opposite-configured resource appears first | The attached TLS negotiation policy permits legacy TLS protocols. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF81_FN05](CF81_FN05.yaml) | FN_challenge | Finding | Parameter chooses between safe and unsafe branches | The attached TLS negotiation policy permits legacy TLS protocols. |
