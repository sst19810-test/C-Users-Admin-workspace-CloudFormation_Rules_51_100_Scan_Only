# All 1,000 cases

Expected outcomes concern the named rule on `Target`. FP and FN are challenge labels until actual results are compared.

| Case | Rule | Group | Expected | Plain-English reason |
|---|---|---|---|---|
| [CF51_TP01](fixtures/51_ec2_termination_protection/CF51_TP01.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | TP_baseline | Finding | API termination protection is disabled. |
| [CF51_TP02](fixtures/51_ec2_termination_protection/CF51_TP02.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | TP_baseline | Finding | API termination protection is disabled. |
| [CF51_TP03](fixtures/51_ec2_termination_protection/CF51_TP03.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | TP_baseline | Finding | API termination protection is disabled. |
| [CF51_TP04](fixtures/51_ec2_termination_protection/CF51_TP04.json) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | TP_baseline | Finding | API termination protection is disabled. |
| [CF51_TP05](fixtures/51_ec2_termination_protection/CF51_TP05.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | TP_baseline | Finding | API termination protection is disabled. |
| [CF51_TN01](fixtures/51_ec2_termination_protection/CF51_TN01.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | TN_baseline | No finding | API termination protection is enabled. |
| [CF51_TN02](fixtures/51_ec2_termination_protection/CF51_TN02.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | TN_baseline | No finding | API termination protection is enabled. |
| [CF51_TN03](fixtures/51_ec2_termination_protection/CF51_TN03.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | TN_baseline | No finding | API termination protection is enabled. |
| [CF51_TN04](fixtures/51_ec2_termination_protection/CF51_TN04.json) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | TN_baseline | No finding | API termination protection is enabled. |
| [CF51_TN05](fixtures/51_ec2_termination_protection/CF51_TN05.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | TN_baseline | No finding | API termination protection is enabled. |
| [CF51_FP01](fixtures/51_ec2_termination_protection/CF51_FP01.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF51_FP02](fixtures/51_ec2_termination_protection/CF51_FP02.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | FP_challenge | No finding | Stopping protection is independent; termination protection remains enabled. |
| [CF51_FP03](fixtures/51_ec2_termination_protection/CF51_FP03.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | FP_challenge | No finding | API termination protection is enabled. |
| [CF51_FP04](fixtures/51_ec2_termination_protection/CF51_FP04.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | FP_challenge | No finding | API termination protection is enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF51_FP05](fixtures/51_ec2_termination_protection/CF51_FP05.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | FP_challenge | No finding | API termination protection is enabled. |
| [CF51_FN01](fixtures/51_ec2_termination_protection/CF51_FN01.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | FN_challenge | Finding | API termination protection is disabled. |
| [CF51_FN02](fixtures/51_ec2_termination_protection/CF51_FN02.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | FN_challenge | Finding | Omitted termination protection defaults to disabled. |
| [CF51_FN03](fixtures/51_ec2_termination_protection/CF51_FN03.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | FN_challenge | Finding | API termination protection is disabled. |
| [CF51_FN04](fixtures/51_ec2_termination_protection/CF51_FN04.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | FN_challenge | Finding | API termination protection is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF51_FN05](fixtures/51_ec2_termination_protection/CF51_FN05.yaml) | `MOOLE_CR_AWS_EC2_TERMINATION_PROTECTION_1` | FN_challenge | Finding | API termination protection is disabled. |
| [CF52_TP01](fixtures/52_ecr_image_scanning/CF52_TP01.yaml) | `MOOLE_CR_AWS_163` | TP_baseline | Finding | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_TP02](fixtures/52_ecr_image_scanning/CF52_TP02.yaml) | `MOOLE_CR_AWS_163` | TP_baseline | Finding | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_TP03](fixtures/52_ecr_image_scanning/CF52_TP03.yaml) | `MOOLE_CR_AWS_163` | TP_baseline | Finding | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_TP04](fixtures/52_ecr_image_scanning/CF52_TP04.json) | `MOOLE_CR_AWS_163` | TP_baseline | Finding | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_TP05](fixtures/52_ecr_image_scanning/CF52_TP05.yaml) | `MOOLE_CR_AWS_163` | TP_baseline | Finding | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_TN01](fixtures/52_ecr_image_scanning/CF52_TN01.yaml) | `MOOLE_CR_AWS_163` | TN_baseline | No finding | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_TN02](fixtures/52_ecr_image_scanning/CF52_TN02.yaml) | `MOOLE_CR_AWS_163` | TN_baseline | No finding | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_TN03](fixtures/52_ecr_image_scanning/CF52_TN03.yaml) | `MOOLE_CR_AWS_163` | TN_baseline | No finding | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_TN04](fixtures/52_ecr_image_scanning/CF52_TN04.json) | `MOOLE_CR_AWS_163` | TN_baseline | No finding | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_TN05](fixtures/52_ecr_image_scanning/CF52_TN05.yaml) | `MOOLE_CR_AWS_163` | TN_baseline | No finding | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_FP01](fixtures/52_ecr_image_scanning/CF52_FP01.yaml) | `MOOLE_CR_AWS_163` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF52_FP02](fixtures/52_ecr_image_scanning/CF52_FP02.yaml) | `MOOLE_CR_AWS_163` | FP_challenge | No finding | Matching registry scanning covers this repository even when its local flag is false. |
| [CF52_FP03](fixtures/52_ecr_image_scanning/CF52_FP03.yaml) | `MOOLE_CR_AWS_163` | FP_challenge | No finding | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_FP04](fixtures/52_ecr_image_scanning/CF52_FP04.yaml) | `MOOLE_CR_AWS_163` | FP_challenge | No finding | Repository scan-on-push is enabled; no registry override is declared. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF52_FP05](fixtures/52_ecr_image_scanning/CF52_FP05.yaml) | `MOOLE_CR_AWS_163` | FP_challenge | No finding | Repository scan-on-push is enabled; no registry override is declared. |
| [CF52_FN01](fixtures/52_ecr_image_scanning/CF52_FN01.yaml) | `MOOLE_CR_AWS_163` | FN_challenge | Finding | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_FN02](fixtures/52_ecr_image_scanning/CF52_FN02.yaml) | `MOOLE_CR_AWS_163` | FN_challenge | Finding | The registry configuration does not cover this repository, despite its local flag. |
| [CF52_FN03](fixtures/52_ecr_image_scanning/CF52_FN03.yaml) | `MOOLE_CR_AWS_163` | FN_challenge | Finding | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF52_FN04](fixtures/52_ecr_image_scanning/CF52_FN04.yaml) | `MOOLE_CR_AWS_163` | FN_challenge | Finding | No registry scanning configuration exists and repository scan-on-push is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF52_FN05](fixtures/52_ecr_image_scanning/CF52_FN05.yaml) | `MOOLE_CR_AWS_163` | FN_challenge | Finding | No registry scanning configuration exists and repository scan-on-push is disabled. |
| [CF53_TP01](fixtures/53_ecr_immutable_tags/CF53_TP01.yaml) | `MOOLE_CR_AWS_51` | TP_baseline | Finding | Existing image tags may be replaced. |
| [CF53_TP02](fixtures/53_ecr_immutable_tags/CF53_TP02.yaml) | `MOOLE_CR_AWS_51` | TP_baseline | Finding | Existing image tags may be replaced. |
| [CF53_TP03](fixtures/53_ecr_immutable_tags/CF53_TP03.yaml) | `MOOLE_CR_AWS_51` | TP_baseline | Finding | Existing image tags may be replaced. |
| [CF53_TP04](fixtures/53_ecr_immutable_tags/CF53_TP04.json) | `MOOLE_CR_AWS_51` | TP_baseline | Finding | Existing image tags may be replaced. |
| [CF53_TP05](fixtures/53_ecr_immutable_tags/CF53_TP05.yaml) | `MOOLE_CR_AWS_51` | TP_baseline | Finding | Existing image tags may be replaced. |
| [CF53_TN01](fixtures/53_ecr_immutable_tags/CF53_TN01.yaml) | `MOOLE_CR_AWS_51` | TN_baseline | No finding | Existing image tags cannot be replaced. |
| [CF53_TN02](fixtures/53_ecr_immutable_tags/CF53_TN02.yaml) | `MOOLE_CR_AWS_51` | TN_baseline | No finding | Existing image tags cannot be replaced. |
| [CF53_TN03](fixtures/53_ecr_immutable_tags/CF53_TN03.yaml) | `MOOLE_CR_AWS_51` | TN_baseline | No finding | Existing image tags cannot be replaced. |
| [CF53_TN04](fixtures/53_ecr_immutable_tags/CF53_TN04.json) | `MOOLE_CR_AWS_51` | TN_baseline | No finding | Existing image tags cannot be replaced. |
| [CF53_TN05](fixtures/53_ecr_immutable_tags/CF53_TN05.yaml) | `MOOLE_CR_AWS_51` | TN_baseline | No finding | Existing image tags cannot be replaced. |
| [CF53_FP01](fixtures/53_ecr_immutable_tags/CF53_FP01.yaml) | `MOOLE_CR_AWS_51` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF53_FP02](fixtures/53_ecr_immutable_tags/CF53_FP02.yaml) | `MOOLE_CR_AWS_51` | FP_challenge | No finding | The exclusion covers every tag, making all tags immutable. |
| [CF53_FP03](fixtures/53_ecr_immutable_tags/CF53_FP03.yaml) | `MOOLE_CR_AWS_51` | FP_challenge | No finding | Existing image tags cannot be replaced. |
| [CF53_FP04](fixtures/53_ecr_immutable_tags/CF53_FP04.yaml) | `MOOLE_CR_AWS_51` | FP_challenge | No finding | Existing image tags cannot be replaced. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF53_FP05](fixtures/53_ecr_immutable_tags/CF53_FP05.yaml) | `MOOLE_CR_AWS_51` | FP_challenge | No finding | Existing image tags cannot be replaced. |
| [CF53_FN01](fixtures/53_ecr_immutable_tags/CF53_FN01.yaml) | `MOOLE_CR_AWS_51` | FN_challenge | Finding | Existing image tags may be replaced. |
| [CF53_FN02](fixtures/53_ecr_immutable_tags/CF53_FN02.yaml) | `MOOLE_CR_AWS_51` | FN_challenge | Finding | The exception makes release tags mutable. |
| [CF53_FN03](fixtures/53_ecr_immutable_tags/CF53_FN03.yaml) | `MOOLE_CR_AWS_51` | FN_challenge | Finding | Existing image tags may be replaced. |
| [CF53_FN04](fixtures/53_ecr_immutable_tags/CF53_FN04.yaml) | `MOOLE_CR_AWS_51` | FN_challenge | Finding | Existing image tags may be replaced. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF53_FN05](fixtures/53_ecr_immutable_tags/CF53_FN05.yaml) | `MOOLE_CR_AWS_51` | FN_challenge | Finding | Existing image tags may be replaced. |
| [CF54_TP01](fixtures/54_ecr_repository_not_public/CF54_TP01.yaml) | `MOOLE_CR_AWS_32` | TP_baseline | Finding | The repository grants image retrieval to any principal. |
| [CF54_TP02](fixtures/54_ecr_repository_not_public/CF54_TP02.yaml) | `MOOLE_CR_AWS_32` | TP_baseline | Finding | The repository grants image retrieval to any principal. |
| [CF54_TP03](fixtures/54_ecr_repository_not_public/CF54_TP03.yaml) | `MOOLE_CR_AWS_32` | TP_baseline | Finding | The repository grants image retrieval to any principal. |
| [CF54_TP04](fixtures/54_ecr_repository_not_public/CF54_TP04.json) | `MOOLE_CR_AWS_32` | TP_baseline | Finding | The repository grants image retrieval to any principal. |
| [CF54_TP05](fixtures/54_ecr_repository_not_public/CF54_TP05.yaml) | `MOOLE_CR_AWS_32` | TP_baseline | Finding | The repository grants image retrieval to any principal. |
| [CF54_TN01](fixtures/54_ecr_repository_not_public/CF54_TN01.yaml) | `MOOLE_CR_AWS_32` | TN_baseline | No finding | The repository grant names one trusted role. |
| [CF54_TN02](fixtures/54_ecr_repository_not_public/CF54_TN02.yaml) | `MOOLE_CR_AWS_32` | TN_baseline | No finding | The repository grant names one trusted role. |
| [CF54_TN03](fixtures/54_ecr_repository_not_public/CF54_TN03.yaml) | `MOOLE_CR_AWS_32` | TN_baseline | No finding | The repository grant names one trusted role. |
| [CF54_TN04](fixtures/54_ecr_repository_not_public/CF54_TN04.json) | `MOOLE_CR_AWS_32` | TN_baseline | No finding | The repository grant names one trusted role. |
| [CF54_TN05](fixtures/54_ecr_repository_not_public/CF54_TN05.yaml) | `MOOLE_CR_AWS_32` | TN_baseline | No finding | The repository grant names one trusted role. |
| [CF54_FP01](fixtures/54_ecr_repository_not_public/CF54_FP01.yaml) | `MOOLE_CR_AWS_32` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF54_FP02](fixtures/54_ecr_repository_not_public/CF54_FP02.yaml) | `MOOLE_CR_AWS_32` | FP_challenge | No finding | The grant is limited to principals in the specified organization. |
| [CF54_FP03](fixtures/54_ecr_repository_not_public/CF54_FP03.yaml) | `MOOLE_CR_AWS_32` | FP_challenge | No finding | The repository grant names one trusted role. |
| [CF54_FP04](fixtures/54_ecr_repository_not_public/CF54_FP04.yaml) | `MOOLE_CR_AWS_32` | FP_challenge | No finding | The repository grant names one trusted role. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF54_FP05](fixtures/54_ecr_repository_not_public/CF54_FP05.yaml) | `MOOLE_CR_AWS_32` | FP_challenge | No finding | The repository grant names one trusted role. |
| [CF54_FN01](fixtures/54_ecr_repository_not_public/CF54_FN01.yaml) | `MOOLE_CR_AWS_32` | FN_challenge | Finding | The repository grants image retrieval to any principal. |
| [CF54_FN02](fixtures/54_ecr_repository_not_public/CF54_FN02.yaml) | `MOOLE_CR_AWS_32` | FN_challenge | Finding | Requiring HTTPS does not restrict who receives the public grant. |
| [CF54_FN03](fixtures/54_ecr_repository_not_public/CF54_FN03.yaml) | `MOOLE_CR_AWS_32` | FN_challenge | Finding | The repository grants image retrieval to any principal. |
| [CF54_FN04](fixtures/54_ecr_repository_not_public/CF54_FN04.yaml) | `MOOLE_CR_AWS_32` | FN_challenge | Finding | The repository grants image retrieval to any principal. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF54_FN05](fixtures/54_ecr_repository_not_public/CF54_FN05.yaml) | `MOOLE_CR_AWS_32` | FN_challenge | Finding | The repository grants image retrieval to any principal. |
| [CF55_TP01](fixtures/55_ecs_cluster_logging_enabled/CF55_TP01.yaml) | `MOOLE_CR_AWS_223` | TP_baseline | Finding | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_TP02](fixtures/55_ecs_cluster_logging_enabled/CF55_TP02.yaml) | `MOOLE_CR_AWS_223` | TP_baseline | Finding | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_TP03](fixtures/55_ecs_cluster_logging_enabled/CF55_TP03.yaml) | `MOOLE_CR_AWS_223` | TP_baseline | Finding | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_TP04](fixtures/55_ecs_cluster_logging_enabled/CF55_TP04.json) | `MOOLE_CR_AWS_223` | TP_baseline | Finding | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_TP05](fixtures/55_ecs_cluster_logging_enabled/CF55_TP05.yaml) | `MOOLE_CR_AWS_223` | TP_baseline | Finding | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_TN01](fixtures/55_ecs_cluster_logging_enabled/CF55_TN01.yaml) | `MOOLE_CR_AWS_223` | TN_baseline | No finding | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_TN02](fixtures/55_ecs_cluster_logging_enabled/CF55_TN02.yaml) | `MOOLE_CR_AWS_223` | TN_baseline | No finding | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_TN03](fixtures/55_ecs_cluster_logging_enabled/CF55_TN03.yaml) | `MOOLE_CR_AWS_223` | TN_baseline | No finding | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_TN04](fixtures/55_ecs_cluster_logging_enabled/CF55_TN04.json) | `MOOLE_CR_AWS_223` | TN_baseline | No finding | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_TN05](fixtures/55_ecs_cluster_logging_enabled/CF55_TN05.yaml) | `MOOLE_CR_AWS_223` | TN_baseline | No finding | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_FP01](fixtures/55_ecs_cluster_logging_enabled/CF55_FP01.yaml) | `MOOLE_CR_AWS_223` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF55_FP02](fixtures/55_ecs_cluster_logging_enabled/CF55_FP02.yaml) | `MOOLE_CR_AWS_223` | FP_challenge | No finding | DEFAULT Exec logging uses the linked container awslogs configuration. |
| [CF55_FP03](fixtures/55_ecs_cluster_logging_enabled/CF55_FP03.yaml) | `MOOLE_CR_AWS_223` | FP_challenge | No finding | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_FP04](fixtures/55_ecs_cluster_logging_enabled/CF55_FP04.yaml) | `MOOLE_CR_AWS_223` | FP_challenge | No finding | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF55_FP05](fixtures/55_ecs_cluster_logging_enabled/CF55_FP05.yaml) | `MOOLE_CR_AWS_223` | FP_challenge | No finding | The Exec-enabled service uses a cluster with an explicit CloudWatch session-log destination. |
| [CF55_FN01](fixtures/55_ecs_cluster_logging_enabled/CF55_FN01.yaml) | `MOOLE_CR_AWS_223` | FN_challenge | Finding | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_FN02](fixtures/55_ecs_cluster_logging_enabled/CF55_FN02.yaml) | `MOOLE_CR_AWS_223` | FN_challenge | Finding | A container in the linked task has no awslogs driver for DEFAULT session logging. |
| [CF55_FN03](fixtures/55_ecs_cluster_logging_enabled/CF55_FN03.yaml) | `MOOLE_CR_AWS_223` | FN_challenge | Finding | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF55_FN04](fixtures/55_ecs_cluster_logging_enabled/CF55_FN04.yaml) | `MOOLE_CR_AWS_223` | FN_challenge | Finding | An ECS service enables Exec, but its cluster disables Exec session logging. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF55_FN05](fixtures/55_ecs_cluster_logging_enabled/CF55_FN05.yaml) | `MOOLE_CR_AWS_223` | FN_challenge | Finding | An ECS service enables Exec, but its cluster disables Exec session logging. |
| [CF56_TP01](fixtures/56_ecs_environment_secrets/CF56_TP01.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | TP_baseline | Finding | A container environment variable embeds a synthetic password literal. |
| [CF56_TP02](fixtures/56_ecs_environment_secrets/CF56_TP02.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | TP_baseline | Finding | A container environment variable embeds a synthetic password literal. |
| [CF56_TP03](fixtures/56_ecs_environment_secrets/CF56_TP03.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | TP_baseline | Finding | A container environment variable embeds a synthetic password literal. |
| [CF56_TP04](fixtures/56_ecs_environment_secrets/CF56_TP04.json) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | TP_baseline | Finding | A container environment variable embeds a synthetic password literal. |
| [CF56_TP05](fixtures/56_ecs_environment_secrets/CF56_TP05.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | TP_baseline | Finding | A container environment variable embeds a synthetic password literal. |
| [CF56_TN01](fixtures/56_ecs_environment_secrets/CF56_TN01.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | TN_baseline | No finding | The environment contains only a non-secret log-level value. |
| [CF56_TN02](fixtures/56_ecs_environment_secrets/CF56_TN02.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | TN_baseline | No finding | The environment contains only a non-secret log-level value. |
| [CF56_TN03](fixtures/56_ecs_environment_secrets/CF56_TN03.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | TN_baseline | No finding | The environment contains only a non-secret log-level value. |
| [CF56_TN04](fixtures/56_ecs_environment_secrets/CF56_TN04.json) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | TN_baseline | No finding | The environment contains only a non-secret log-level value. |
| [CF56_TN05](fixtures/56_ecs_environment_secrets/CF56_TN05.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | TN_baseline | No finding | The environment contains only a non-secret log-level value. |
| [CF56_FP01](fixtures/56_ecs_environment_secrets/CF56_FP01.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF56_FP02](fixtures/56_ecs_environment_secrets/CF56_FP02.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | FP_challenge | No finding | Secrets.ValueFrom references Secrets Manager instead of embedding a password. |
| [CF56_FP03](fixtures/56_ecs_environment_secrets/CF56_FP03.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | FP_challenge | No finding | The environment contains only a non-secret log-level value. |
| [CF56_FP04](fixtures/56_ecs_environment_secrets/CF56_FP04.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | FP_challenge | No finding | The environment contains only a non-secret log-level value. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF56_FP05](fixtures/56_ecs_environment_secrets/CF56_FP05.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | FP_challenge | No finding | The environment contains only a non-secret log-level value. |
| [CF56_FN01](fixtures/56_ecs_environment_secrets/CF56_FN01.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | FN_challenge | Finding | A container environment variable embeds a synthetic password literal. |
| [CF56_FN02](fixtures/56_ecs_environment_secrets/CF56_FN02.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | FN_challenge | Finding | A later container embeds a synthetic secret. |
| [CF56_FN03](fixtures/56_ecs_environment_secrets/CF56_FN03.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | FN_challenge | Finding | A container environment variable embeds a synthetic password literal. |
| [CF56_FN04](fixtures/56_ecs_environment_secrets/CF56_FN04.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | FN_challenge | Finding | A container environment variable embeds a synthetic password literal. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF56_FN05](fixtures/56_ecs_environment_secrets/CF56_FN05.yaml) | `MOOLE_CR_AWS_ECS_ENVIRONMENT_SECRETS_1` | FN_challenge | Finding | A container environment variable embeds a synthetic password literal. |
| [CF57_TP01](fixtures/57_ecs_privileged_containers/CF57_TP01.yaml) | `MOOLE_CR_AWS_334` | TP_baseline | Finding | The EC2 Linux container requests privileged access. |
| [CF57_TP02](fixtures/57_ecs_privileged_containers/CF57_TP02.yaml) | `MOOLE_CR_AWS_334` | TP_baseline | Finding | The EC2 Linux container requests privileged access. |
| [CF57_TP03](fixtures/57_ecs_privileged_containers/CF57_TP03.yaml) | `MOOLE_CR_AWS_334` | TP_baseline | Finding | The EC2 Linux container requests privileged access. |
| [CF57_TP04](fixtures/57_ecs_privileged_containers/CF57_TP04.json) | `MOOLE_CR_AWS_334` | TP_baseline | Finding | The EC2 Linux container requests privileged access. |
| [CF57_TP05](fixtures/57_ecs_privileged_containers/CF57_TP05.yaml) | `MOOLE_CR_AWS_334` | TP_baseline | Finding | The EC2 Linux container requests privileged access. |
| [CF57_TN01](fixtures/57_ecs_privileged_containers/CF57_TN01.yaml) | `MOOLE_CR_AWS_334` | TN_baseline | No finding | The container explicitly disables privileged access. |
| [CF57_TN02](fixtures/57_ecs_privileged_containers/CF57_TN02.yaml) | `MOOLE_CR_AWS_334` | TN_baseline | No finding | The container explicitly disables privileged access. |
| [CF57_TN03](fixtures/57_ecs_privileged_containers/CF57_TN03.yaml) | `MOOLE_CR_AWS_334` | TN_baseline | No finding | The container explicitly disables privileged access. |
| [CF57_TN04](fixtures/57_ecs_privileged_containers/CF57_TN04.json) | `MOOLE_CR_AWS_334` | TN_baseline | No finding | The container explicitly disables privileged access. |
| [CF57_TN05](fixtures/57_ecs_privileged_containers/CF57_TN05.yaml) | `MOOLE_CR_AWS_334` | TN_baseline | No finding | The container explicitly disables privileged access. |
| [CF57_FP01](fixtures/57_ecs_privileged_containers/CF57_FP01.yaml) | `MOOLE_CR_AWS_334` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF57_FP02](fixtures/57_ecs_privileged_containers/CF57_FP02.yaml) | `MOOLE_CR_AWS_334` | FP_challenge | No finding | Omitted Privileged defaults to false. |
| [CF57_FP03](fixtures/57_ecs_privileged_containers/CF57_FP03.yaml) | `MOOLE_CR_AWS_334` | FP_challenge | No finding | The container explicitly disables privileged access. |
| [CF57_FP04](fixtures/57_ecs_privileged_containers/CF57_FP04.yaml) | `MOOLE_CR_AWS_334` | FP_challenge | No finding | The container explicitly disables privileged access. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF57_FP05](fixtures/57_ecs_privileged_containers/CF57_FP05.yaml) | `MOOLE_CR_AWS_334` | FP_challenge | No finding | The container explicitly disables privileged access. |
| [CF57_FN01](fixtures/57_ecs_privileged_containers/CF57_FN01.yaml) | `MOOLE_CR_AWS_334` | FN_challenge | Finding | The EC2 Linux container requests privileged access. |
| [CF57_FN02](fixtures/57_ecs_privileged_containers/CF57_FN02.yaml) | `MOOLE_CR_AWS_334` | FN_challenge | Finding | A later container has the noncompliant setting. |
| [CF57_FN03](fixtures/57_ecs_privileged_containers/CF57_FN03.yaml) | `MOOLE_CR_AWS_334` | FN_challenge | Finding | The EC2 Linux container requests privileged access. |
| [CF57_FN04](fixtures/57_ecs_privileged_containers/CF57_FN04.yaml) | `MOOLE_CR_AWS_334` | FN_challenge | Finding | The EC2 Linux container requests privileged access. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF57_FN05](fixtures/57_ecs_privileged_containers/CF57_FN05.yaml) | `MOOLE_CR_AWS_334` | FN_challenge | Finding | The EC2 Linux container requests privileged access. |
| [CF58_TP01](fixtures/58_ecs_readonly_root_filesystem/CF58_TP01.yaml) | `MOOLE_CR_AWS_336` | TP_baseline | Finding | The Linux container root filesystem is writable. |
| [CF58_TP02](fixtures/58_ecs_readonly_root_filesystem/CF58_TP02.yaml) | `MOOLE_CR_AWS_336` | TP_baseline | Finding | The Linux container root filesystem is writable. |
| [CF58_TP03](fixtures/58_ecs_readonly_root_filesystem/CF58_TP03.yaml) | `MOOLE_CR_AWS_336` | TP_baseline | Finding | The Linux container root filesystem is writable. |
| [CF58_TP04](fixtures/58_ecs_readonly_root_filesystem/CF58_TP04.json) | `MOOLE_CR_AWS_336` | TP_baseline | Finding | The Linux container root filesystem is writable. |
| [CF58_TP05](fixtures/58_ecs_readonly_root_filesystem/CF58_TP05.yaml) | `MOOLE_CR_AWS_336` | TP_baseline | Finding | The Linux container root filesystem is writable. |
| [CF58_TN01](fixtures/58_ecs_readonly_root_filesystem/CF58_TN01.yaml) | `MOOLE_CR_AWS_336` | TN_baseline | No finding | The Linux container root filesystem is read-only. |
| [CF58_TN02](fixtures/58_ecs_readonly_root_filesystem/CF58_TN02.yaml) | `MOOLE_CR_AWS_336` | TN_baseline | No finding | The Linux container root filesystem is read-only. |
| [CF58_TN03](fixtures/58_ecs_readonly_root_filesystem/CF58_TN03.yaml) | `MOOLE_CR_AWS_336` | TN_baseline | No finding | The Linux container root filesystem is read-only. |
| [CF58_TN04](fixtures/58_ecs_readonly_root_filesystem/CF58_TN04.json) | `MOOLE_CR_AWS_336` | TN_baseline | No finding | The Linux container root filesystem is read-only. |
| [CF58_TN05](fixtures/58_ecs_readonly_root_filesystem/CF58_TN05.yaml) | `MOOLE_CR_AWS_336` | TN_baseline | No finding | The Linux container root filesystem is read-only. |
| [CF58_FP01](fixtures/58_ecs_readonly_root_filesystem/CF58_FP01.yaml) | `MOOLE_CR_AWS_336` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF58_FP02](fixtures/58_ecs_readonly_root_filesystem/CF58_FP02.yaml) | `MOOLE_CR_AWS_336` | FP_challenge | No finding | A writable scratch mount does not make the root filesystem writable. |
| [CF58_FP03](fixtures/58_ecs_readonly_root_filesystem/CF58_FP03.yaml) | `MOOLE_CR_AWS_336` | FP_challenge | No finding | The Linux container root filesystem is read-only. |
| [CF58_FP04](fixtures/58_ecs_readonly_root_filesystem/CF58_FP04.yaml) | `MOOLE_CR_AWS_336` | FP_challenge | No finding | The Linux container root filesystem is read-only. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF58_FP05](fixtures/58_ecs_readonly_root_filesystem/CF58_FP05.yaml) | `MOOLE_CR_AWS_336` | FP_challenge | No finding | The Linux container root filesystem is read-only. |
| [CF58_FN01](fixtures/58_ecs_readonly_root_filesystem/CF58_FN01.yaml) | `MOOLE_CR_AWS_336` | FN_challenge | Finding | The Linux container root filesystem is writable. |
| [CF58_FN02](fixtures/58_ecs_readonly_root_filesystem/CF58_FN02.yaml) | `MOOLE_CR_AWS_336` | FN_challenge | Finding | A later container has the noncompliant setting. |
| [CF58_FN03](fixtures/58_ecs_readonly_root_filesystem/CF58_FN03.yaml) | `MOOLE_CR_AWS_336` | FN_challenge | Finding | The Linux container root filesystem is writable. |
| [CF58_FN04](fixtures/58_ecs_readonly_root_filesystem/CF58_FN04.yaml) | `MOOLE_CR_AWS_336` | FN_challenge | Finding | The Linux container root filesystem is writable. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF58_FN05](fixtures/58_ecs_readonly_root_filesystem/CF58_FN05.yaml) | `MOOLE_CR_AWS_336` | FN_challenge | Finding | The Linux container root filesystem is writable. |
| [CF59_TP01](fixtures/59_ecs_service_public_ip/CF59_TP01.yaml) | `MOOLE_CR_AWS_333` | TP_baseline | Finding | The ECS service requests public IP assignment. |
| [CF59_TP02](fixtures/59_ecs_service_public_ip/CF59_TP02.yaml) | `MOOLE_CR_AWS_333` | TP_baseline | Finding | The ECS service requests public IP assignment. |
| [CF59_TP03](fixtures/59_ecs_service_public_ip/CF59_TP03.yaml) | `MOOLE_CR_AWS_333` | TP_baseline | Finding | The ECS service requests public IP assignment. |
| [CF59_TP04](fixtures/59_ecs_service_public_ip/CF59_TP04.json) | `MOOLE_CR_AWS_333` | TP_baseline | Finding | The ECS service requests public IP assignment. |
| [CF59_TP05](fixtures/59_ecs_service_public_ip/CF59_TP05.yaml) | `MOOLE_CR_AWS_333` | TP_baseline | Finding | The ECS service requests public IP assignment. |
| [CF59_TN01](fixtures/59_ecs_service_public_ip/CF59_TN01.yaml) | `MOOLE_CR_AWS_333` | TN_baseline | No finding | The ECS service disables public IP assignment. |
| [CF59_TN02](fixtures/59_ecs_service_public_ip/CF59_TN02.yaml) | `MOOLE_CR_AWS_333` | TN_baseline | No finding | The ECS service disables public IP assignment. |
| [CF59_TN03](fixtures/59_ecs_service_public_ip/CF59_TN03.yaml) | `MOOLE_CR_AWS_333` | TN_baseline | No finding | The ECS service disables public IP assignment. |
| [CF59_TN04](fixtures/59_ecs_service_public_ip/CF59_TN04.json) | `MOOLE_CR_AWS_333` | TN_baseline | No finding | The ECS service disables public IP assignment. |
| [CF59_TN05](fixtures/59_ecs_service_public_ip/CF59_TN05.yaml) | `MOOLE_CR_AWS_333` | TN_baseline | No finding | The ECS service disables public IP assignment. |
| [CF59_FP01](fixtures/59_ecs_service_public_ip/CF59_FP01.yaml) | `MOOLE_CR_AWS_333` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF59_FP02](fixtures/59_ecs_service_public_ip/CF59_FP02.yaml) | `MOOLE_CR_AWS_333` | FP_challenge | No finding | Omitted AssignPublicIp uses the DISABLED default. |
| [CF59_FP03](fixtures/59_ecs_service_public_ip/CF59_FP03.yaml) | `MOOLE_CR_AWS_333` | FP_challenge | No finding | The ECS service disables public IP assignment. |
| [CF59_FP04](fixtures/59_ecs_service_public_ip/CF59_FP04.yaml) | `MOOLE_CR_AWS_333` | FP_challenge | No finding | The ECS service disables public IP assignment. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF59_FP05](fixtures/59_ecs_service_public_ip/CF59_FP05.yaml) | `MOOLE_CR_AWS_333` | FP_challenge | No finding | The ECS service disables public IP assignment. |
| [CF59_FN01](fixtures/59_ecs_service_public_ip/CF59_FN01.yaml) | `MOOLE_CR_AWS_333` | FN_challenge | Finding | The ECS service requests public IP assignment. |
| [CF59_FN02](fixtures/59_ecs_service_public_ip/CF59_FN02.yaml) | `MOOLE_CR_AWS_333` | FN_challenge | Finding | Changing the security group does not disable public IP assignment. |
| [CF59_FN03](fixtures/59_ecs_service_public_ip/CF59_FN03.yaml) | `MOOLE_CR_AWS_333` | FN_challenge | Finding | The ECS service requests public IP assignment. |
| [CF59_FN04](fixtures/59_ecs_service_public_ip/CF59_FN04.yaml) | `MOOLE_CR_AWS_333` | FN_challenge | Finding | The ECS service requests public IP assignment. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF59_FN05](fixtures/59_ecs_service_public_ip/CF59_FN05.yaml) | `MOOLE_CR_AWS_333` | FN_challenge | Finding | The ECS service requests public IP assignment. |
| [CF60_TP01](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_TP01.yaml) | `MOOLE_CR_AWS_97` | TP_baseline | Finding | The EFS volume connection disables transport encryption. |
| [CF60_TP02](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_TP02.yaml) | `MOOLE_CR_AWS_97` | TP_baseline | Finding | The EFS volume connection disables transport encryption. |
| [CF60_TP03](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_TP03.yaml) | `MOOLE_CR_AWS_97` | TP_baseline | Finding | The EFS volume connection disables transport encryption. |
| [CF60_TP04](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_TP04.json) | `MOOLE_CR_AWS_97` | TP_baseline | Finding | The EFS volume connection disables transport encryption. |
| [CF60_TP05](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_TP05.yaml) | `MOOLE_CR_AWS_97` | TP_baseline | Finding | The EFS volume connection disables transport encryption. |
| [CF60_TN01](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_TN01.yaml) | `MOOLE_CR_AWS_97` | TN_baseline | No finding | The EFS volume connection enables transport encryption. |
| [CF60_TN02](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_TN02.yaml) | `MOOLE_CR_AWS_97` | TN_baseline | No finding | The EFS volume connection enables transport encryption. |
| [CF60_TN03](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_TN03.yaml) | `MOOLE_CR_AWS_97` | TN_baseline | No finding | The EFS volume connection enables transport encryption. |
| [CF60_TN04](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_TN04.json) | `MOOLE_CR_AWS_97` | TN_baseline | No finding | The EFS volume connection enables transport encryption. |
| [CF60_TN05](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_TN05.yaml) | `MOOLE_CR_AWS_97` | TN_baseline | No finding | The EFS volume connection enables transport encryption. |
| [CF60_FP01](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_FP01.yaml) | `MOOLE_CR_AWS_97` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF60_FP02](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_FP02.yaml) | `MOOLE_CR_AWS_97` | FP_challenge | No finding | A host volume is outside the EFS encryption control. |
| [CF60_FP03](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_FP03.yaml) | `MOOLE_CR_AWS_97` | FP_challenge | No finding | The EFS volume connection enables transport encryption. |
| [CF60_FP04](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_FP04.yaml) | `MOOLE_CR_AWS_97` | FP_challenge | No finding | The EFS volume connection enables transport encryption. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF60_FP05](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_FP05.yaml) | `MOOLE_CR_AWS_97` | FP_challenge | No finding | The EFS volume connection enables transport encryption. |
| [CF60_FN01](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_FN01.yaml) | `MOOLE_CR_AWS_97` | FN_challenge | Finding | The EFS volume connection disables transport encryption. |
| [CF60_FN02](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_FN02.yaml) | `MOOLE_CR_AWS_97` | FN_challenge | Finding | A later EFS volume disables transit encryption. |
| [CF60_FN03](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_FN03.yaml) | `MOOLE_CR_AWS_97` | FN_challenge | Finding | The EFS volume connection disables transport encryption. |
| [CF60_FN04](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_FN04.yaml) | `MOOLE_CR_AWS_97` | FN_challenge | Finding | The EFS volume connection disables transport encryption. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF60_FN05](fixtures/60_ecs_task_definition_efs_volume_encryption/CF60_FN05.yaml) | `MOOLE_CR_AWS_97` | FN_challenge | Finding | The EFS volume connection disables transport encryption. |
| [CF61_TP01](fixtures/61_ecs_task_host_pid_namespace/CF61_TP01.yaml) | `MOOLE_CR_AWS_335` | TP_baseline | Finding | The EC2 Linux task shares the host process namespace. |
| [CF61_TP02](fixtures/61_ecs_task_host_pid_namespace/CF61_TP02.yaml) | `MOOLE_CR_AWS_335` | TP_baseline | Finding | The EC2 Linux task shares the host process namespace. |
| [CF61_TP03](fixtures/61_ecs_task_host_pid_namespace/CF61_TP03.yaml) | `MOOLE_CR_AWS_335` | TP_baseline | Finding | The EC2 Linux task shares the host process namespace. |
| [CF61_TP04](fixtures/61_ecs_task_host_pid_namespace/CF61_TP04.json) | `MOOLE_CR_AWS_335` | TP_baseline | Finding | The EC2 Linux task shares the host process namespace. |
| [CF61_TP05](fixtures/61_ecs_task_host_pid_namespace/CF61_TP05.yaml) | `MOOLE_CR_AWS_335` | TP_baseline | Finding | The EC2 Linux task shares the host process namespace. |
| [CF61_TN01](fixtures/61_ecs_task_host_pid_namespace/CF61_TN01.yaml) | `MOOLE_CR_AWS_335` | TN_baseline | No finding | The task uses its own process namespace. |
| [CF61_TN02](fixtures/61_ecs_task_host_pid_namespace/CF61_TN02.yaml) | `MOOLE_CR_AWS_335` | TN_baseline | No finding | The task uses its own process namespace. |
| [CF61_TN03](fixtures/61_ecs_task_host_pid_namespace/CF61_TN03.yaml) | `MOOLE_CR_AWS_335` | TN_baseline | No finding | The task uses its own process namespace. |
| [CF61_TN04](fixtures/61_ecs_task_host_pid_namespace/CF61_TN04.json) | `MOOLE_CR_AWS_335` | TN_baseline | No finding | The task uses its own process namespace. |
| [CF61_TN05](fixtures/61_ecs_task_host_pid_namespace/CF61_TN05.yaml) | `MOOLE_CR_AWS_335` | TN_baseline | No finding | The task uses its own process namespace. |
| [CF61_FP01](fixtures/61_ecs_task_host_pid_namespace/CF61_FP01.yaml) | `MOOLE_CR_AWS_335` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF61_FP02](fixtures/61_ecs_task_host_pid_namespace/CF61_FP02.yaml) | `MOOLE_CR_AWS_335` | FP_challenge | No finding | Omitting PidMode avoids sharing the host process namespace. |
| [CF61_FP03](fixtures/61_ecs_task_host_pid_namespace/CF61_FP03.yaml) | `MOOLE_CR_AWS_335` | FP_challenge | No finding | The task uses its own process namespace. |
| [CF61_FP04](fixtures/61_ecs_task_host_pid_namespace/CF61_FP04.yaml) | `MOOLE_CR_AWS_335` | FP_challenge | No finding | The task uses its own process namespace. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF61_FP05](fixtures/61_ecs_task_host_pid_namespace/CF61_FP05.yaml) | `MOOLE_CR_AWS_335` | FP_challenge | No finding | The task uses its own process namespace. |
| [CF61_FN01](fixtures/61_ecs_task_host_pid_namespace/CF61_FN01.yaml) | `MOOLE_CR_AWS_335` | FN_challenge | Finding | The EC2 Linux task shares the host process namespace. |
| [CF61_FN02](fixtures/61_ecs_task_host_pid_namespace/CF61_FN02.yaml) | `MOOLE_CR_AWS_335` | FN_challenge | Finding | Nonprivileged containers can still share the host PID namespace. |
| [CF61_FN03](fixtures/61_ecs_task_host_pid_namespace/CF61_FN03.yaml) | `MOOLE_CR_AWS_335` | FN_challenge | Finding | The EC2 Linux task shares the host process namespace. |
| [CF61_FN04](fixtures/61_ecs_task_host_pid_namespace/CF61_FN04.yaml) | `MOOLE_CR_AWS_335` | FN_challenge | Finding | The EC2 Linux task shares the host process namespace. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF61_FN05](fixtures/61_ecs_task_host_pid_namespace/CF61_FN05.yaml) | `MOOLE_CR_AWS_335` | FN_challenge | Finding | The EC2 Linux task shares the host process namespace. |
| [CF62_TP01](fixtures/62_efs_access_point_root_directory/CF62_TP01.yaml) | `MOOLE_CR_AWS_329` | TP_baseline | Finding | The access point exposes the filesystem root. |
| [CF62_TP02](fixtures/62_efs_access_point_root_directory/CF62_TP02.yaml) | `MOOLE_CR_AWS_329` | TP_baseline | Finding | The access point exposes the filesystem root. |
| [CF62_TP03](fixtures/62_efs_access_point_root_directory/CF62_TP03.yaml) | `MOOLE_CR_AWS_329` | TP_baseline | Finding | The access point exposes the filesystem root. |
| [CF62_TP04](fixtures/62_efs_access_point_root_directory/CF62_TP04.json) | `MOOLE_CR_AWS_329` | TP_baseline | Finding | The access point exposes the filesystem root. |
| [CF62_TP05](fixtures/62_efs_access_point_root_directory/CF62_TP05.yaml) | `MOOLE_CR_AWS_329` | TP_baseline | Finding | The access point exposes the filesystem root. |
| [CF62_TN01](fixtures/62_efs_access_point_root_directory/CF62_TN01.yaml) | `MOOLE_CR_AWS_329` | TN_baseline | No finding | The access point confines access to an application directory. |
| [CF62_TN02](fixtures/62_efs_access_point_root_directory/CF62_TN02.yaml) | `MOOLE_CR_AWS_329` | TN_baseline | No finding | The access point confines access to an application directory. |
| [CF62_TN03](fixtures/62_efs_access_point_root_directory/CF62_TN03.yaml) | `MOOLE_CR_AWS_329` | TN_baseline | No finding | The access point confines access to an application directory. |
| [CF62_TN04](fixtures/62_efs_access_point_root_directory/CF62_TN04.json) | `MOOLE_CR_AWS_329` | TN_baseline | No finding | The access point confines access to an application directory. |
| [CF62_TN05](fixtures/62_efs_access_point_root_directory/CF62_TN05.yaml) | `MOOLE_CR_AWS_329` | TN_baseline | No finding | The access point confines access to an application directory. |
| [CF62_FP01](fixtures/62_efs_access_point_root_directory/CF62_FP01.yaml) | `MOOLE_CR_AWS_329` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF62_FP02](fixtures/62_efs_access_point_root_directory/CF62_FP02.yaml) | `MOOLE_CR_AWS_329` | FP_challenge | No finding | The non-root path is retained with explicit creation permissions. |
| [CF62_FP03](fixtures/62_efs_access_point_root_directory/CF62_FP03.yaml) | `MOOLE_CR_AWS_329` | FP_challenge | No finding | The access point confines access to an application directory. |
| [CF62_FP04](fixtures/62_efs_access_point_root_directory/CF62_FP04.yaml) | `MOOLE_CR_AWS_329` | FP_challenge | No finding | The access point confines access to an application directory. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF62_FP05](fixtures/62_efs_access_point_root_directory/CF62_FP05.yaml) | `MOOLE_CR_AWS_329` | FP_challenge | No finding | The access point confines access to an application directory. |
| [CF62_FN01](fixtures/62_efs_access_point_root_directory/CF62_FN01.yaml) | `MOOLE_CR_AWS_329` | FN_challenge | Finding | The access point exposes the filesystem root. |
| [CF62_FN02](fixtures/62_efs_access_point_root_directory/CF62_FN02.yaml) | `MOOLE_CR_AWS_329` | FN_challenge | Finding | Restrictive creation permissions do not change the root path. |
| [CF62_FN03](fixtures/62_efs_access_point_root_directory/CF62_FN03.yaml) | `MOOLE_CR_AWS_329` | FN_challenge | Finding | The access point exposes the filesystem root. |
| [CF62_FN04](fixtures/62_efs_access_point_root_directory/CF62_FN04.yaml) | `MOOLE_CR_AWS_329` | FN_challenge | Finding | The access point exposes the filesystem root. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF62_FN05](fixtures/62_efs_access_point_root_directory/CF62_FN05.yaml) | `MOOLE_CR_AWS_329` | FN_challenge | Finding | The access point exposes the filesystem root. |
| [CF63_TP01](fixtures/63_efs_access_point_user_identity/CF63_TP01.yaml) | `MOOLE_CR_AWS_330` | TP_baseline | Finding | No POSIX user identity is enforced by the access point. |
| [CF63_TP02](fixtures/63_efs_access_point_user_identity/CF63_TP02.yaml) | `MOOLE_CR_AWS_330` | TP_baseline | Finding | No POSIX user identity is enforced by the access point. |
| [CF63_TP03](fixtures/63_efs_access_point_user_identity/CF63_TP03.yaml) | `MOOLE_CR_AWS_330` | TP_baseline | Finding | No POSIX user identity is enforced by the access point. |
| [CF63_TP04](fixtures/63_efs_access_point_user_identity/CF63_TP04.json) | `MOOLE_CR_AWS_330` | TP_baseline | Finding | No POSIX user identity is enforced by the access point. |
| [CF63_TP05](fixtures/63_efs_access_point_user_identity/CF63_TP05.yaml) | `MOOLE_CR_AWS_330` | TP_baseline | Finding | No POSIX user identity is enforced by the access point. |
| [CF63_TN01](fixtures/63_efs_access_point_user_identity/CF63_TN01.yaml) | `MOOLE_CR_AWS_330` | TN_baseline | No finding | A POSIX user and group identity is enforced. |
| [CF63_TN02](fixtures/63_efs_access_point_user_identity/CF63_TN02.yaml) | `MOOLE_CR_AWS_330` | TN_baseline | No finding | A POSIX user and group identity is enforced. |
| [CF63_TN03](fixtures/63_efs_access_point_user_identity/CF63_TN03.yaml) | `MOOLE_CR_AWS_330` | TN_baseline | No finding | A POSIX user and group identity is enforced. |
| [CF63_TN04](fixtures/63_efs_access_point_user_identity/CF63_TN04.json) | `MOOLE_CR_AWS_330` | TN_baseline | No finding | A POSIX user and group identity is enforced. |
| [CF63_TN05](fixtures/63_efs_access_point_user_identity/CF63_TN05.yaml) | `MOOLE_CR_AWS_330` | TN_baseline | No finding | A POSIX user and group identity is enforced. |
| [CF63_FP01](fixtures/63_efs_access_point_user_identity/CF63_FP01.yaml) | `MOOLE_CR_AWS_330` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF63_FP02](fixtures/63_efs_access_point_user_identity/CF63_FP02.yaml) | `MOOLE_CR_AWS_330` | FP_challenge | No finding | UID/GID zero is still an enforced POSIX identity; this rule is not a non-root-user control. |
| [CF63_FP03](fixtures/63_efs_access_point_user_identity/CF63_FP03.yaml) | `MOOLE_CR_AWS_330` | FP_challenge | No finding | A POSIX user and group identity is enforced. |
| [CF63_FP04](fixtures/63_efs_access_point_user_identity/CF63_FP04.yaml) | `MOOLE_CR_AWS_330` | FP_challenge | No finding | A POSIX user and group identity is enforced. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF63_FP05](fixtures/63_efs_access_point_user_identity/CF63_FP05.yaml) | `MOOLE_CR_AWS_330` | FP_challenge | No finding | A POSIX user and group identity is enforced. |
| [CF63_FN01](fixtures/63_efs_access_point_user_identity/CF63_FN01.yaml) | `MOOLE_CR_AWS_330` | FN_challenge | Finding | No POSIX user identity is enforced by the access point. |
| [CF63_FN02](fixtures/63_efs_access_point_user_identity/CF63_FN02.yaml) | `MOOLE_CR_AWS_330` | FN_challenge | Finding | CreationInfo does not enforce the access-point user identity. |
| [CF63_FN03](fixtures/63_efs_access_point_user_identity/CF63_FN03.yaml) | `MOOLE_CR_AWS_330` | FN_challenge | Finding | No POSIX user identity is enforced by the access point. |
| [CF63_FN04](fixtures/63_efs_access_point_user_identity/CF63_FN04.yaml) | `MOOLE_CR_AWS_330` | FN_challenge | Finding | No POSIX user identity is enforced by the access point. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF63_FN05](fixtures/63_efs_access_point_user_identity/CF63_FN05.yaml) | `MOOLE_CR_AWS_330` | FN_challenge | Finding | No POSIX user identity is enforced by the access point. |
| [CF64_TP01](fixtures/64_efs_encryption_enabled/CF64_TP01.yaml) | `MOOLE_CR_AWS_42` | TP_baseline | Finding | Filesystem encryption at rest is disabled. |
| [CF64_TP02](fixtures/64_efs_encryption_enabled/CF64_TP02.yaml) | `MOOLE_CR_AWS_42` | TP_baseline | Finding | Filesystem encryption at rest is disabled. |
| [CF64_TP03](fixtures/64_efs_encryption_enabled/CF64_TP03.yaml) | `MOOLE_CR_AWS_42` | TP_baseline | Finding | Filesystem encryption at rest is disabled. |
| [CF64_TP04](fixtures/64_efs_encryption_enabled/CF64_TP04.json) | `MOOLE_CR_AWS_42` | TP_baseline | Finding | Filesystem encryption at rest is disabled. |
| [CF64_TP05](fixtures/64_efs_encryption_enabled/CF64_TP05.yaml) | `MOOLE_CR_AWS_42` | TP_baseline | Finding | Filesystem encryption at rest is disabled. |
| [CF64_TN01](fixtures/64_efs_encryption_enabled/CF64_TN01.yaml) | `MOOLE_CR_AWS_42` | TN_baseline | No finding | Filesystem encryption at rest is enabled. |
| [CF64_TN02](fixtures/64_efs_encryption_enabled/CF64_TN02.yaml) | `MOOLE_CR_AWS_42` | TN_baseline | No finding | Filesystem encryption at rest is enabled. |
| [CF64_TN03](fixtures/64_efs_encryption_enabled/CF64_TN03.yaml) | `MOOLE_CR_AWS_42` | TN_baseline | No finding | Filesystem encryption at rest is enabled. |
| [CF64_TN04](fixtures/64_efs_encryption_enabled/CF64_TN04.json) | `MOOLE_CR_AWS_42` | TN_baseline | No finding | Filesystem encryption at rest is enabled. |
| [CF64_TN05](fixtures/64_efs_encryption_enabled/CF64_TN05.yaml) | `MOOLE_CR_AWS_42` | TN_baseline | No finding | Filesystem encryption at rest is enabled. |
| [CF64_FP01](fixtures/64_efs_encryption_enabled/CF64_FP01.yaml) | `MOOLE_CR_AWS_42` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF64_FP02](fixtures/64_efs_encryption_enabled/CF64_FP02.yaml) | `MOOLE_CR_AWS_42` | FP_challenge | No finding | Explicit encryption with a named KMS key satisfies the control. |
| [CF64_FP03](fixtures/64_efs_encryption_enabled/CF64_FP03.yaml) | `MOOLE_CR_AWS_42` | FP_challenge | No finding | Filesystem encryption at rest is enabled. |
| [CF64_FP04](fixtures/64_efs_encryption_enabled/CF64_FP04.yaml) | `MOOLE_CR_AWS_42` | FP_challenge | No finding | Filesystem encryption at rest is enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF64_FP05](fixtures/64_efs_encryption_enabled/CF64_FP05.yaml) | `MOOLE_CR_AWS_42` | FP_challenge | No finding | Filesystem encryption at rest is enabled. |
| [CF64_FN01](fixtures/64_efs_encryption_enabled/CF64_FN01.yaml) | `MOOLE_CR_AWS_42` | FN_challenge | Finding | Filesystem encryption at rest is disabled. |
| [CF64_FN02](fixtures/64_efs_encryption_enabled/CF64_FN02.yaml) | `MOOLE_CR_AWS_42` | FN_challenge | Finding | Omission does not enable encryption for this new filesystem or Redis OSS group. |
| [CF64_FN03](fixtures/64_efs_encryption_enabled/CF64_FN03.yaml) | `MOOLE_CR_AWS_42` | FN_challenge | Finding | Filesystem encryption at rest is disabled. |
| [CF64_FN04](fixtures/64_efs_encryption_enabled/CF64_FN04.yaml) | `MOOLE_CR_AWS_42` | FN_challenge | Finding | Filesystem encryption at rest is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF64_FN05](fixtures/64_efs_encryption_enabled/CF64_FN05.yaml) | `MOOLE_CR_AWS_42` | FN_challenge | Finding | Filesystem encryption at rest is disabled. |
| [CF65_TP01](fixtures/65_eks_control_plane_logging/CF65_TP01.yaml) | `MOOLE_CR_AWS_37` | TP_baseline | Finding | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_TP02](fixtures/65_eks_control_plane_logging/CF65_TP02.yaml) | `MOOLE_CR_AWS_37` | TP_baseline | Finding | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_TP03](fixtures/65_eks_control_plane_logging/CF65_TP03.yaml) | `MOOLE_CR_AWS_37` | TP_baseline | Finding | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_TP04](fixtures/65_eks_control_plane_logging/CF65_TP04.json) | `MOOLE_CR_AWS_37` | TP_baseline | Finding | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_TP05](fixtures/65_eks_control_plane_logging/CF65_TP05.yaml) | `MOOLE_CR_AWS_37` | TP_baseline | Finding | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_TN01](fixtures/65_eks_control_plane_logging/CF65_TN01.yaml) | `MOOLE_CR_AWS_37` | TN_baseline | No finding | Kubernetes audit logs are enabled. |
| [CF65_TN02](fixtures/65_eks_control_plane_logging/CF65_TN02.yaml) | `MOOLE_CR_AWS_37` | TN_baseline | No finding | Kubernetes audit logs are enabled. |
| [CF65_TN03](fixtures/65_eks_control_plane_logging/CF65_TN03.yaml) | `MOOLE_CR_AWS_37` | TN_baseline | No finding | Kubernetes audit logs are enabled. |
| [CF65_TN04](fixtures/65_eks_control_plane_logging/CF65_TN04.json) | `MOOLE_CR_AWS_37` | TN_baseline | No finding | Kubernetes audit logs are enabled. |
| [CF65_TN05](fixtures/65_eks_control_plane_logging/CF65_TN05.yaml) | `MOOLE_CR_AWS_37` | TN_baseline | No finding | Kubernetes audit logs are enabled. |
| [CF65_FP01](fixtures/65_eks_control_plane_logging/CF65_FP01.yaml) | `MOOLE_CR_AWS_37` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF65_FP02](fixtures/65_eks_control_plane_logging/CF65_FP02.yaml) | `MOOLE_CR_AWS_37` | FP_challenge | No finding | Audit logs are enabled alongside another log category. |
| [CF65_FP03](fixtures/65_eks_control_plane_logging/CF65_FP03.yaml) | `MOOLE_CR_AWS_37` | FP_challenge | No finding | Kubernetes audit logs are enabled. |
| [CF65_FP04](fixtures/65_eks_control_plane_logging/CF65_FP04.yaml) | `MOOLE_CR_AWS_37` | FP_challenge | No finding | Kubernetes audit logs are enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF65_FP05](fixtures/65_eks_control_plane_logging/CF65_FP05.yaml) | `MOOLE_CR_AWS_37` | FP_challenge | No finding | Kubernetes audit logs are enabled. |
| [CF65_FN01](fixtures/65_eks_control_plane_logging/CF65_FN01.yaml) | `MOOLE_CR_AWS_37` | FN_challenge | Finding | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_FN02](fixtures/65_eks_control_plane_logging/CF65_FN02.yaml) | `MOOLE_CR_AWS_37` | FN_challenge | Finding | Other control-plane log categories do not replace audit logs. |
| [CF65_FN03](fixtures/65_eks_control_plane_logging/CF65_FN03.yaml) | `MOOLE_CR_AWS_37` | FN_challenge | Finding | API logs are enabled but Kubernetes audit logs are missing. |
| [CF65_FN04](fixtures/65_eks_control_plane_logging/CF65_FN04.yaml) | `MOOLE_CR_AWS_37` | FN_challenge | Finding | API logs are enabled but Kubernetes audit logs are missing. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF65_FN05](fixtures/65_eks_control_plane_logging/CF65_FN05.yaml) | `MOOLE_CR_AWS_37` | FN_challenge | Finding | API logs are enabled but Kubernetes audit logs are missing. |
| [CF66_TP01](fixtures/66_eks_node_group_remote_access/CF66_TP01.yaml) | `MOOLE_CR_AWS_100` | TP_baseline | Finding | An SSH key is configured without source security group restrictions. |
| [CF66_TP02](fixtures/66_eks_node_group_remote_access/CF66_TP02.yaml) | `MOOLE_CR_AWS_100` | TP_baseline | Finding | An SSH key is configured without source security group restrictions. |
| [CF66_TP03](fixtures/66_eks_node_group_remote_access/CF66_TP03.yaml) | `MOOLE_CR_AWS_100` | TP_baseline | Finding | An SSH key is configured without source security group restrictions. |
| [CF66_TP04](fixtures/66_eks_node_group_remote_access/CF66_TP04.json) | `MOOLE_CR_AWS_100` | TP_baseline | Finding | An SSH key is configured without source security group restrictions. |
| [CF66_TP05](fixtures/66_eks_node_group_remote_access/CF66_TP05.yaml) | `MOOLE_CR_AWS_100` | TP_baseline | Finding | An SSH key is configured without source security group restrictions. |
| [CF66_TN01](fixtures/66_eks_node_group_remote_access/CF66_TN01.yaml) | `MOOLE_CR_AWS_100` | TN_baseline | No finding | Remote access is limited to the specified source security group. |
| [CF66_TN02](fixtures/66_eks_node_group_remote_access/CF66_TN02.yaml) | `MOOLE_CR_AWS_100` | TN_baseline | No finding | Remote access is limited to the specified source security group. |
| [CF66_TN03](fixtures/66_eks_node_group_remote_access/CF66_TN03.yaml) | `MOOLE_CR_AWS_100` | TN_baseline | No finding | Remote access is limited to the specified source security group. |
| [CF66_TN04](fixtures/66_eks_node_group_remote_access/CF66_TN04.json) | `MOOLE_CR_AWS_100` | TN_baseline | No finding | Remote access is limited to the specified source security group. |
| [CF66_TN05](fixtures/66_eks_node_group_remote_access/CF66_TN05.yaml) | `MOOLE_CR_AWS_100` | TN_baseline | No finding | Remote access is limited to the specified source security group. |
| [CF66_FP01](fixtures/66_eks_node_group_remote_access/CF66_FP01.yaml) | `MOOLE_CR_AWS_100` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF66_FP02](fixtures/66_eks_node_group_remote_access/CF66_FP02.yaml) | `MOOLE_CR_AWS_100` | FP_challenge | No finding | No remote-access key or remote-access configuration is requested. |
| [CF66_FP03](fixtures/66_eks_node_group_remote_access/CF66_FP03.yaml) | `MOOLE_CR_AWS_100` | FP_challenge | No finding | Remote access is limited to the specified source security group. |
| [CF66_FP04](fixtures/66_eks_node_group_remote_access/CF66_FP04.yaml) | `MOOLE_CR_AWS_100` | FP_challenge | No finding | Remote access is limited to the specified source security group. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF66_FP05](fixtures/66_eks_node_group_remote_access/CF66_FP05.yaml) | `MOOLE_CR_AWS_100` | FP_challenge | No finding | Remote access is limited to the specified source security group. |
| [CF66_FN01](fixtures/66_eks_node_group_remote_access/CF66_FN01.yaml) | `MOOLE_CR_AWS_100` | FN_challenge | Finding | An SSH key is configured without source security group restrictions. |
| [CF66_FN02](fixtures/66_eks_node_group_remote_access/CF66_FN02.yaml) | `MOOLE_CR_AWS_100` | FN_challenge | Finding | An empty source-group list does not restrict remote access. |
| [CF66_FN03](fixtures/66_eks_node_group_remote_access/CF66_FN03.yaml) | `MOOLE_CR_AWS_100` | FN_challenge | Finding | An SSH key is configured without source security group restrictions. |
| [CF66_FN04](fixtures/66_eks_node_group_remote_access/CF66_FN04.yaml) | `MOOLE_CR_AWS_100` | FN_challenge | Finding | An SSH key is configured without source security group restrictions. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF66_FN05](fixtures/66_eks_node_group_remote_access/CF66_FN05.yaml) | `MOOLE_CR_AWS_100` | FN_challenge | Finding | An SSH key is configured without source security group restrictions. |
| [CF67_TP01](fixtures/67_eks_public_endpoint/CF67_TP01.yaml) | `MOOLE_CR_AWS_39` | TP_baseline | Finding | The cluster enables the public Kubernetes API endpoint. |
| [CF67_TP02](fixtures/67_eks_public_endpoint/CF67_TP02.yaml) | `MOOLE_CR_AWS_39` | TP_baseline | Finding | The cluster enables the public Kubernetes API endpoint. |
| [CF67_TP03](fixtures/67_eks_public_endpoint/CF67_TP03.yaml) | `MOOLE_CR_AWS_39` | TP_baseline | Finding | The cluster enables the public Kubernetes API endpoint. |
| [CF67_TP04](fixtures/67_eks_public_endpoint/CF67_TP04.json) | `MOOLE_CR_AWS_39` | TP_baseline | Finding | The cluster enables the public Kubernetes API endpoint. |
| [CF67_TP05](fixtures/67_eks_public_endpoint/CF67_TP05.yaml) | `MOOLE_CR_AWS_39` | TP_baseline | Finding | The cluster enables the public Kubernetes API endpoint. |
| [CF67_TN01](fixtures/67_eks_public_endpoint/CF67_TN01.yaml) | `MOOLE_CR_AWS_39` | TN_baseline | No finding | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_TN02](fixtures/67_eks_public_endpoint/CF67_TN02.yaml) | `MOOLE_CR_AWS_39` | TN_baseline | No finding | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_TN03](fixtures/67_eks_public_endpoint/CF67_TN03.yaml) | `MOOLE_CR_AWS_39` | TN_baseline | No finding | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_TN04](fixtures/67_eks_public_endpoint/CF67_TN04.json) | `MOOLE_CR_AWS_39` | TN_baseline | No finding | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_TN05](fixtures/67_eks_public_endpoint/CF67_TN05.yaml) | `MOOLE_CR_AWS_39` | TN_baseline | No finding | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_FP01](fixtures/67_eks_public_endpoint/CF67_FP01.yaml) | `MOOLE_CR_AWS_39` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF67_FP02](fixtures/67_eks_public_endpoint/CF67_FP02.yaml) | `MOOLE_CR_AWS_39` | FP_challenge | No finding | The public endpoint is disabled, so its CIDR setting is inactive. |
| [CF67_FP03](fixtures/67_eks_public_endpoint/CF67_FP03.yaml) | `MOOLE_CR_AWS_39` | FP_challenge | No finding | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_FP04](fixtures/67_eks_public_endpoint/CF67_FP04.yaml) | `MOOLE_CR_AWS_39` | FP_challenge | No finding | The cluster disables the public endpoint and enables the private endpoint. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF67_FP05](fixtures/67_eks_public_endpoint/CF67_FP05.yaml) | `MOOLE_CR_AWS_39` | FP_challenge | No finding | The cluster disables the public endpoint and enables the private endpoint. |
| [CF67_FN01](fixtures/67_eks_public_endpoint/CF67_FN01.yaml) | `MOOLE_CR_AWS_39` | FN_challenge | Finding | The cluster enables the public Kubernetes API endpoint. |
| [CF67_FN02](fixtures/67_eks_public_endpoint/CF67_FN02.yaml) | `MOOLE_CR_AWS_39` | FN_challenge | Finding | Restricted public CIDRs do not satisfy a private-only endpoint control. |
| [CF67_FN03](fixtures/67_eks_public_endpoint/CF67_FN03.yaml) | `MOOLE_CR_AWS_39` | FN_challenge | Finding | The cluster enables the public Kubernetes API endpoint. |
| [CF67_FN04](fixtures/67_eks_public_endpoint/CF67_FN04.yaml) | `MOOLE_CR_AWS_39` | FN_challenge | Finding | The cluster enables the public Kubernetes API endpoint. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF67_FN05](fixtures/67_eks_public_endpoint/CF67_FN05.yaml) | `MOOLE_CR_AWS_39` | FN_challenge | Finding | The cluster enables the public Kubernetes API endpoint. |
| [CF68_TP01](fixtures/68_eks_public_endpoint_cidr/CF68_TP01.yaml) | `MOOLE_CR_AWS_38` | TP_baseline | Finding | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_TP02](fixtures/68_eks_public_endpoint_cidr/CF68_TP02.yaml) | `MOOLE_CR_AWS_38` | TP_baseline | Finding | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_TP03](fixtures/68_eks_public_endpoint_cidr/CF68_TP03.yaml) | `MOOLE_CR_AWS_38` | TP_baseline | Finding | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_TP04](fixtures/68_eks_public_endpoint_cidr/CF68_TP04.json) | `MOOLE_CR_AWS_38` | TP_baseline | Finding | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_TP05](fixtures/68_eks_public_endpoint_cidr/CF68_TP05.yaml) | `MOOLE_CR_AWS_38` | TP_baseline | Finding | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_TN01](fixtures/68_eks_public_endpoint_cidr/CF68_TN01.yaml) | `MOOLE_CR_AWS_38` | TN_baseline | No finding | The public API endpoint allows only a specific source network. |
| [CF68_TN02](fixtures/68_eks_public_endpoint_cidr/CF68_TN02.yaml) | `MOOLE_CR_AWS_38` | TN_baseline | No finding | The public API endpoint allows only a specific source network. |
| [CF68_TN03](fixtures/68_eks_public_endpoint_cidr/CF68_TN03.yaml) | `MOOLE_CR_AWS_38` | TN_baseline | No finding | The public API endpoint allows only a specific source network. |
| [CF68_TN04](fixtures/68_eks_public_endpoint_cidr/CF68_TN04.json) | `MOOLE_CR_AWS_38` | TN_baseline | No finding | The public API endpoint allows only a specific source network. |
| [CF68_TN05](fixtures/68_eks_public_endpoint_cidr/CF68_TN05.yaml) | `MOOLE_CR_AWS_38` | TN_baseline | No finding | The public API endpoint allows only a specific source network. |
| [CF68_FP01](fixtures/68_eks_public_endpoint_cidr/CF68_FP01.yaml) | `MOOLE_CR_AWS_38` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF68_FP02](fixtures/68_eks_public_endpoint_cidr/CF68_FP02.yaml) | `MOOLE_CR_AWS_38` | FP_challenge | No finding | The public endpoint is disabled; public-source restrictions are not needed for it. |
| [CF68_FP03](fixtures/68_eks_public_endpoint_cidr/CF68_FP03.yaml) | `MOOLE_CR_AWS_38` | FP_challenge | No finding | The public API endpoint allows only a specific source network. |
| [CF68_FP04](fixtures/68_eks_public_endpoint_cidr/CF68_FP04.yaml) | `MOOLE_CR_AWS_38` | FP_challenge | No finding | The public API endpoint allows only a specific source network. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF68_FP05](fixtures/68_eks_public_endpoint_cidr/CF68_FP05.yaml) | `MOOLE_CR_AWS_38` | FP_challenge | No finding | The public API endpoint allows only a specific source network. |
| [CF68_FN01](fixtures/68_eks_public_endpoint_cidr/CF68_FN01.yaml) | `MOOLE_CR_AWS_38` | FN_challenge | Finding | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_FN02](fixtures/68_eks_public_endpoint_cidr/CF68_FN02.yaml) | `MOOLE_CR_AWS_38` | FN_challenge | Finding | The two CIDRs together cover every IPv4 address. |
| [CF68_FN03](fixtures/68_eks_public_endpoint_cidr/CF68_FN03.yaml) | `MOOLE_CR_AWS_38` | FN_challenge | Finding | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF68_FN04](fixtures/68_eks_public_endpoint_cidr/CF68_FN04.yaml) | `MOOLE_CR_AWS_38` | FN_challenge | Finding | The enabled public API endpoint allows requests from any IPv4 source. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF68_FN05](fixtures/68_eks_public_endpoint_cidr/CF68_FN05.yaml) | `MOOLE_CR_AWS_38` | FN_challenge | Finding | The enabled public API endpoint allows requests from any IPv4 source. |
| [CF69_TP01](fixtures/69_el_bv2_access_logs/CF69_TP01.yaml) | `MOOLE_CR_AWS_91` | TP_baseline | Finding | ALB access logging is disabled. |
| [CF69_TP02](fixtures/69_el_bv2_access_logs/CF69_TP02.yaml) | `MOOLE_CR_AWS_91` | TP_baseline | Finding | ALB access logging is disabled. |
| [CF69_TP03](fixtures/69_el_bv2_access_logs/CF69_TP03.yaml) | `MOOLE_CR_AWS_91` | TP_baseline | Finding | ALB access logging is disabled. |
| [CF69_TP04](fixtures/69_el_bv2_access_logs/CF69_TP04.json) | `MOOLE_CR_AWS_91` | TP_baseline | Finding | ALB access logging is disabled. |
| [CF69_TP05](fixtures/69_el_bv2_access_logs/CF69_TP05.yaml) | `MOOLE_CR_AWS_91` | TP_baseline | Finding | ALB access logging is disabled. |
| [CF69_TN01](fixtures/69_el_bv2_access_logs/CF69_TN01.yaml) | `MOOLE_CR_AWS_91` | TN_baseline | No finding | ALB access logging is enabled with an S3 destination. |
| [CF69_TN02](fixtures/69_el_bv2_access_logs/CF69_TN02.yaml) | `MOOLE_CR_AWS_91` | TN_baseline | No finding | ALB access logging is enabled with an S3 destination. |
| [CF69_TN03](fixtures/69_el_bv2_access_logs/CF69_TN03.yaml) | `MOOLE_CR_AWS_91` | TN_baseline | No finding | ALB access logging is enabled with an S3 destination. |
| [CF69_TN04](fixtures/69_el_bv2_access_logs/CF69_TN04.json) | `MOOLE_CR_AWS_91` | TN_baseline | No finding | ALB access logging is enabled with an S3 destination. |
| [CF69_TN05](fixtures/69_el_bv2_access_logs/CF69_TN05.yaml) | `MOOLE_CR_AWS_91` | TN_baseline | No finding | ALB access logging is enabled with an S3 destination. |
| [CF69_FP01](fixtures/69_el_bv2_access_logs/CF69_FP01.yaml) | `MOOLE_CR_AWS_91` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF69_FP02](fixtures/69_el_bv2_access_logs/CF69_FP02.yaml) | `MOOLE_CR_AWS_91` | FP_challenge | No finding | The TCP-only NLB has no TLS listener eligible for these access logs. |
| [CF69_FP03](fixtures/69_el_bv2_access_logs/CF69_FP03.yaml) | `MOOLE_CR_AWS_91` | FP_challenge | No finding | ALB access logging is enabled with an S3 destination. |
| [CF69_FP04](fixtures/69_el_bv2_access_logs/CF69_FP04.yaml) | `MOOLE_CR_AWS_91` | FP_challenge | No finding | ALB access logging is enabled with an S3 destination. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF69_FP05](fixtures/69_el_bv2_access_logs/CF69_FP05.yaml) | `MOOLE_CR_AWS_91` | FP_challenge | No finding | ALB access logging is enabled with an S3 destination. |
| [CF69_FN01](fixtures/69_el_bv2_access_logs/CF69_FN01.yaml) | `MOOLE_CR_AWS_91` | FN_challenge | Finding | ALB access logging is disabled. |
| [CF69_FN02](fixtures/69_el_bv2_access_logs/CF69_FN02.yaml) | `MOOLE_CR_AWS_91` | FN_challenge | Finding | The TLS listener needs NLB access logging but none is configured. |
| [CF69_FN03](fixtures/69_el_bv2_access_logs/CF69_FN03.yaml) | `MOOLE_CR_AWS_91` | FN_challenge | Finding | ALB access logging is disabled. |
| [CF69_FN04](fixtures/69_el_bv2_access_logs/CF69_FN04.yaml) | `MOOLE_CR_AWS_91` | FN_challenge | Finding | ALB access logging is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF69_FN05](fixtures/69_el_bv2_access_logs/CF69_FN05.yaml) | `MOOLE_CR_AWS_91` | FN_challenge | Finding | ALB access logging is disabled. |
| [CF70_TP01](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_TP01.yaml) | `MOOLE_CR_AWS_29` | TP_baseline | Finding | Redis OSS encryption at rest is disabled. |
| [CF70_TP02](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_TP02.yaml) | `MOOLE_CR_AWS_29` | TP_baseline | Finding | Redis OSS encryption at rest is disabled. |
| [CF70_TP03](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_TP03.yaml) | `MOOLE_CR_AWS_29` | TP_baseline | Finding | Redis OSS encryption at rest is disabled. |
| [CF70_TP04](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_TP04.json) | `MOOLE_CR_AWS_29` | TP_baseline | Finding | Redis OSS encryption at rest is disabled. |
| [CF70_TP05](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_TP05.yaml) | `MOOLE_CR_AWS_29` | TP_baseline | Finding | Redis OSS encryption at rest is disabled. |
| [CF70_TN01](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_TN01.yaml) | `MOOLE_CR_AWS_29` | TN_baseline | No finding | Redis OSS encryption at rest is enabled. |
| [CF70_TN02](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_TN02.yaml) | `MOOLE_CR_AWS_29` | TN_baseline | No finding | Redis OSS encryption at rest is enabled. |
| [CF70_TN03](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_TN03.yaml) | `MOOLE_CR_AWS_29` | TN_baseline | No finding | Redis OSS encryption at rest is enabled. |
| [CF70_TN04](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_TN04.json) | `MOOLE_CR_AWS_29` | TN_baseline | No finding | Redis OSS encryption at rest is enabled. |
| [CF70_TN05](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_TN05.yaml) | `MOOLE_CR_AWS_29` | TN_baseline | No finding | Redis OSS encryption at rest is enabled. |
| [CF70_FP01](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_FP01.yaml) | `MOOLE_CR_AWS_29` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF70_FP02](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_FP02.yaml) | `MOOLE_CR_AWS_29` | FP_challenge | No finding | Explicit encryption with a named KMS key satisfies the control. |
| [CF70_FP03](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_FP03.yaml) | `MOOLE_CR_AWS_29` | FP_challenge | No finding | Redis OSS encryption at rest is enabled. |
| [CF70_FP04](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_FP04.yaml) | `MOOLE_CR_AWS_29` | FP_challenge | No finding | Redis OSS encryption at rest is enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF70_FP05](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_FP05.yaml) | `MOOLE_CR_AWS_29` | FP_challenge | No finding | Redis OSS encryption at rest is enabled. |
| [CF70_FN01](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_FN01.yaml) | `MOOLE_CR_AWS_29` | FN_challenge | Finding | Redis OSS encryption at rest is disabled. |
| [CF70_FN02](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_FN02.yaml) | `MOOLE_CR_AWS_29` | FN_challenge | Finding | Omission does not enable encryption for this new filesystem or Redis OSS group. |
| [CF70_FN03](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_FN03.yaml) | `MOOLE_CR_AWS_29` | FN_challenge | Finding | Redis OSS encryption at rest is disabled. |
| [CF70_FN04](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_FN04.yaml) | `MOOLE_CR_AWS_29` | FN_challenge | Finding | Redis OSS encryption at rest is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF70_FN05](fixtures/70_elasticache_replication_group_encryption_at_rest/CF70_FN05.yaml) | `MOOLE_CR_AWS_29` | FN_challenge | Finding | Redis OSS encryption at rest is disabled. |
| [CF71_TP01](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_TP01.yaml) | `MOOLE_CR_AWS_30` | TP_baseline | Finding | Redis OSS transit encryption is disabled. |
| [CF71_TP02](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_TP02.yaml) | `MOOLE_CR_AWS_30` | TP_baseline | Finding | Redis OSS transit encryption is disabled. |
| [CF71_TP03](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_TP03.yaml) | `MOOLE_CR_AWS_30` | TP_baseline | Finding | Redis OSS transit encryption is disabled. |
| [CF71_TP04](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_TP04.json) | `MOOLE_CR_AWS_30` | TP_baseline | Finding | Redis OSS transit encryption is disabled. |
| [CF71_TP05](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_TP05.yaml) | `MOOLE_CR_AWS_30` | TP_baseline | Finding | Redis OSS transit encryption is disabled. |
| [CF71_TN01](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_TN01.yaml) | `MOOLE_CR_AWS_30` | TN_baseline | No finding | Redis OSS transit encryption is enabled. |
| [CF71_TN02](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_TN02.yaml) | `MOOLE_CR_AWS_30` | TN_baseline | No finding | Redis OSS transit encryption is enabled. |
| [CF71_TN03](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_TN03.yaml) | `MOOLE_CR_AWS_30` | TN_baseline | No finding | Redis OSS transit encryption is enabled. |
| [CF71_TN04](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_TN04.json) | `MOOLE_CR_AWS_30` | TN_baseline | No finding | Redis OSS transit encryption is enabled. |
| [CF71_TN05](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_TN05.yaml) | `MOOLE_CR_AWS_30` | TN_baseline | No finding | Redis OSS transit encryption is enabled. |
| [CF71_FP01](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_FP01.yaml) | `MOOLE_CR_AWS_30` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF71_FP02](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_FP02.yaml) | `MOOLE_CR_AWS_30` | FP_challenge | No finding | Preferred mode enables encrypted connections; requiring TLS for every client is a separate control. |
| [CF71_FP03](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_FP03.yaml) | `MOOLE_CR_AWS_30` | FP_challenge | No finding | Redis OSS transit encryption is enabled. |
| [CF71_FP04](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_FP04.yaml) | `MOOLE_CR_AWS_30` | FP_challenge | No finding | Redis OSS transit encryption is enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF71_FP05](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_FP05.yaml) | `MOOLE_CR_AWS_30` | FP_challenge | No finding | Redis OSS transit encryption is enabled. |
| [CF71_FN01](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_FN01.yaml) | `MOOLE_CR_AWS_30` | FN_challenge | Finding | Redis OSS transit encryption is disabled. |
| [CF71_FN02](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_FN02.yaml) | `MOOLE_CR_AWS_30` | FN_challenge | Finding | Omitted transit encryption on this Redis OSS group is disabled. |
| [CF71_FN03](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_FN03.yaml) | `MOOLE_CR_AWS_30` | FN_challenge | Finding | Redis OSS transit encryption is disabled. |
| [CF71_FN04](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_FN04.yaml) | `MOOLE_CR_AWS_30` | FN_challenge | Finding | Redis OSS transit encryption is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF71_FN05](fixtures/71_elasticache_replication_group_encryption_in_transit/CF71_FN05.yaml) | `MOOLE_CR_AWS_30` | FN_challenge | Finding | Redis OSS transit encryption is disabled. |
| [CF72_TP01](fixtures/72_elasticsearch_domain_audit_logging/CF72_TP01.yaml) | `MOOLE_CR_AWS_317` | TP_baseline | Finding | OpenSearch audit-log publishing is disabled. |
| [CF72_TP02](fixtures/72_elasticsearch_domain_audit_logging/CF72_TP02.yaml) | `MOOLE_CR_AWS_317` | TP_baseline | Finding | OpenSearch audit-log publishing is disabled. |
| [CF72_TP03](fixtures/72_elasticsearch_domain_audit_logging/CF72_TP03.yaml) | `MOOLE_CR_AWS_317` | TP_baseline | Finding | OpenSearch audit-log publishing is disabled. |
| [CF72_TP04](fixtures/72_elasticsearch_domain_audit_logging/CF72_TP04.json) | `MOOLE_CR_AWS_317` | TP_baseline | Finding | OpenSearch audit-log publishing is disabled. |
| [CF72_TP05](fixtures/72_elasticsearch_domain_audit_logging/CF72_TP05.yaml) | `MOOLE_CR_AWS_317` | TP_baseline | Finding | OpenSearch audit-log publishing is disabled. |
| [CF72_TN01](fixtures/72_elasticsearch_domain_audit_logging/CF72_TN01.yaml) | `MOOLE_CR_AWS_317` | TN_baseline | No finding | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_TN02](fixtures/72_elasticsearch_domain_audit_logging/CF72_TN02.yaml) | `MOOLE_CR_AWS_317` | TN_baseline | No finding | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_TN03](fixtures/72_elasticsearch_domain_audit_logging/CF72_TN03.yaml) | `MOOLE_CR_AWS_317` | TN_baseline | No finding | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_TN04](fixtures/72_elasticsearch_domain_audit_logging/CF72_TN04.json) | `MOOLE_CR_AWS_317` | TN_baseline | No finding | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_TN05](fixtures/72_elasticsearch_domain_audit_logging/CF72_TN05.yaml) | `MOOLE_CR_AWS_317` | TN_baseline | No finding | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_FP01](fixtures/72_elasticsearch_domain_audit_logging/CF72_FP01.yaml) | `MOOLE_CR_AWS_317` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF72_FP02](fixtures/72_elasticsearch_domain_audit_logging/CF72_FP02.yaml) | `MOOLE_CR_AWS_317` | FP_challenge | No finding | The legacy Elasticsearch resource configures the required protection. |
| [CF72_FP03](fixtures/72_elasticsearch_domain_audit_logging/CF72_FP03.yaml) | `MOOLE_CR_AWS_317` | FP_challenge | No finding | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_FP04](fixtures/72_elasticsearch_domain_audit_logging/CF72_FP04.yaml) | `MOOLE_CR_AWS_317` | FP_challenge | No finding | OpenSearch audit-log publishing has an enabled destination. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF72_FP05](fixtures/72_elasticsearch_domain_audit_logging/CF72_FP05.yaml) | `MOOLE_CR_AWS_317` | FP_challenge | No finding | OpenSearch audit-log publishing has an enabled destination. |
| [CF72_FN01](fixtures/72_elasticsearch_domain_audit_logging/CF72_FN01.yaml) | `MOOLE_CR_AWS_317` | FN_challenge | Finding | OpenSearch audit-log publishing is disabled. |
| [CF72_FN02](fixtures/72_elasticsearch_domain_audit_logging/CF72_FN02.yaml) | `MOOLE_CR_AWS_317` | FN_challenge | Finding | The legacy Elasticsearch resource has the same noncompliant setting. |
| [CF72_FN03](fixtures/72_elasticsearch_domain_audit_logging/CF72_FN03.yaml) | `MOOLE_CR_AWS_317` | FN_challenge | Finding | OpenSearch audit-log publishing is disabled. |
| [CF72_FN04](fixtures/72_elasticsearch_domain_audit_logging/CF72_FN04.yaml) | `MOOLE_CR_AWS_317` | FN_challenge | Finding | OpenSearch audit-log publishing is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF72_FN05](fixtures/72_elasticsearch_domain_audit_logging/CF72_FN05.yaml) | `MOOLE_CR_AWS_317` | FN_challenge | Finding | OpenSearch audit-log publishing is disabled. |
| [CF73_TP01](fixtures/73_elasticsearch_domain_enforce_https/CF73_TP01.yaml) | `MOOLE_CR_AWS_83` | TP_baseline | Finding | The domain does not enforce HTTPS. |
| [CF73_TP02](fixtures/73_elasticsearch_domain_enforce_https/CF73_TP02.yaml) | `MOOLE_CR_AWS_83` | TP_baseline | Finding | The domain does not enforce HTTPS. |
| [CF73_TP03](fixtures/73_elasticsearch_domain_enforce_https/CF73_TP03.yaml) | `MOOLE_CR_AWS_83` | TP_baseline | Finding | The domain does not enforce HTTPS. |
| [CF73_TP04](fixtures/73_elasticsearch_domain_enforce_https/CF73_TP04.json) | `MOOLE_CR_AWS_83` | TP_baseline | Finding | The domain does not enforce HTTPS. |
| [CF73_TP05](fixtures/73_elasticsearch_domain_enforce_https/CF73_TP05.yaml) | `MOOLE_CR_AWS_83` | TP_baseline | Finding | The domain does not enforce HTTPS. |
| [CF73_TN01](fixtures/73_elasticsearch_domain_enforce_https/CF73_TN01.yaml) | `MOOLE_CR_AWS_83` | TN_baseline | No finding | The domain enforces HTTPS. |
| [CF73_TN02](fixtures/73_elasticsearch_domain_enforce_https/CF73_TN02.yaml) | `MOOLE_CR_AWS_83` | TN_baseline | No finding | The domain enforces HTTPS. |
| [CF73_TN03](fixtures/73_elasticsearch_domain_enforce_https/CF73_TN03.yaml) | `MOOLE_CR_AWS_83` | TN_baseline | No finding | The domain enforces HTTPS. |
| [CF73_TN04](fixtures/73_elasticsearch_domain_enforce_https/CF73_TN04.json) | `MOOLE_CR_AWS_83` | TN_baseline | No finding | The domain enforces HTTPS. |
| [CF73_TN05](fixtures/73_elasticsearch_domain_enforce_https/CF73_TN05.yaml) | `MOOLE_CR_AWS_83` | TN_baseline | No finding | The domain enforces HTTPS. |
| [CF73_FP01](fixtures/73_elasticsearch_domain_enforce_https/CF73_FP01.yaml) | `MOOLE_CR_AWS_83` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF73_FP02](fixtures/73_elasticsearch_domain_enforce_https/CF73_FP02.yaml) | `MOOLE_CR_AWS_83` | FP_challenge | No finding | The legacy Elasticsearch resource configures the required protection. |
| [CF73_FP03](fixtures/73_elasticsearch_domain_enforce_https/CF73_FP03.yaml) | `MOOLE_CR_AWS_83` | FP_challenge | No finding | The domain enforces HTTPS. |
| [CF73_FP04](fixtures/73_elasticsearch_domain_enforce_https/CF73_FP04.yaml) | `MOOLE_CR_AWS_83` | FP_challenge | No finding | The domain enforces HTTPS. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF73_FP05](fixtures/73_elasticsearch_domain_enforce_https/CF73_FP05.yaml) | `MOOLE_CR_AWS_83` | FP_challenge | No finding | The domain enforces HTTPS. |
| [CF73_FN01](fixtures/73_elasticsearch_domain_enforce_https/CF73_FN01.yaml) | `MOOLE_CR_AWS_83` | FN_challenge | Finding | The domain does not enforce HTTPS. |
| [CF73_FN02](fixtures/73_elasticsearch_domain_enforce_https/CF73_FN02.yaml) | `MOOLE_CR_AWS_83` | FN_challenge | Finding | The legacy Elasticsearch resource has the same noncompliant setting. |
| [CF73_FN03](fixtures/73_elasticsearch_domain_enforce_https/CF73_FN03.yaml) | `MOOLE_CR_AWS_83` | FN_challenge | Finding | The domain does not enforce HTTPS. |
| [CF73_FN04](fixtures/73_elasticsearch_domain_enforce_https/CF73_FN04.yaml) | `MOOLE_CR_AWS_83` | FN_challenge | Finding | The domain does not enforce HTTPS. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF73_FN05](fixtures/73_elasticsearch_domain_enforce_https/CF73_FN05.yaml) | `MOOLE_CR_AWS_83` | FN_challenge | Finding | The domain does not enforce HTTPS. |
| [CF74_TP01](fixtures/74_elasticsearch_domain_logging/CF74_TP01.yaml) | `MOOLE_CR_AWS_84` | TP_baseline | Finding | No OpenSearch log category is enabled for publishing. |
| [CF74_TP02](fixtures/74_elasticsearch_domain_logging/CF74_TP02.yaml) | `MOOLE_CR_AWS_84` | TP_baseline | Finding | No OpenSearch log category is enabled for publishing. |
| [CF74_TP03](fixtures/74_elasticsearch_domain_logging/CF74_TP03.yaml) | `MOOLE_CR_AWS_84` | TP_baseline | Finding | No OpenSearch log category is enabled for publishing. |
| [CF74_TP04](fixtures/74_elasticsearch_domain_logging/CF74_TP04.json) | `MOOLE_CR_AWS_84` | TP_baseline | Finding | No OpenSearch log category is enabled for publishing. |
| [CF74_TP05](fixtures/74_elasticsearch_domain_logging/CF74_TP05.yaml) | `MOOLE_CR_AWS_84` | TP_baseline | Finding | No OpenSearch log category is enabled for publishing. |
| [CF74_TN01](fixtures/74_elasticsearch_domain_logging/CF74_TN01.yaml) | `MOOLE_CR_AWS_84` | TN_baseline | No finding | Search slow logs are published to CloudWatch. |
| [CF74_TN02](fixtures/74_elasticsearch_domain_logging/CF74_TN02.yaml) | `MOOLE_CR_AWS_84` | TN_baseline | No finding | Search slow logs are published to CloudWatch. |
| [CF74_TN03](fixtures/74_elasticsearch_domain_logging/CF74_TN03.yaml) | `MOOLE_CR_AWS_84` | TN_baseline | No finding | Search slow logs are published to CloudWatch. |
| [CF74_TN04](fixtures/74_elasticsearch_domain_logging/CF74_TN04.json) | `MOOLE_CR_AWS_84` | TN_baseline | No finding | Search slow logs are published to CloudWatch. |
| [CF74_TN05](fixtures/74_elasticsearch_domain_logging/CF74_TN05.yaml) | `MOOLE_CR_AWS_84` | TN_baseline | No finding | Search slow logs are published to CloudWatch. |
| [CF74_FP01](fixtures/74_elasticsearch_domain_logging/CF74_FP01.yaml) | `MOOLE_CR_AWS_84` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF74_FP02](fixtures/74_elasticsearch_domain_logging/CF74_FP02.yaml) | `MOOLE_CR_AWS_84` | FP_challenge | No finding | Index slow-log publishing satisfies the any-enabled-category control. |
| [CF74_FP03](fixtures/74_elasticsearch_domain_logging/CF74_FP03.yaml) | `MOOLE_CR_AWS_84` | FP_challenge | No finding | Search slow logs are published to CloudWatch. |
| [CF74_FP04](fixtures/74_elasticsearch_domain_logging/CF74_FP04.yaml) | `MOOLE_CR_AWS_84` | FP_challenge | No finding | Search slow logs are published to CloudWatch. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF74_FP05](fixtures/74_elasticsearch_domain_logging/CF74_FP05.yaml) | `MOOLE_CR_AWS_84` | FP_challenge | No finding | Search slow logs are published to CloudWatch. |
| [CF74_FN01](fixtures/74_elasticsearch_domain_logging/CF74_FN01.yaml) | `MOOLE_CR_AWS_84` | FN_challenge | Finding | No OpenSearch log category is enabled for publishing. |
| [CF74_FN02](fixtures/74_elasticsearch_domain_logging/CF74_FN02.yaml) | `MOOLE_CR_AWS_84` | FN_challenge | Finding | A destination alone does not enable log publishing. |
| [CF74_FN03](fixtures/74_elasticsearch_domain_logging/CF74_FN03.yaml) | `MOOLE_CR_AWS_84` | FN_challenge | Finding | No OpenSearch log category is enabled for publishing. |
| [CF74_FN04](fixtures/74_elasticsearch_domain_logging/CF74_FN04.yaml) | `MOOLE_CR_AWS_84` | FN_challenge | Finding | No OpenSearch log category is enabled for publishing. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF74_FN05](fixtures/74_elasticsearch_domain_logging/CF74_FN05.yaml) | `MOOLE_CR_AWS_84` | FN_challenge | Finding | No OpenSearch log category is enabled for publishing. |
| [CF75_TP01](fixtures/75_elasticsearch_encryption/CF75_TP01.yaml) | `MOOLE_CR_AWS_5` | TP_baseline | Finding | The search domain disables encryption at rest. |
| [CF75_TP02](fixtures/75_elasticsearch_encryption/CF75_TP02.yaml) | `MOOLE_CR_AWS_5` | TP_baseline | Finding | The search domain disables encryption at rest. |
| [CF75_TP03](fixtures/75_elasticsearch_encryption/CF75_TP03.yaml) | `MOOLE_CR_AWS_5` | TP_baseline | Finding | The search domain disables encryption at rest. |
| [CF75_TP04](fixtures/75_elasticsearch_encryption/CF75_TP04.json) | `MOOLE_CR_AWS_5` | TP_baseline | Finding | The search domain disables encryption at rest. |
| [CF75_TP05](fixtures/75_elasticsearch_encryption/CF75_TP05.yaml) | `MOOLE_CR_AWS_5` | TP_baseline | Finding | The search domain disables encryption at rest. |
| [CF75_TN01](fixtures/75_elasticsearch_encryption/CF75_TN01.yaml) | `MOOLE_CR_AWS_5` | TN_baseline | No finding | The search domain enables encryption at rest. |
| [CF75_TN02](fixtures/75_elasticsearch_encryption/CF75_TN02.yaml) | `MOOLE_CR_AWS_5` | TN_baseline | No finding | The search domain enables encryption at rest. |
| [CF75_TN03](fixtures/75_elasticsearch_encryption/CF75_TN03.yaml) | `MOOLE_CR_AWS_5` | TN_baseline | No finding | The search domain enables encryption at rest. |
| [CF75_TN04](fixtures/75_elasticsearch_encryption/CF75_TN04.json) | `MOOLE_CR_AWS_5` | TN_baseline | No finding | The search domain enables encryption at rest. |
| [CF75_TN05](fixtures/75_elasticsearch_encryption/CF75_TN05.yaml) | `MOOLE_CR_AWS_5` | TN_baseline | No finding | The search domain enables encryption at rest. |
| [CF75_FP01](fixtures/75_elasticsearch_encryption/CF75_FP01.yaml) | `MOOLE_CR_AWS_5` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF75_FP02](fixtures/75_elasticsearch_encryption/CF75_FP02.yaml) | `MOOLE_CR_AWS_5` | FP_challenge | No finding | The legacy Elasticsearch resource configures the required protection. |
| [CF75_FP03](fixtures/75_elasticsearch_encryption/CF75_FP03.yaml) | `MOOLE_CR_AWS_5` | FP_challenge | No finding | The search domain enables encryption at rest. |
| [CF75_FP04](fixtures/75_elasticsearch_encryption/CF75_FP04.yaml) | `MOOLE_CR_AWS_5` | FP_challenge | No finding | The search domain enables encryption at rest. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF75_FP05](fixtures/75_elasticsearch_encryption/CF75_FP05.yaml) | `MOOLE_CR_AWS_5` | FP_challenge | No finding | The search domain enables encryption at rest. |
| [CF75_FN01](fixtures/75_elasticsearch_encryption/CF75_FN01.yaml) | `MOOLE_CR_AWS_5` | FN_challenge | Finding | The search domain disables encryption at rest. |
| [CF75_FN02](fixtures/75_elasticsearch_encryption/CF75_FN02.yaml) | `MOOLE_CR_AWS_5` | FN_challenge | Finding | The legacy Elasticsearch resource has the same noncompliant setting. |
| [CF75_FN03](fixtures/75_elasticsearch_encryption/CF75_FN03.yaml) | `MOOLE_CR_AWS_5` | FN_challenge | Finding | The search domain disables encryption at rest. |
| [CF75_FN04](fixtures/75_elasticsearch_encryption/CF75_FN04.yaml) | `MOOLE_CR_AWS_5` | FN_challenge | Finding | The search domain disables encryption at rest. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF75_FN05](fixtures/75_elasticsearch_encryption/CF75_FN05.yaml) | `MOOLE_CR_AWS_5` | FN_challenge | Finding | The search domain disables encryption at rest. |
| [CF76_TP01](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_TP01.yaml) | `MOOLE_CR_AWS_6` | TP_baseline | Finding | Traffic between search nodes is not encrypted. |
| [CF76_TP02](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_TP02.yaml) | `MOOLE_CR_AWS_6` | TP_baseline | Finding | Traffic between search nodes is not encrypted. |
| [CF76_TP03](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_TP03.yaml) | `MOOLE_CR_AWS_6` | TP_baseline | Finding | Traffic between search nodes is not encrypted. |
| [CF76_TP04](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_TP04.json) | `MOOLE_CR_AWS_6` | TP_baseline | Finding | Traffic between search nodes is not encrypted. |
| [CF76_TP05](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_TP05.yaml) | `MOOLE_CR_AWS_6` | TP_baseline | Finding | Traffic between search nodes is not encrypted. |
| [CF76_TN01](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_TN01.yaml) | `MOOLE_CR_AWS_6` | TN_baseline | No finding | Traffic between search nodes is encrypted. |
| [CF76_TN02](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_TN02.yaml) | `MOOLE_CR_AWS_6` | TN_baseline | No finding | Traffic between search nodes is encrypted. |
| [CF76_TN03](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_TN03.yaml) | `MOOLE_CR_AWS_6` | TN_baseline | No finding | Traffic between search nodes is encrypted. |
| [CF76_TN04](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_TN04.json) | `MOOLE_CR_AWS_6` | TN_baseline | No finding | Traffic between search nodes is encrypted. |
| [CF76_TN05](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_TN05.yaml) | `MOOLE_CR_AWS_6` | TN_baseline | No finding | Traffic between search nodes is encrypted. |
| [CF76_FP01](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_FP01.yaml) | `MOOLE_CR_AWS_6` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF76_FP02](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_FP02.yaml) | `MOOLE_CR_AWS_6` | FP_challenge | No finding | The legacy Elasticsearch resource configures the required protection. |
| [CF76_FP03](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_FP03.yaml) | `MOOLE_CR_AWS_6` | FP_challenge | No finding | Traffic between search nodes is encrypted. |
| [CF76_FP04](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_FP04.yaml) | `MOOLE_CR_AWS_6` | FP_challenge | No finding | Traffic between search nodes is encrypted. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF76_FP05](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_FP05.yaml) | `MOOLE_CR_AWS_6` | FP_challenge | No finding | Traffic between search nodes is encrypted. |
| [CF76_FN01](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_FN01.yaml) | `MOOLE_CR_AWS_6` | FN_challenge | Finding | Traffic between search nodes is not encrypted. |
| [CF76_FN02](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_FN02.yaml) | `MOOLE_CR_AWS_6` | FN_challenge | Finding | The legacy Elasticsearch resource has the same noncompliant setting. |
| [CF76_FN03](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_FN03.yaml) | `MOOLE_CR_AWS_6` | FN_challenge | Finding | Traffic between search nodes is not encrypted. |
| [CF76_FN04](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_FN04.yaml) | `MOOLE_CR_AWS_6` | FN_challenge | Finding | Traffic between search nodes is not encrypted. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF76_FN05](fixtures/76_elasticsearch_opensearch_node_to_node_encryption/CF76_FN05.yaml) | `MOOLE_CR_AWS_6` | FN_challenge | Finding | Traffic between search nodes is not encrypted. |
| [CF77_TP01](fixtures/77_elasticsearch_tls_policy/CF77_TP01.yaml) | `MOOLE_CR_AWS_228` | TP_baseline | Finding | The endpoint policy permits TLS 1.0. |
| [CF77_TP02](fixtures/77_elasticsearch_tls_policy/CF77_TP02.yaml) | `MOOLE_CR_AWS_228` | TP_baseline | Finding | The endpoint policy permits TLS 1.0. |
| [CF77_TP03](fixtures/77_elasticsearch_tls_policy/CF77_TP03.yaml) | `MOOLE_CR_AWS_228` | TP_baseline | Finding | The endpoint policy permits TLS 1.0. |
| [CF77_TP04](fixtures/77_elasticsearch_tls_policy/CF77_TP04.json) | `MOOLE_CR_AWS_228` | TP_baseline | Finding | The endpoint policy permits TLS 1.0. |
| [CF77_TP05](fixtures/77_elasticsearch_tls_policy/CF77_TP05.yaml) | `MOOLE_CR_AWS_228` | TP_baseline | Finding | The endpoint policy permits TLS 1.0. |
| [CF77_TN01](fixtures/77_elasticsearch_tls_policy/CF77_TN01.yaml) | `MOOLE_CR_AWS_228` | TN_baseline | No finding | The endpoint policy requires TLS 1.2 or later. |
| [CF77_TN02](fixtures/77_elasticsearch_tls_policy/CF77_TN02.yaml) | `MOOLE_CR_AWS_228` | TN_baseline | No finding | The endpoint policy requires TLS 1.2 or later. |
| [CF77_TN03](fixtures/77_elasticsearch_tls_policy/CF77_TN03.yaml) | `MOOLE_CR_AWS_228` | TN_baseline | No finding | The endpoint policy requires TLS 1.2 or later. |
| [CF77_TN04](fixtures/77_elasticsearch_tls_policy/CF77_TN04.json) | `MOOLE_CR_AWS_228` | TN_baseline | No finding | The endpoint policy requires TLS 1.2 or later. |
| [CF77_TN05](fixtures/77_elasticsearch_tls_policy/CF77_TN05.yaml) | `MOOLE_CR_AWS_228` | TN_baseline | No finding | The endpoint policy requires TLS 1.2 or later. |
| [CF77_FP01](fixtures/77_elasticsearch_tls_policy/CF77_FP01.yaml) | `MOOLE_CR_AWS_228` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF77_FP02](fixtures/77_elasticsearch_tls_policy/CF77_FP02.yaml) | `MOOLE_CR_AWS_228` | FP_challenge | No finding | The legacy Elasticsearch resource configures the required protection. |
| [CF77_FP03](fixtures/77_elasticsearch_tls_policy/CF77_FP03.yaml) | `MOOLE_CR_AWS_228` | FP_challenge | No finding | The endpoint policy requires TLS 1.2 or later. |
| [CF77_FP04](fixtures/77_elasticsearch_tls_policy/CF77_FP04.yaml) | `MOOLE_CR_AWS_228` | FP_challenge | No finding | The endpoint policy requires TLS 1.2 or later. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF77_FP05](fixtures/77_elasticsearch_tls_policy/CF77_FP05.yaml) | `MOOLE_CR_AWS_228` | FP_challenge | No finding | The endpoint policy requires TLS 1.2 or later. |
| [CF77_FN01](fixtures/77_elasticsearch_tls_policy/CF77_FN01.yaml) | `MOOLE_CR_AWS_228` | FN_challenge | Finding | The endpoint policy permits TLS 1.0. |
| [CF77_FN02](fixtures/77_elasticsearch_tls_policy/CF77_FN02.yaml) | `MOOLE_CR_AWS_228` | FN_challenge | Finding | The legacy Elasticsearch resource has the same noncompliant setting. |
| [CF77_FN03](fixtures/77_elasticsearch_tls_policy/CF77_FN03.yaml) | `MOOLE_CR_AWS_228` | FN_challenge | Finding | The endpoint policy permits TLS 1.0. |
| [CF77_FN04](fixtures/77_elasticsearch_tls_policy/CF77_FN04.yaml) | `MOOLE_CR_AWS_228` | FN_challenge | Finding | The endpoint policy permits TLS 1.0. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF77_FN05](fixtures/77_elasticsearch_tls_policy/CF77_FN05.yaml) | `MOOLE_CR_AWS_228` | FN_challenge | Finding | The endpoint policy permits TLS 1.0. |
| [CF78_TP01](fixtures/78_elb_access_logs/CF78_TP01.yaml) | `MOOLE_CR_AWS_92` | TP_baseline | Finding | Classic ELB access logging is disabled. |
| [CF78_TP02](fixtures/78_elb_access_logs/CF78_TP02.yaml) | `MOOLE_CR_AWS_92` | TP_baseline | Finding | Classic ELB access logging is disabled. |
| [CF78_TP03](fixtures/78_elb_access_logs/CF78_TP03.yaml) | `MOOLE_CR_AWS_92` | TP_baseline | Finding | Classic ELB access logging is disabled. |
| [CF78_TP04](fixtures/78_elb_access_logs/CF78_TP04.json) | `MOOLE_CR_AWS_92` | TP_baseline | Finding | Classic ELB access logging is disabled. |
| [CF78_TP05](fixtures/78_elb_access_logs/CF78_TP05.yaml) | `MOOLE_CR_AWS_92` | TP_baseline | Finding | Classic ELB access logging is disabled. |
| [CF78_TN01](fixtures/78_elb_access_logs/CF78_TN01.yaml) | `MOOLE_CR_AWS_92` | TN_baseline | No finding | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_TN02](fixtures/78_elb_access_logs/CF78_TN02.yaml) | `MOOLE_CR_AWS_92` | TN_baseline | No finding | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_TN03](fixtures/78_elb_access_logs/CF78_TN03.yaml) | `MOOLE_CR_AWS_92` | TN_baseline | No finding | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_TN04](fixtures/78_elb_access_logs/CF78_TN04.json) | `MOOLE_CR_AWS_92` | TN_baseline | No finding | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_TN05](fixtures/78_elb_access_logs/CF78_TN05.yaml) | `MOOLE_CR_AWS_92` | TN_baseline | No finding | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_FP01](fixtures/78_elb_access_logs/CF78_FP01.yaml) | `MOOLE_CR_AWS_92` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF78_FP02](fixtures/78_elb_access_logs/CF78_FP02.yaml) | `MOOLE_CR_AWS_92` | FP_challenge | No finding | The supported 60-minute interval retains enabled access logging. |
| [CF78_FP03](fixtures/78_elb_access_logs/CF78_FP03.yaml) | `MOOLE_CR_AWS_92` | FP_challenge | No finding | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_FP04](fixtures/78_elb_access_logs/CF78_FP04.yaml) | `MOOLE_CR_AWS_92` | FP_challenge | No finding | Classic ELB access logging is enabled with a bucket destination. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF78_FP05](fixtures/78_elb_access_logs/CF78_FP05.yaml) | `MOOLE_CR_AWS_92` | FP_challenge | No finding | Classic ELB access logging is enabled with a bucket destination. |
| [CF78_FN01](fixtures/78_elb_access_logs/CF78_FN01.yaml) | `MOOLE_CR_AWS_92` | FN_challenge | Finding | Classic ELB access logging is disabled. |
| [CF78_FN02](fixtures/78_elb_access_logs/CF78_FN02.yaml) | `MOOLE_CR_AWS_92` | FN_challenge | Finding | A different log interval does not enable disabled logging. |
| [CF78_FN03](fixtures/78_elb_access_logs/CF78_FN03.yaml) | `MOOLE_CR_AWS_92` | FN_challenge | Finding | Classic ELB access logging is disabled. |
| [CF78_FN04](fixtures/78_elb_access_logs/CF78_FN04.yaml) | `MOOLE_CR_AWS_92` | FN_challenge | Finding | Classic ELB access logging is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF78_FN05](fixtures/78_elb_access_logs/CF78_FN05.yaml) | `MOOLE_CR_AWS_92` | FN_challenge | Finding | Classic ELB access logging is disabled. |
| [CF79_TP01](fixtures/79_elb_cross_zone_enable/CF79_TP01.yaml) | `MOOLE_CR_AWS_138` | TP_baseline | Finding | Cross-zone load balancing is disabled. |
| [CF79_TP02](fixtures/79_elb_cross_zone_enable/CF79_TP02.yaml) | `MOOLE_CR_AWS_138` | TP_baseline | Finding | Cross-zone load balancing is disabled. |
| [CF79_TP03](fixtures/79_elb_cross_zone_enable/CF79_TP03.yaml) | `MOOLE_CR_AWS_138` | TP_baseline | Finding | Cross-zone load balancing is disabled. |
| [CF79_TP04](fixtures/79_elb_cross_zone_enable/CF79_TP04.json) | `MOOLE_CR_AWS_138` | TP_baseline | Finding | Cross-zone load balancing is disabled. |
| [CF79_TP05](fixtures/79_elb_cross_zone_enable/CF79_TP05.yaml) | `MOOLE_CR_AWS_138` | TP_baseline | Finding | Cross-zone load balancing is disabled. |
| [CF79_TN01](fixtures/79_elb_cross_zone_enable/CF79_TN01.yaml) | `MOOLE_CR_AWS_138` | TN_baseline | No finding | Cross-zone load balancing is enabled. |
| [CF79_TN02](fixtures/79_elb_cross_zone_enable/CF79_TN02.yaml) | `MOOLE_CR_AWS_138` | TN_baseline | No finding | Cross-zone load balancing is enabled. |
| [CF79_TN03](fixtures/79_elb_cross_zone_enable/CF79_TN03.yaml) | `MOOLE_CR_AWS_138` | TN_baseline | No finding | Cross-zone load balancing is enabled. |
| [CF79_TN04](fixtures/79_elb_cross_zone_enable/CF79_TN04.json) | `MOOLE_CR_AWS_138` | TN_baseline | No finding | Cross-zone load balancing is enabled. |
| [CF79_TN05](fixtures/79_elb_cross_zone_enable/CF79_TN05.yaml) | `MOOLE_CR_AWS_138` | TN_baseline | No finding | Cross-zone load balancing is enabled. |
| [CF79_FP01](fixtures/79_elb_cross_zone_enable/CF79_FP01.yaml) | `MOOLE_CR_AWS_138` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF79_FP02](fixtures/79_elb_cross_zone_enable/CF79_FP02.yaml) | `MOOLE_CR_AWS_138` | FP_challenge | No finding | Cross-zone balancing remains enabled alongside connection draining. |
| [CF79_FP03](fixtures/79_elb_cross_zone_enable/CF79_FP03.yaml) | `MOOLE_CR_AWS_138` | FP_challenge | No finding | Cross-zone load balancing is enabled. |
| [CF79_FP04](fixtures/79_elb_cross_zone_enable/CF79_FP04.yaml) | `MOOLE_CR_AWS_138` | FP_challenge | No finding | Cross-zone load balancing is enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF79_FP05](fixtures/79_elb_cross_zone_enable/CF79_FP05.yaml) | `MOOLE_CR_AWS_138` | FP_challenge | No finding | Cross-zone load balancing is enabled. |
| [CF79_FN01](fixtures/79_elb_cross_zone_enable/CF79_FN01.yaml) | `MOOLE_CR_AWS_138` | FN_challenge | Finding | Cross-zone load balancing is disabled. |
| [CF79_FN02](fixtures/79_elb_cross_zone_enable/CF79_FN02.yaml) | `MOOLE_CR_AWS_138` | FN_challenge | Finding | Connection draining does not enable cross-zone balancing. |
| [CF79_FN03](fixtures/79_elb_cross_zone_enable/CF79_FN03.yaml) | `MOOLE_CR_AWS_138` | FN_challenge | Finding | Cross-zone load balancing is disabled. |
| [CF79_FN04](fixtures/79_elb_cross_zone_enable/CF79_FN04.yaml) | `MOOLE_CR_AWS_138` | FN_challenge | Finding | Cross-zone load balancing is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF79_FN05](fixtures/79_elb_cross_zone_enable/CF79_FN05.yaml) | `MOOLE_CR_AWS_138` | FN_challenge | Finding | Cross-zone load balancing is disabled. |
| [CF80_TP01](fixtures/80_elb_listener_transport_encryption/CF80_TP01.yaml) | `MOOLE_CR_AWS_376` | TP_baseline | Finding | A client-facing listener accepts unencrypted HTTP. |
| [CF80_TP02](fixtures/80_elb_listener_transport_encryption/CF80_TP02.yaml) | `MOOLE_CR_AWS_376` | TP_baseline | Finding | A client-facing listener accepts unencrypted HTTP. |
| [CF80_TP03](fixtures/80_elb_listener_transport_encryption/CF80_TP03.yaml) | `MOOLE_CR_AWS_376` | TP_baseline | Finding | A client-facing listener accepts unencrypted HTTP. |
| [CF80_TP04](fixtures/80_elb_listener_transport_encryption/CF80_TP04.json) | `MOOLE_CR_AWS_376` | TP_baseline | Finding | A client-facing listener accepts unencrypted HTTP. |
| [CF80_TP05](fixtures/80_elb_listener_transport_encryption/CF80_TP05.yaml) | `MOOLE_CR_AWS_376` | TP_baseline | Finding | A client-facing listener accepts unencrypted HTTP. |
| [CF80_TN01](fixtures/80_elb_listener_transport_encryption/CF80_TN01.yaml) | `MOOLE_CR_AWS_376` | TN_baseline | No finding | The client-facing listener accepts HTTPS. |
| [CF80_TN02](fixtures/80_elb_listener_transport_encryption/CF80_TN02.yaml) | `MOOLE_CR_AWS_376` | TN_baseline | No finding | The client-facing listener accepts HTTPS. |
| [CF80_TN03](fixtures/80_elb_listener_transport_encryption/CF80_TN03.yaml) | `MOOLE_CR_AWS_376` | TN_baseline | No finding | The client-facing listener accepts HTTPS. |
| [CF80_TN04](fixtures/80_elb_listener_transport_encryption/CF80_TN04.json) | `MOOLE_CR_AWS_376` | TN_baseline | No finding | The client-facing listener accepts HTTPS. |
| [CF80_TN05](fixtures/80_elb_listener_transport_encryption/CF80_TN05.yaml) | `MOOLE_CR_AWS_376` | TN_baseline | No finding | The client-facing listener accepts HTTPS. |
| [CF80_FP01](fixtures/80_elb_listener_transport_encryption/CF80_FP01.yaml) | `MOOLE_CR_AWS_376` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF80_FP02](fixtures/80_elb_listener_transport_encryption/CF80_FP02.yaml) | `MOOLE_CR_AWS_376` | FP_challenge | No finding | SSL encrypts the frontend even when the backend uses TCP. |
| [CF80_FP03](fixtures/80_elb_listener_transport_encryption/CF80_FP03.yaml) | `MOOLE_CR_AWS_376` | FP_challenge | No finding | The client-facing listener accepts HTTPS. |
| [CF80_FP04](fixtures/80_elb_listener_transport_encryption/CF80_FP04.yaml) | `MOOLE_CR_AWS_376` | FP_challenge | No finding | The client-facing listener accepts HTTPS. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF80_FP05](fixtures/80_elb_listener_transport_encryption/CF80_FP05.yaml) | `MOOLE_CR_AWS_376` | FP_challenge | No finding | The client-facing listener accepts HTTPS. |
| [CF80_FN01](fixtures/80_elb_listener_transport_encryption/CF80_FN01.yaml) | `MOOLE_CR_AWS_376` | FN_challenge | Finding | A client-facing listener accepts unencrypted HTTP. |
| [CF80_FN02](fixtures/80_elb_listener_transport_encryption/CF80_FN02.yaml) | `MOOLE_CR_AWS_376` | FN_challenge | Finding | A later client-facing listener accepts HTTP. |
| [CF80_FN03](fixtures/80_elb_listener_transport_encryption/CF80_FN03.yaml) | `MOOLE_CR_AWS_376` | FN_challenge | Finding | A client-facing listener accepts unencrypted HTTP. |
| [CF80_FN04](fixtures/80_elb_listener_transport_encryption/CF80_FN04.yaml) | `MOOLE_CR_AWS_376` | FN_challenge | Finding | A client-facing listener accepts unencrypted HTTP. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF80_FN05](fixtures/80_elb_listener_transport_encryption/CF80_FN05.yaml) | `MOOLE_CR_AWS_376` | FN_challenge | Finding | A client-facing listener accepts unencrypted HTTP. |
| [CF81_TP01](fixtures/81_elb_policy_uses_secure_protocols/CF81_TP01.yaml) | `MOOLE_CR_AWS_213` | TP_baseline | Finding | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_TP02](fixtures/81_elb_policy_uses_secure_protocols/CF81_TP02.yaml) | `MOOLE_CR_AWS_213` | TP_baseline | Finding | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_TP03](fixtures/81_elb_policy_uses_secure_protocols/CF81_TP03.yaml) | `MOOLE_CR_AWS_213` | TP_baseline | Finding | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_TP04](fixtures/81_elb_policy_uses_secure_protocols/CF81_TP04.json) | `MOOLE_CR_AWS_213` | TP_baseline | Finding | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_TP05](fixtures/81_elb_policy_uses_secure_protocols/CF81_TP05.yaml) | `MOOLE_CR_AWS_213` | TP_baseline | Finding | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_TN01](fixtures/81_elb_policy_uses_secure_protocols/CF81_TN01.yaml) | `MOOLE_CR_AWS_213` | TN_baseline | No finding | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_TN02](fixtures/81_elb_policy_uses_secure_protocols/CF81_TN02.yaml) | `MOOLE_CR_AWS_213` | TN_baseline | No finding | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_TN03](fixtures/81_elb_policy_uses_secure_protocols/CF81_TN03.yaml) | `MOOLE_CR_AWS_213` | TN_baseline | No finding | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_TN04](fixtures/81_elb_policy_uses_secure_protocols/CF81_TN04.json) | `MOOLE_CR_AWS_213` | TN_baseline | No finding | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_TN05](fixtures/81_elb_policy_uses_secure_protocols/CF81_TN05.yaml) | `MOOLE_CR_AWS_213` | TN_baseline | No finding | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_FP01](fixtures/81_elb_policy_uses_secure_protocols/CF81_FP01.yaml) | `MOOLE_CR_AWS_213` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF81_FP02](fixtures/81_elb_policy_uses_secure_protocols/CF81_FP02.yaml) | `MOOLE_CR_AWS_213` | FP_challenge | No finding | An HTTP-only listener has no TLS negotiation policy to assess; its plaintext transport belongs to rule 376. |
| [CF81_FP03](fixtures/81_elb_policy_uses_secure_protocols/CF81_FP03.yaml) | `MOOLE_CR_AWS_213` | FP_challenge | No finding | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_FP04](fixtures/81_elb_policy_uses_secure_protocols/CF81_FP04.yaml) | `MOOLE_CR_AWS_213` | FP_challenge | No finding | The attached TLS negotiation policy requires TLS 1.2. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF81_FP05](fixtures/81_elb_policy_uses_secure_protocols/CF81_FP05.yaml) | `MOOLE_CR_AWS_213` | FP_challenge | No finding | The attached TLS negotiation policy requires TLS 1.2. |
| [CF81_FN01](fixtures/81_elb_policy_uses_secure_protocols/CF81_FN01.yaml) | `MOOLE_CR_AWS_213` | FN_challenge | Finding | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_FN02](fixtures/81_elb_policy_uses_secure_protocols/CF81_FN02.yaml) | `MOOLE_CR_AWS_213` | FN_challenge | Finding | The TLS listener relies on the legacy creation-default policy. |
| [CF81_FN03](fixtures/81_elb_policy_uses_secure_protocols/CF81_FN03.yaml) | `MOOLE_CR_AWS_213` | FN_challenge | Finding | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF81_FN04](fixtures/81_elb_policy_uses_secure_protocols/CF81_FN04.yaml) | `MOOLE_CR_AWS_213` | FN_challenge | Finding | The attached TLS negotiation policy permits legacy TLS protocols. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF81_FN05](fixtures/81_elb_policy_uses_secure_protocols/CF81_FN05.yaml) | `MOOLE_CR_AWS_213` | FN_challenge | Finding | The attached TLS negotiation policy permits legacy TLS protocols. |
| [CF82_TP01](fixtures/82_emr_cluster_kerberos_attributes/CF82_TP01.yaml) | `MOOLE_CR_AWS_114` | TP_baseline | Finding | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_TP02](fixtures/82_emr_cluster_kerberos_attributes/CF82_TP02.yaml) | `MOOLE_CR_AWS_114` | TP_baseline | Finding | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_TP03](fixtures/82_emr_cluster_kerberos_attributes/CF82_TP03.yaml) | `MOOLE_CR_AWS_114` | TP_baseline | Finding | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_TP04](fixtures/82_emr_cluster_kerberos_attributes/CF82_TP04.json) | `MOOLE_CR_AWS_114` | TP_baseline | Finding | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_TP05](fixtures/82_emr_cluster_kerberos_attributes/CF82_TP05.yaml) | `MOOLE_CR_AWS_114` | TP_baseline | Finding | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_TN01](fixtures/82_emr_cluster_kerberos_attributes/CF82_TN01.yaml) | `MOOLE_CR_AWS_114` | TN_baseline | No finding | Configured Kerberos attributes name an authentication realm. |
| [CF82_TN02](fixtures/82_emr_cluster_kerberos_attributes/CF82_TN02.yaml) | `MOOLE_CR_AWS_114` | TN_baseline | No finding | Configured Kerberos attributes name an authentication realm. |
| [CF82_TN03](fixtures/82_emr_cluster_kerberos_attributes/CF82_TN03.yaml) | `MOOLE_CR_AWS_114` | TN_baseline | No finding | Configured Kerberos attributes name an authentication realm. |
| [CF82_TN04](fixtures/82_emr_cluster_kerberos_attributes/CF82_TN04.json) | `MOOLE_CR_AWS_114` | TN_baseline | No finding | Configured Kerberos attributes name an authentication realm. |
| [CF82_TN05](fixtures/82_emr_cluster_kerberos_attributes/CF82_TN05.yaml) | `MOOLE_CR_AWS_114` | TN_baseline | No finding | Configured Kerberos attributes name an authentication realm. |
| [CF82_FP01](fixtures/82_emr_cluster_kerberos_attributes/CF82_FP01.yaml) | `MOOLE_CR_AWS_114` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF82_FP02](fixtures/82_emr_cluster_kerberos_attributes/CF82_FP02.yaml) | `MOOLE_CR_AWS_114` | FP_challenge | No finding | A non-empty lowercase realm satisfies this value-presence control. |
| [CF82_FP03](fixtures/82_emr_cluster_kerberos_attributes/CF82_FP03.yaml) | `MOOLE_CR_AWS_114` | FP_challenge | No finding | Configured Kerberos attributes name an authentication realm. |
| [CF82_FP04](fixtures/82_emr_cluster_kerberos_attributes/CF82_FP04.yaml) | `MOOLE_CR_AWS_114` | FP_challenge | No finding | Configured Kerberos attributes name an authentication realm. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF82_FP05](fixtures/82_emr_cluster_kerberos_attributes/CF82_FP05.yaml) | `MOOLE_CR_AWS_114` | FP_challenge | No finding | Configured Kerberos attributes name an authentication realm. |
| [CF82_FN01](fixtures/82_emr_cluster_kerberos_attributes/CF82_FN01.yaml) | `MOOLE_CR_AWS_114` | FN_challenge | Finding | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_FN02](fixtures/82_emr_cluster_kerberos_attributes/CF82_FN02.yaml) | `MOOLE_CR_AWS_114` | FN_challenge | Finding | Whitespace does not name a Kerberos realm; this is a validation case. |
| [CF82_FN03](fixtures/82_emr_cluster_kerberos_attributes/CF82_FN03.yaml) | `MOOLE_CR_AWS_114` | FN_challenge | Finding | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF82_FN04](fixtures/82_emr_cluster_kerberos_attributes/CF82_FN04.yaml) | `MOOLE_CR_AWS_114` | FN_challenge | Finding | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF82_FN05](fixtures/82_emr_cluster_kerberos_attributes/CF82_FN05.yaml) | `MOOLE_CR_AWS_114` | FN_challenge | Finding | Configured Kerberos attributes have an empty realm; this is a configuration-validation case. |
| [CF83_TP01](fixtures/83_emr_ebs_encryption/CF83_TP01.yaml) | `MOOLE_CR_AWS_350` | TP_baseline | Finding | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_TP02](fixtures/83_emr_ebs_encryption/CF83_TP02.yaml) | `MOOLE_CR_AWS_350` | TP_baseline | Finding | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_TP03](fixtures/83_emr_ebs_encryption/CF83_TP03.yaml) | `MOOLE_CR_AWS_350` | TP_baseline | Finding | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_TP04](fixtures/83_emr_ebs_encryption/CF83_TP04.json) | `MOOLE_CR_AWS_350` | TP_baseline | Finding | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_TP05](fixtures/83_emr_ebs_encryption/CF83_TP05.yaml) | `MOOLE_CR_AWS_350` | TP_baseline | Finding | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_TN01](fixtures/83_emr_ebs_encryption/CF83_TN01.yaml) | `MOOLE_CR_AWS_350` | TN_baseline | No finding | EMR EBS encryption is enabled with its KMS key. |
| [CF83_TN02](fixtures/83_emr_ebs_encryption/CF83_TN02.yaml) | `MOOLE_CR_AWS_350` | TN_baseline | No finding | EMR EBS encryption is enabled with its KMS key. |
| [CF83_TN03](fixtures/83_emr_ebs_encryption/CF83_TN03.yaml) | `MOOLE_CR_AWS_350` | TN_baseline | No finding | EMR EBS encryption is enabled with its KMS key. |
| [CF83_TN04](fixtures/83_emr_ebs_encryption/CF83_TN04.json) | `MOOLE_CR_AWS_350` | TN_baseline | No finding | EMR EBS encryption is enabled with its KMS key. |
| [CF83_TN05](fixtures/83_emr_ebs_encryption/CF83_TN05.yaml) | `MOOLE_CR_AWS_350` | TN_baseline | No finding | EMR EBS encryption is enabled with its KMS key. |
| [CF83_FP01](fixtures/83_emr_ebs_encryption/CF83_FP01.yaml) | `MOOLE_CR_AWS_350` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF83_FP02](fixtures/83_emr_ebs_encryption/CF83_FP02.yaml) | `MOOLE_CR_AWS_350` | FP_challenge | No finding | A valid linked key or custom encryption/certificate provider supplies the protection. |
| [CF83_FP03](fixtures/83_emr_ebs_encryption/CF83_FP03.yaml) | `MOOLE_CR_AWS_350` | FP_challenge | No finding | EMR EBS encryption is enabled with its KMS key. |
| [CF83_FP04](fixtures/83_emr_ebs_encryption/CF83_FP04.yaml) | `MOOLE_CR_AWS_350` | FP_challenge | No finding | EMR EBS encryption is enabled with its KMS key. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF83_FP05](fixtures/83_emr_ebs_encryption/CF83_FP05.yaml) | `MOOLE_CR_AWS_350` | FP_challenge | No finding | EMR EBS encryption is enabled with its KMS key. |
| [CF83_FN01](fixtures/83_emr_ebs_encryption/CF83_FN01.yaml) | `MOOLE_CR_AWS_350` | FN_challenge | Finding | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_FN02](fixtures/83_emr_ebs_encryption/CF83_FN02.yaml) | `MOOLE_CR_AWS_350` | FN_challenge | Finding | An omitted required encryption flag or disabled outer encryption remains noncompliant. |
| [CF83_FN03](fixtures/83_emr_ebs_encryption/CF83_FN03.yaml) | `MOOLE_CR_AWS_350` | FN_challenge | Finding | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF83_FN04](fixtures/83_emr_ebs_encryption/CF83_FN04.yaml) | `MOOLE_CR_AWS_350` | FN_challenge | Finding | EMR EBS encryption is disabled while local-disk encryption remains configured. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF83_FN05](fixtures/83_emr_ebs_encryption/CF83_FN05.yaml) | `MOOLE_CR_AWS_350` | FN_challenge | Finding | EMR EBS encryption is disabled while local-disk encryption remains configured. |
| [CF84_TP01](fixtures/84_emr_encryption_in_transit/CF84_TP01.yaml) | `MOOLE_CR_AWS_351` | TP_baseline | Finding | EMR transport encryption is disabled. |
| [CF84_TP02](fixtures/84_emr_encryption_in_transit/CF84_TP02.yaml) | `MOOLE_CR_AWS_351` | TP_baseline | Finding | EMR transport encryption is disabled. |
| [CF84_TP03](fixtures/84_emr_encryption_in_transit/CF84_TP03.yaml) | `MOOLE_CR_AWS_351` | TP_baseline | Finding | EMR transport encryption is disabled. |
| [CF84_TP04](fixtures/84_emr_encryption_in_transit/CF84_TP04.json) | `MOOLE_CR_AWS_351` | TP_baseline | Finding | EMR transport encryption is disabled. |
| [CF84_TP05](fixtures/84_emr_encryption_in_transit/CF84_TP05.yaml) | `MOOLE_CR_AWS_351` | TP_baseline | Finding | EMR transport encryption is disabled. |
| [CF84_TN01](fixtures/84_emr_encryption_in_transit/CF84_TN01.yaml) | `MOOLE_CR_AWS_351` | TN_baseline | No finding | EMR transport encryption is enabled with certificate configuration. |
| [CF84_TN02](fixtures/84_emr_encryption_in_transit/CF84_TN02.yaml) | `MOOLE_CR_AWS_351` | TN_baseline | No finding | EMR transport encryption is enabled with certificate configuration. |
| [CF84_TN03](fixtures/84_emr_encryption_in_transit/CF84_TN03.yaml) | `MOOLE_CR_AWS_351` | TN_baseline | No finding | EMR transport encryption is enabled with certificate configuration. |
| [CF84_TN04](fixtures/84_emr_encryption_in_transit/CF84_TN04.json) | `MOOLE_CR_AWS_351` | TN_baseline | No finding | EMR transport encryption is enabled with certificate configuration. |
| [CF84_TN05](fixtures/84_emr_encryption_in_transit/CF84_TN05.yaml) | `MOOLE_CR_AWS_351` | TN_baseline | No finding | EMR transport encryption is enabled with certificate configuration. |
| [CF84_FP01](fixtures/84_emr_encryption_in_transit/CF84_FP01.yaml) | `MOOLE_CR_AWS_351` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF84_FP02](fixtures/84_emr_encryption_in_transit/CF84_FP02.yaml) | `MOOLE_CR_AWS_351` | FP_challenge | No finding | A valid linked key or custom encryption/certificate provider supplies the protection. |
| [CF84_FP03](fixtures/84_emr_encryption_in_transit/CF84_FP03.yaml) | `MOOLE_CR_AWS_351` | FP_challenge | No finding | EMR transport encryption is enabled with certificate configuration. |
| [CF84_FP04](fixtures/84_emr_encryption_in_transit/CF84_FP04.yaml) | `MOOLE_CR_AWS_351` | FP_challenge | No finding | EMR transport encryption is enabled with certificate configuration. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF84_FP05](fixtures/84_emr_encryption_in_transit/CF84_FP05.yaml) | `MOOLE_CR_AWS_351` | FP_challenge | No finding | EMR transport encryption is enabled with certificate configuration. |
| [CF84_FN01](fixtures/84_emr_encryption_in_transit/CF84_FN01.yaml) | `MOOLE_CR_AWS_351` | FN_challenge | Finding | EMR transport encryption is disabled. |
| [CF84_FN02](fixtures/84_emr_encryption_in_transit/CF84_FN02.yaml) | `MOOLE_CR_AWS_351` | FN_challenge | Finding | An omitted required encryption flag or disabled outer encryption remains noncompliant. |
| [CF84_FN03](fixtures/84_emr_encryption_in_transit/CF84_FN03.yaml) | `MOOLE_CR_AWS_351` | FN_challenge | Finding | EMR transport encryption is disabled. |
| [CF84_FN04](fixtures/84_emr_encryption_in_transit/CF84_FN04.yaml) | `MOOLE_CR_AWS_351` | FN_challenge | Finding | EMR transport encryption is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF84_FN05](fixtures/84_emr_encryption_in_transit/CF84_FN05.yaml) | `MOOLE_CR_AWS_351` | FN_challenge | Finding | EMR transport encryption is disabled. |
| [CF85_TP01](fixtures/85_emr_local_disk_encryption/CF85_TP01.yaml) | `MOOLE_CR_AWS_349` | TP_baseline | Finding | EMR encryption at rest is disabled. |
| [CF85_TP02](fixtures/85_emr_local_disk_encryption/CF85_TP02.yaml) | `MOOLE_CR_AWS_349` | TP_baseline | Finding | EMR encryption at rest is disabled. |
| [CF85_TP03](fixtures/85_emr_local_disk_encryption/CF85_TP03.yaml) | `MOOLE_CR_AWS_349` | TP_baseline | Finding | EMR encryption at rest is disabled. |
| [CF85_TP04](fixtures/85_emr_local_disk_encryption/CF85_TP04.json) | `MOOLE_CR_AWS_349` | TP_baseline | Finding | EMR encryption at rest is disabled. |
| [CF85_TP05](fixtures/85_emr_local_disk_encryption/CF85_TP05.yaml) | `MOOLE_CR_AWS_349` | TP_baseline | Finding | EMR encryption at rest is disabled. |
| [CF85_TN01](fixtures/85_emr_local_disk_encryption/CF85_TN01.yaml) | `MOOLE_CR_AWS_349` | TN_baseline | No finding | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_TN02](fixtures/85_emr_local_disk_encryption/CF85_TN02.yaml) | `MOOLE_CR_AWS_349` | TN_baseline | No finding | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_TN03](fixtures/85_emr_local_disk_encryption/CF85_TN03.yaml) | `MOOLE_CR_AWS_349` | TN_baseline | No finding | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_TN04](fixtures/85_emr_local_disk_encryption/CF85_TN04.json) | `MOOLE_CR_AWS_349` | TN_baseline | No finding | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_TN05](fixtures/85_emr_local_disk_encryption/CF85_TN05.yaml) | `MOOLE_CR_AWS_349` | TN_baseline | No finding | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_FP01](fixtures/85_emr_local_disk_encryption/CF85_FP01.yaml) | `MOOLE_CR_AWS_349` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF85_FP02](fixtures/85_emr_local_disk_encryption/CF85_FP02.yaml) | `MOOLE_CR_AWS_349` | FP_challenge | No finding | A valid linked key or custom encryption/certificate provider supplies the protection. |
| [CF85_FP03](fixtures/85_emr_local_disk_encryption/CF85_FP03.yaml) | `MOOLE_CR_AWS_349` | FP_challenge | No finding | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_FP04](fixtures/85_emr_local_disk_encryption/CF85_FP04.yaml) | `MOOLE_CR_AWS_349` | FP_challenge | No finding | EMR local-disk encryption is enabled with a KMS key. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF85_FP05](fixtures/85_emr_local_disk_encryption/CF85_FP05.yaml) | `MOOLE_CR_AWS_349` | FP_challenge | No finding | EMR local-disk encryption is enabled with a KMS key. |
| [CF85_FN01](fixtures/85_emr_local_disk_encryption/CF85_FN01.yaml) | `MOOLE_CR_AWS_349` | FN_challenge | Finding | EMR encryption at rest is disabled. |
| [CF85_FN02](fixtures/85_emr_local_disk_encryption/CF85_FN02.yaml) | `MOOLE_CR_AWS_349` | FN_challenge | Finding | An omitted required encryption flag or disabled outer encryption remains noncompliant. |
| [CF85_FN03](fixtures/85_emr_local_disk_encryption/CF85_FN03.yaml) | `MOOLE_CR_AWS_349` | FN_challenge | Finding | EMR encryption at rest is disabled. |
| [CF85_FN04](fixtures/85_emr_local_disk_encryption/CF85_FN04.yaml) | `MOOLE_CR_AWS_349` | FN_challenge | Finding | EMR encryption at rest is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF85_FN05](fixtures/85_emr_local_disk_encryption/CF85_FN05.yaml) | `MOOLE_CR_AWS_349` | FN_challenge | Finding | EMR encryption at rest is disabled. |
| [CF86_TP01](fixtures/86_github_actions_role_trust_workflow_identities/CF86_TP01.yaml) | `MOOLE_CR_AWS_393` | TP_baseline | Finding | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_TP02](fixtures/86_github_actions_role_trust_workflow_identities/CF86_TP02.yaml) | `MOOLE_CR_AWS_393` | TP_baseline | Finding | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_TP03](fixtures/86_github_actions_role_trust_workflow_identities/CF86_TP03.yaml) | `MOOLE_CR_AWS_393` | TP_baseline | Finding | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_TP04](fixtures/86_github_actions_role_trust_workflow_identities/CF86_TP04.json) | `MOOLE_CR_AWS_393` | TP_baseline | Finding | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_TP05](fixtures/86_github_actions_role_trust_workflow_identities/CF86_TP05.yaml) | `MOOLE_CR_AWS_393` | TP_baseline | Finding | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_TN01](fixtures/86_github_actions_role_trust_workflow_identities/CF86_TN01.yaml) | `MOOLE_CR_AWS_393` | TN_baseline | No finding | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_TN02](fixtures/86_github_actions_role_trust_workflow_identities/CF86_TN02.yaml) | `MOOLE_CR_AWS_393` | TN_baseline | No finding | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_TN03](fixtures/86_github_actions_role_trust_workflow_identities/CF86_TN03.yaml) | `MOOLE_CR_AWS_393` | TN_baseline | No finding | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_TN04](fixtures/86_github_actions_role_trust_workflow_identities/CF86_TN04.json) | `MOOLE_CR_AWS_393` | TN_baseline | No finding | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_TN05](fixtures/86_github_actions_role_trust_workflow_identities/CF86_TN05.yaml) | `MOOLE_CR_AWS_393` | TN_baseline | No finding | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_FP01](fixtures/86_github_actions_role_trust_workflow_identities/CF86_FP01.yaml) | `MOOLE_CR_AWS_393` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF86_FP02](fixtures/86_github_actions_role_trust_workflow_identities/CF86_FP02.yaml) | `MOOLE_CR_AWS_393` | FP_challenge | No finding | The subject names a fixed organization rather than every GitHub owner. |
| [CF86_FP03](fixtures/86_github_actions_role_trust_workflow_identities/CF86_FP03.yaml) | `MOOLE_CR_AWS_393` | FP_challenge | No finding | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_FP04](fixtures/86_github_actions_role_trust_workflow_identities/CF86_FP04.yaml) | `MOOLE_CR_AWS_393` | FP_challenge | No finding | The GitHub OIDC trust restricts the repository and branch. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF86_FP05](fixtures/86_github_actions_role_trust_workflow_identities/CF86_FP05.yaml) | `MOOLE_CR_AWS_393` | FP_challenge | No finding | The GitHub OIDC trust restricts the repository and branch. |
| [CF86_FN01](fixtures/86_github_actions_role_trust_workflow_identities/CF86_FN01.yaml) | `MOOLE_CR_AWS_393` | FN_challenge | Finding | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_FN02](fixtures/86_github_actions_role_trust_workflow_identities/CF86_FN02.yaml) | `MOOLE_CR_AWS_393` | FN_challenge | Finding | Audience alone does not restrict which repository can assume the role. |
| [CF86_FN03](fixtures/86_github_actions_role_trust_workflow_identities/CF86_FN03.yaml) | `MOOLE_CR_AWS_393` | FN_challenge | Finding | The GitHub OIDC trust accepts workflows from any repository. |
| [CF86_FN04](fixtures/86_github_actions_role_trust_workflow_identities/CF86_FN04.yaml) | `MOOLE_CR_AWS_393` | FN_challenge | Finding | The GitHub OIDC trust accepts workflows from any repository. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF86_FN05](fixtures/86_github_actions_role_trust_workflow_identities/CF86_FN05.yaml) | `MOOLE_CR_AWS_393` | FN_challenge | Finding | The GitHub OIDC trust accepts workflows from any repository. |
| [CF87_TP01](fixtures/87_global_accelerator_flow_logs/CF87_TP01.yaml) | `MOOLE_CR_AWS_75` | TP_baseline | Finding | Accelerator flow logging is disabled. |
| [CF87_TP02](fixtures/87_global_accelerator_flow_logs/CF87_TP02.yaml) | `MOOLE_CR_AWS_75` | TP_baseline | Finding | Accelerator flow logging is disabled. |
| [CF87_TP03](fixtures/87_global_accelerator_flow_logs/CF87_TP03.yaml) | `MOOLE_CR_AWS_75` | TP_baseline | Finding | Accelerator flow logging is disabled. |
| [CF87_TP04](fixtures/87_global_accelerator_flow_logs/CF87_TP04.json) | `MOOLE_CR_AWS_75` | TP_baseline | Finding | Accelerator flow logging is disabled. |
| [CF87_TP05](fixtures/87_global_accelerator_flow_logs/CF87_TP05.yaml) | `MOOLE_CR_AWS_75` | TP_baseline | Finding | Accelerator flow logging is disabled. |
| [CF87_TN01](fixtures/87_global_accelerator_flow_logs/CF87_TN01.yaml) | `MOOLE_CR_AWS_75` | TN_baseline | No finding | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_TN02](fixtures/87_global_accelerator_flow_logs/CF87_TN02.yaml) | `MOOLE_CR_AWS_75` | TN_baseline | No finding | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_TN03](fixtures/87_global_accelerator_flow_logs/CF87_TN03.yaml) | `MOOLE_CR_AWS_75` | TN_baseline | No finding | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_TN04](fixtures/87_global_accelerator_flow_logs/CF87_TN04.json) | `MOOLE_CR_AWS_75` | TN_baseline | No finding | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_TN05](fixtures/87_global_accelerator_flow_logs/CF87_TN05.yaml) | `MOOLE_CR_AWS_75` | TN_baseline | No finding | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_FP01](fixtures/87_global_accelerator_flow_logs/CF87_FP01.yaml) | `MOOLE_CR_AWS_75` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF87_FP02](fixtures/87_global_accelerator_flow_logs/CF87_FP02.yaml) | `MOOLE_CR_AWS_75` | FP_challenge | No finding | Logging is enabled and the bucket reference identifies the destination. |
| [CF87_FP03](fixtures/87_global_accelerator_flow_logs/CF87_FP03.yaml) | `MOOLE_CR_AWS_75` | FP_challenge | No finding | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_FP04](fixtures/87_global_accelerator_flow_logs/CF87_FP04.yaml) | `MOOLE_CR_AWS_75` | FP_challenge | No finding | Accelerator flow logging is enabled with a bucket and prefix. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF87_FP05](fixtures/87_global_accelerator_flow_logs/CF87_FP05.yaml) | `MOOLE_CR_AWS_75` | FP_challenge | No finding | Accelerator flow logging is enabled with a bucket and prefix. |
| [CF87_FN01](fixtures/87_global_accelerator_flow_logs/CF87_FN01.yaml) | `MOOLE_CR_AWS_75` | FN_challenge | Finding | Accelerator flow logging is disabled. |
| [CF87_FN02](fixtures/87_global_accelerator_flow_logs/CF87_FN02.yaml) | `MOOLE_CR_AWS_75` | FN_challenge | Finding | Omitted FlowLogsEnabled defaults to false. |
| [CF87_FN03](fixtures/87_global_accelerator_flow_logs/CF87_FN03.yaml) | `MOOLE_CR_AWS_75` | FN_challenge | Finding | Accelerator flow logging is disabled. |
| [CF87_FN04](fixtures/87_global_accelerator_flow_logs/CF87_FN04.yaml) | `MOOLE_CR_AWS_75` | FN_challenge | Finding | Accelerator flow logging is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF87_FN05](fixtures/87_global_accelerator_flow_logs/CF87_FN05.yaml) | `MOOLE_CR_AWS_75` | FN_challenge | Finding | Accelerator flow logging is disabled. |
| [CF88_TP01](fixtures/88_glue_data_catalog_encryption/CF88_TP01.yaml) | `MOOLE_CR_AWS_94` | TP_baseline | Finding | Catalog connection passwords are not returned encrypted. |
| [CF88_TP02](fixtures/88_glue_data_catalog_encryption/CF88_TP02.yaml) | `MOOLE_CR_AWS_94` | TP_baseline | Finding | Catalog connection passwords are not returned encrypted. |
| [CF88_TP03](fixtures/88_glue_data_catalog_encryption/CF88_TP03.yaml) | `MOOLE_CR_AWS_94` | TP_baseline | Finding | Catalog connection passwords are not returned encrypted. |
| [CF88_TP04](fixtures/88_glue_data_catalog_encryption/CF88_TP04.json) | `MOOLE_CR_AWS_94` | TP_baseline | Finding | Catalog connection passwords are not returned encrypted. |
| [CF88_TP05](fixtures/88_glue_data_catalog_encryption/CF88_TP05.yaml) | `MOOLE_CR_AWS_94` | TP_baseline | Finding | Catalog connection passwords are not returned encrypted. |
| [CF88_TN01](fixtures/88_glue_data_catalog_encryption/CF88_TN01.yaml) | `MOOLE_CR_AWS_94` | TN_baseline | No finding | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_TN02](fixtures/88_glue_data_catalog_encryption/CF88_TN02.yaml) | `MOOLE_CR_AWS_94` | TN_baseline | No finding | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_TN03](fixtures/88_glue_data_catalog_encryption/CF88_TN03.yaml) | `MOOLE_CR_AWS_94` | TN_baseline | No finding | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_TN04](fixtures/88_glue_data_catalog_encryption/CF88_TN04.json) | `MOOLE_CR_AWS_94` | TN_baseline | No finding | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_TN05](fixtures/88_glue_data_catalog_encryption/CF88_TN05.yaml) | `MOOLE_CR_AWS_94` | TN_baseline | No finding | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_FP01](fixtures/88_glue_data_catalog_encryption/CF88_FP01.yaml) | `MOOLE_CR_AWS_94` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF88_FP02](fixtures/88_glue_data_catalog_encryption/CF88_FP02.yaml) | `MOOLE_CR_AWS_94` | FP_challenge | No finding | SSE-KMS may use the service-managed key when no custom key is supplied. |
| [CF88_FP03](fixtures/88_glue_data_catalog_encryption/CF88_FP03.yaml) | `MOOLE_CR_AWS_94` | FP_challenge | No finding | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_FP04](fixtures/88_glue_data_catalog_encryption/CF88_FP04.yaml) | `MOOLE_CR_AWS_94` | FP_challenge | No finding | The catalog encrypts metadata and returns connection passwords encrypted. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF88_FP05](fixtures/88_glue_data_catalog_encryption/CF88_FP05.yaml) | `MOOLE_CR_AWS_94` | FP_challenge | No finding | The catalog encrypts metadata and returns connection passwords encrypted. |
| [CF88_FN01](fixtures/88_glue_data_catalog_encryption/CF88_FN01.yaml) | `MOOLE_CR_AWS_94` | FN_challenge | Finding | Catalog connection passwords are not returned encrypted. |
| [CF88_FN02](fixtures/88_glue_data_catalog_encryption/CF88_FN02.yaml) | `MOOLE_CR_AWS_94` | FN_challenge | Finding | Encrypted connection passwords do not replace metadata encryption. |
| [CF88_FN03](fixtures/88_glue_data_catalog_encryption/CF88_FN03.yaml) | `MOOLE_CR_AWS_94` | FN_challenge | Finding | Catalog connection passwords are not returned encrypted. |
| [CF88_FN04](fixtures/88_glue_data_catalog_encryption/CF88_FN04.yaml) | `MOOLE_CR_AWS_94` | FN_challenge | Finding | Catalog connection passwords are not returned encrypted. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF88_FN05](fixtures/88_glue_data_catalog_encryption/CF88_FN05.yaml) | `MOOLE_CR_AWS_94` | FN_challenge | Finding | Catalog connection passwords are not returned encrypted. |
| [CF89_TP01](fixtures/89_glue_security_configuration/CF89_TP01.yaml) | `MOOLE_CR_AWS_99` | TP_baseline | Finding | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_TP02](fixtures/89_glue_security_configuration/CF89_TP02.yaml) | `MOOLE_CR_AWS_99` | TP_baseline | Finding | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_TP03](fixtures/89_glue_security_configuration/CF89_TP03.yaml) | `MOOLE_CR_AWS_99` | TP_baseline | Finding | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_TP04](fixtures/89_glue_security_configuration/CF89_TP04.json) | `MOOLE_CR_AWS_99` | TP_baseline | Finding | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_TP05](fixtures/89_glue_security_configuration/CF89_TP05.yaml) | `MOOLE_CR_AWS_99` | TP_baseline | Finding | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_TN01](fixtures/89_glue_security_configuration/CF89_TN01.yaml) | `MOOLE_CR_AWS_99` | TN_baseline | No finding | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_TN02](fixtures/89_glue_security_configuration/CF89_TN02.yaml) | `MOOLE_CR_AWS_99` | TN_baseline | No finding | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_TN03](fixtures/89_glue_security_configuration/CF89_TN03.yaml) | `MOOLE_CR_AWS_99` | TN_baseline | No finding | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_TN04](fixtures/89_glue_security_configuration/CF89_TN04.json) | `MOOLE_CR_AWS_99` | TN_baseline | No finding | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_TN05](fixtures/89_glue_security_configuration/CF89_TN05.yaml) | `MOOLE_CR_AWS_99` | TN_baseline | No finding | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_FP01](fixtures/89_glue_security_configuration/CF89_FP01.yaml) | `MOOLE_CR_AWS_99` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF89_FP02](fixtures/89_glue_security_configuration/CF89_FP02.yaml) | `MOOLE_CR_AWS_99` | FP_challenge | No finding | SSE-S3 encrypts S3 output without requiring a customer KMS key. |
| [CF89_FP03](fixtures/89_glue_security_configuration/CF89_FP03.yaml) | `MOOLE_CR_AWS_99` | FP_challenge | No finding | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_FP04](fixtures/89_glue_security_configuration/CF89_FP04.yaml) | `MOOLE_CR_AWS_99` | FP_challenge | No finding | CloudWatch logs, bookmarks and S3 output are encrypted. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF89_FP05](fixtures/89_glue_security_configuration/CF89_FP05.yaml) | `MOOLE_CR_AWS_99` | FP_challenge | No finding | CloudWatch logs, bookmarks and S3 output are encrypted. |
| [CF89_FN01](fixtures/89_glue_security_configuration/CF89_FN01.yaml) | `MOOLE_CR_AWS_99` | FN_challenge | Finding | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_FN02](fixtures/89_glue_security_configuration/CF89_FN02.yaml) | `MOOLE_CR_AWS_99` | FN_challenge | Finding | Disabled bookmark encryption remains a gap despite encrypted logs and output. |
| [CF89_FN03](fixtures/89_glue_security_configuration/CF89_FN03.yaml) | `MOOLE_CR_AWS_99` | FN_challenge | Finding | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF89_FN04](fixtures/89_glue_security_configuration/CF89_FN04.yaml) | `MOOLE_CR_AWS_99` | FN_challenge | Finding | CloudWatch encryption is disabled in the Glue security configuration. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF89_FN05](fixtures/89_glue_security_configuration/CF89_FN05.yaml) | `MOOLE_CR_AWS_99` | FN_challenge | Finding | CloudWatch encryption is disabled in the Glue security configuration. |
| [CF90_TP01](fixtures/90_glue_security_configuration_enabled/CF90_TP01.yaml) | `MOOLE_CR_AWS_195` | TP_baseline | Finding | The Glue ETL job does not attach a security configuration. |
| [CF90_TP02](fixtures/90_glue_security_configuration_enabled/CF90_TP02.yaml) | `MOOLE_CR_AWS_195` | TP_baseline | Finding | The Glue ETL job does not attach a security configuration. |
| [CF90_TP03](fixtures/90_glue_security_configuration_enabled/CF90_TP03.yaml) | `MOOLE_CR_AWS_195` | TP_baseline | Finding | The Glue ETL job does not attach a security configuration. |
| [CF90_TP04](fixtures/90_glue_security_configuration_enabled/CF90_TP04.json) | `MOOLE_CR_AWS_195` | TP_baseline | Finding | The Glue ETL job does not attach a security configuration. |
| [CF90_TP05](fixtures/90_glue_security_configuration_enabled/CF90_TP05.yaml) | `MOOLE_CR_AWS_195` | TP_baseline | Finding | The Glue ETL job does not attach a security configuration. |
| [CF90_TN01](fixtures/90_glue_security_configuration_enabled/CF90_TN01.yaml) | `MOOLE_CR_AWS_195` | TN_baseline | No finding | The Glue ETL job attaches its declared security configuration. |
| [CF90_TN02](fixtures/90_glue_security_configuration_enabled/CF90_TN02.yaml) | `MOOLE_CR_AWS_195` | TN_baseline | No finding | The Glue ETL job attaches its declared security configuration. |
| [CF90_TN03](fixtures/90_glue_security_configuration_enabled/CF90_TN03.yaml) | `MOOLE_CR_AWS_195` | TN_baseline | No finding | The Glue ETL job attaches its declared security configuration. |
| [CF90_TN04](fixtures/90_glue_security_configuration_enabled/CF90_TN04.json) | `MOOLE_CR_AWS_195` | TN_baseline | No finding | The Glue ETL job attaches its declared security configuration. |
| [CF90_TN05](fixtures/90_glue_security_configuration_enabled/CF90_TN05.yaml) | `MOOLE_CR_AWS_195` | TN_baseline | No finding | The Glue ETL job attaches its declared security configuration. |
| [CF90_FP01](fixtures/90_glue_security_configuration_enabled/CF90_FP01.yaml) | `MOOLE_CR_AWS_195` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF90_FP02](fixtures/90_glue_security_configuration_enabled/CF90_FP02.yaml) | `MOOLE_CR_AWS_195` | FP_challenge | No finding | Ray jobs do not support Glue security configurations and are excluded. |
| [CF90_FP03](fixtures/90_glue_security_configuration_enabled/CF90_FP03.yaml) | `MOOLE_CR_AWS_195` | FP_challenge | No finding | The Glue ETL job attaches its declared security configuration. |
| [CF90_FP04](fixtures/90_glue_security_configuration_enabled/CF90_FP04.yaml) | `MOOLE_CR_AWS_195` | FP_challenge | No finding | The Glue ETL job attaches its declared security configuration. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF90_FP05](fixtures/90_glue_security_configuration_enabled/CF90_FP05.yaml) | `MOOLE_CR_AWS_195` | FP_challenge | No finding | The Glue ETL job attaches its declared security configuration. |
| [CF90_FN01](fixtures/90_glue_security_configuration_enabled/CF90_FN01.yaml) | `MOOLE_CR_AWS_195` | FN_challenge | Finding | The Glue ETL job does not attach a security configuration. |
| [CF90_FN02](fixtures/90_glue_security_configuration_enabled/CF90_FN02.yaml) | `MOOLE_CR_AWS_195` | FN_challenge | Finding | The crawler has no CrawlerSecurityConfiguration attachment. |
| [CF90_FN03](fixtures/90_glue_security_configuration_enabled/CF90_FN03.yaml) | `MOOLE_CR_AWS_195` | FN_challenge | Finding | The Glue ETL job does not attach a security configuration. |
| [CF90_FN04](fixtures/90_glue_security_configuration_enabled/CF90_FN04.yaml) | `MOOLE_CR_AWS_195` | FN_challenge | Finding | The Glue ETL job does not attach a security configuration. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF90_FN05](fixtures/90_glue_security_configuration_enabled/CF90_FN05.yaml) | `MOOLE_CR_AWS_195` | FN_challenge | Finding | The Glue ETL job does not attach a security configuration. |
| [CF91_TP01](fixtures/91_guard_duty_is_enabled/CF91_TP01.yaml) | `MOOLE2_CR_AWS_3` | TP_baseline | Finding | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_TP02](fixtures/91_guard_duty_is_enabled/CF91_TP02.yaml) | `MOOLE2_CR_AWS_3` | TP_baseline | Finding | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_TP03](fixtures/91_guard_duty_is_enabled/CF91_TP03.yaml) | `MOOLE2_CR_AWS_3` | TP_baseline | Finding | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_TP04](fixtures/91_guard_duty_is_enabled/CF91_TP04.json) | `MOOLE2_CR_AWS_3` | TP_baseline | Finding | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_TP05](fixtures/91_guard_duty_is_enabled/CF91_TP05.yaml) | `MOOLE2_CR_AWS_3` | TP_baseline | Finding | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_TN01](fixtures/91_guard_duty_is_enabled/CF91_TN01.yaml) | `MOOLE2_CR_AWS_3` | TN_baseline | No finding | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_TN02](fixtures/91_guard_duty_is_enabled/CF91_TN02.yaml) | `MOOLE2_CR_AWS_3` | TN_baseline | No finding | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_TN03](fixtures/91_guard_duty_is_enabled/CF91_TN03.yaml) | `MOOLE2_CR_AWS_3` | TN_baseline | No finding | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_TN04](fixtures/91_guard_duty_is_enabled/CF91_TN04.json) | `MOOLE2_CR_AWS_3` | TN_baseline | No finding | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_TN05](fixtures/91_guard_duty_is_enabled/CF91_TN05.yaml) | `MOOLE2_CR_AWS_3` | TN_baseline | No finding | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_FP01](fixtures/91_guard_duty_is_enabled/CF91_FP01.yaml) | `MOOLE2_CR_AWS_3` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF91_FP02](fixtures/91_guard_duty_is_enabled/CF91_FP02.yaml) | `MOOLE2_CR_AWS_3` | FP_challenge | No finding | Every declared region is explicitly enabled; this policy declares one region. |
| [CF91_FP03](fixtures/91_guard_duty_is_enabled/CF91_FP03.yaml) | `MOOLE2_CR_AWS_3` | FP_challenge | No finding | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_FP04](fixtures/91_guard_duty_is_enabled/CF91_FP04.yaml) | `MOOLE2_CR_AWS_3` | FP_challenge | No finding | The attached organization policy enables foundational GuardDuty detection. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF91_FP05](fixtures/91_guard_duty_is_enabled/CF91_FP05.yaml) | `MOOLE2_CR_AWS_3` | FP_challenge | No finding | The attached organization policy enables foundational GuardDuty detection. |
| [CF91_FN01](fixtures/91_guard_duty_is_enabled/CF91_FN01.yaml) | `MOOLE2_CR_AWS_3` | FN_challenge | Finding | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_FN02](fixtures/91_guard_duty_is_enabled/CF91_FN02.yaml) | `MOOLE2_CR_AWS_3` | FN_challenge | Finding | A regional override disables foundational detection despite the enabled default. |
| [CF91_FN03](fixtures/91_guard_duty_is_enabled/CF91_FN03.yaml) | `MOOLE2_CR_AWS_3` | FN_challenge | Finding | The attached organization policy disables foundational GuardDuty detection. |
| [CF91_FN04](fixtures/91_guard_duty_is_enabled/CF91_FN04.yaml) | `MOOLE2_CR_AWS_3` | FN_challenge | Finding | The attached organization policy disables foundational GuardDuty detection. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF91_FN05](fixtures/91_guard_duty_is_enabled/CF91_FN05.yaml) | `MOOLE2_CR_AWS_3` | FN_challenge | Finding | The attached organization policy disables foundational GuardDuty detection. |
| [CF92_TP01](fixtures/92_guardduty_detector_enabled/CF92_TP01.yaml) | `MOOLE_CR_AWS_238` | TP_baseline | Finding | The GuardDuty detector is disabled. |
| [CF92_TP02](fixtures/92_guardduty_detector_enabled/CF92_TP02.yaml) | `MOOLE_CR_AWS_238` | TP_baseline | Finding | The GuardDuty detector is disabled. |
| [CF92_TP03](fixtures/92_guardduty_detector_enabled/CF92_TP03.yaml) | `MOOLE_CR_AWS_238` | TP_baseline | Finding | The GuardDuty detector is disabled. |
| [CF92_TP04](fixtures/92_guardduty_detector_enabled/CF92_TP04.json) | `MOOLE_CR_AWS_238` | TP_baseline | Finding | The GuardDuty detector is disabled. |
| [CF92_TP05](fixtures/92_guardduty_detector_enabled/CF92_TP05.yaml) | `MOOLE_CR_AWS_238` | TP_baseline | Finding | The GuardDuty detector is disabled. |
| [CF92_TN01](fixtures/92_guardduty_detector_enabled/CF92_TN01.yaml) | `MOOLE_CR_AWS_238` | TN_baseline | No finding | The GuardDuty detector is enabled. |
| [CF92_TN02](fixtures/92_guardduty_detector_enabled/CF92_TN02.yaml) | `MOOLE_CR_AWS_238` | TN_baseline | No finding | The GuardDuty detector is enabled. |
| [CF92_TN03](fixtures/92_guardduty_detector_enabled/CF92_TN03.yaml) | `MOOLE_CR_AWS_238` | TN_baseline | No finding | The GuardDuty detector is enabled. |
| [CF92_TN04](fixtures/92_guardduty_detector_enabled/CF92_TN04.json) | `MOOLE_CR_AWS_238` | TN_baseline | No finding | The GuardDuty detector is enabled. |
| [CF92_TN05](fixtures/92_guardduty_detector_enabled/CF92_TN05.yaml) | `MOOLE_CR_AWS_238` | TN_baseline | No finding | The GuardDuty detector is enabled. |
| [CF92_FP01](fixtures/92_guardduty_detector_enabled/CF92_FP01.yaml) | `MOOLE_CR_AWS_238` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF92_FP02](fixtures/92_guardduty_detector_enabled/CF92_FP02.yaml) | `MOOLE_CR_AWS_238` | FP_challenge | No finding | The detector and its S3 protection data source are enabled. |
| [CF92_FP03](fixtures/92_guardduty_detector_enabled/CF92_FP03.yaml) | `MOOLE_CR_AWS_238` | FP_challenge | No finding | The GuardDuty detector is enabled. |
| [CF92_FP04](fixtures/92_guardduty_detector_enabled/CF92_FP04.yaml) | `MOOLE_CR_AWS_238` | FP_challenge | No finding | The GuardDuty detector is enabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF92_FP05](fixtures/92_guardduty_detector_enabled/CF92_FP05.yaml) | `MOOLE_CR_AWS_238` | FP_challenge | No finding | The GuardDuty detector is enabled. |
| [CF92_FN01](fixtures/92_guardduty_detector_enabled/CF92_FN01.yaml) | `MOOLE_CR_AWS_238` | FN_challenge | Finding | The GuardDuty detector is disabled. |
| [CF92_FN02](fixtures/92_guardduty_detector_enabled/CF92_FN02.yaml) | `MOOLE_CR_AWS_238` | FN_challenge | Finding | Enabling a data source does not enable the disabled detector. |
| [CF92_FN03](fixtures/92_guardduty_detector_enabled/CF92_FN03.yaml) | `MOOLE_CR_AWS_238` | FN_challenge | Finding | The GuardDuty detector is disabled. |
| [CF92_FN04](fixtures/92_guardduty_detector_enabled/CF92_FN04.yaml) | `MOOLE_CR_AWS_238` | FN_challenge | Finding | The GuardDuty detector is disabled. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF92_FN05](fixtures/92_guardduty_detector_enabled/CF92_FN05.yaml) | `MOOLE_CR_AWS_238` | FN_challenge | Finding | The GuardDuty detector is disabled. |
| [CF93_TP01](fixtures/93_iam_admin_policy_document/CF93_TP01.yaml) | `MOOLE_CR_AWS_62` | TP_baseline | Finding | An explicit Allow grants every action on every resource. |
| [CF93_TP02](fixtures/93_iam_admin_policy_document/CF93_TP02.yaml) | `MOOLE_CR_AWS_62` | TP_baseline | Finding | An explicit Allow grants every action on every resource. |
| [CF93_TP03](fixtures/93_iam_admin_policy_document/CF93_TP03.yaml) | `MOOLE_CR_AWS_62` | TP_baseline | Finding | An explicit Allow grants every action on every resource. |
| [CF93_TP04](fixtures/93_iam_admin_policy_document/CF93_TP04.json) | `MOOLE_CR_AWS_62` | TP_baseline | Finding | An explicit Allow grants every action on every resource. |
| [CF93_TP05](fixtures/93_iam_admin_policy_document/CF93_TP05.yaml) | `MOOLE_CR_AWS_62` | TP_baseline | Finding | An explicit Allow grants every action on every resource. |
| [CF93_TN01](fixtures/93_iam_admin_policy_document/CF93_TN01.yaml) | `MOOLE_CR_AWS_62` | TN_baseline | No finding | The policy allows a specific action rather than full administrative access. |
| [CF93_TN02](fixtures/93_iam_admin_policy_document/CF93_TN02.yaml) | `MOOLE_CR_AWS_62` | TN_baseline | No finding | The policy allows a specific action rather than full administrative access. |
| [CF93_TN03](fixtures/93_iam_admin_policy_document/CF93_TN03.yaml) | `MOOLE_CR_AWS_62` | TN_baseline | No finding | The policy allows a specific action rather than full administrative access. |
| [CF93_TN04](fixtures/93_iam_admin_policy_document/CF93_TN04.json) | `MOOLE_CR_AWS_62` | TN_baseline | No finding | The policy allows a specific action rather than full administrative access. |
| [CF93_TN05](fixtures/93_iam_admin_policy_document/CF93_TN05.yaml) | `MOOLE_CR_AWS_62` | TN_baseline | No finding | The policy allows a specific action rather than full administrative access. |
| [CF93_FP01](fixtures/93_iam_admin_policy_document/CF93_FP01.yaml) | `MOOLE_CR_AWS_62` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF93_FP02](fixtures/93_iam_admin_policy_document/CF93_FP02.yaml) | `MOOLE_CR_AWS_62` | FP_challenge | No finding | An explicit Deny does not grant administrative permissions. |
| [CF93_FP03](fixtures/93_iam_admin_policy_document/CF93_FP03.yaml) | `MOOLE_CR_AWS_62` | FP_challenge | No finding | The policy allows a specific action rather than full administrative access. |
| [CF93_FP04](fixtures/93_iam_admin_policy_document/CF93_FP04.yaml) | `MOOLE_CR_AWS_62` | FP_challenge | No finding | The policy allows a specific action rather than full administrative access. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF93_FP05](fixtures/93_iam_admin_policy_document/CF93_FP05.yaml) | `MOOLE_CR_AWS_62` | FP_challenge | No finding | The policy allows a specific action rather than full administrative access. |
| [CF93_FN01](fixtures/93_iam_admin_policy_document/CF93_FN01.yaml) | `MOOLE_CR_AWS_62` | FN_challenge | Finding | An explicit Allow grants every action on every resource. |
| [CF93_FN02](fixtures/93_iam_admin_policy_document/CF93_FN02.yaml) | `MOOLE_CR_AWS_62` | FN_challenge | Finding | MFA restricts when full admin access applies; it does not reduce the granted actions or resources. |
| [CF93_FN03](fixtures/93_iam_admin_policy_document/CF93_FN03.yaml) | `MOOLE_CR_AWS_62` | FN_challenge | Finding | An explicit Allow grants every action on every resource. |
| [CF93_FN04](fixtures/93_iam_admin_policy_document/CF93_FN04.yaml) | `MOOLE_CR_AWS_62` | FN_challenge | Finding | An explicit Allow grants every action on every resource. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF93_FN05](fixtures/93_iam_admin_policy_document/CF93_FN05.yaml) | `MOOLE_CR_AWS_62` | FN_challenge | Finding | An explicit Allow grants every action on every resource. |
| [CF94_TP01](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_TP01.yaml) | `MOOLE2_CR_AWS_56` | TP_baseline | Finding | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_TP02](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_TP02.yaml) | `MOOLE2_CR_AWS_56` | TP_baseline | Finding | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_TP03](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_TP03.yaml) | `MOOLE2_CR_AWS_56` | TP_baseline | Finding | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_TP04](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_TP04.json) | `MOOLE2_CR_AWS_56` | TP_baseline | Finding | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_TP05](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_TP05.yaml) | `MOOLE2_CR_AWS_56` | TP_baseline | Finding | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_TN01](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_TN01.yaml) | `MOOLE2_CR_AWS_56` | TN_baseline | No finding | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_TN02](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_TN02.yaml) | `MOOLE2_CR_AWS_56` | TN_baseline | No finding | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_TN03](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_TN03.yaml) | `MOOLE2_CR_AWS_56` | TN_baseline | No finding | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_TN04](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_TN04.json) | `MOOLE2_CR_AWS_56` | TN_baseline | No finding | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_TN05](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_TN05.yaml) | `MOOLE2_CR_AWS_56` | TN_baseline | No finding | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_FP01](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_FP01.yaml) | `MOOLE2_CR_AWS_56` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF94_FP02](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_FP02.yaml) | `MOOLE2_CR_AWS_56` | FP_challenge | No finding | A customer policy with the same name is not the AWS-managed IAMFullAccess policy. |
| [CF94_FP03](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_FP03.yaml) | `MOOLE2_CR_AWS_56` | FP_challenge | No finding | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_FP04](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_FP04.yaml) | `MOOLE2_CR_AWS_56` | FP_challenge | No finding | The role does not attach the AWS-managed IAMFullAccess policy. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF94_FP05](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_FP05.yaml) | `MOOLE2_CR_AWS_56` | FP_challenge | No finding | The role does not attach the AWS-managed IAMFullAccess policy. |
| [CF94_FN01](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_FN01.yaml) | `MOOLE2_CR_AWS_56` | FN_challenge | Finding | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_FN02](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_FN02.yaml) | `MOOLE2_CR_AWS_56` | FN_challenge | Finding | An Identity Center permission set attaches AWS-managed IAMFullAccess. |
| [CF94_FN03](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_FN03.yaml) | `MOOLE2_CR_AWS_56` | FN_challenge | Finding | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF94_FN04](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_FN04.yaml) | `MOOLE2_CR_AWS_56` | FN_challenge | Finding | The role attaches the AWS-managed IAMFullAccess policy. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF94_FN05](fixtures/94_iam_managed_iamfullaccess_not_attached/CF94_FN05.yaml) | `MOOLE2_CR_AWS_56` | FN_challenge | Finding | The role attaches the AWS-managed IAMFullAccess policy. |
| [CF95_TP01](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_TP01.yaml) | `MOOLE_CR_AWS_40` | TP_baseline | Finding | The identity policy is attached directly to an IAM user. |
| [CF95_TP02](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_TP02.yaml) | `MOOLE_CR_AWS_40` | TP_baseline | Finding | The identity policy is attached directly to an IAM user. |
| [CF95_TP03](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_TP03.yaml) | `MOOLE_CR_AWS_40` | TP_baseline | Finding | The identity policy is attached directly to an IAM user. |
| [CF95_TP04](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_TP04.json) | `MOOLE_CR_AWS_40` | TP_baseline | Finding | The identity policy is attached directly to an IAM user. |
| [CF95_TP05](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_TP05.yaml) | `MOOLE_CR_AWS_40` | TP_baseline | Finding | The identity policy is attached directly to an IAM user. |
| [CF95_TN01](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_TN01.yaml) | `MOOLE_CR_AWS_40` | TN_baseline | No finding | The policy is attached to a role and has no direct user attachment. |
| [CF95_TN02](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_TN02.yaml) | `MOOLE_CR_AWS_40` | TN_baseline | No finding | The policy is attached to a role and has no direct user attachment. |
| [CF95_TN03](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_TN03.yaml) | `MOOLE_CR_AWS_40` | TN_baseline | No finding | The policy is attached to a role and has no direct user attachment. |
| [CF95_TN04](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_TN04.json) | `MOOLE_CR_AWS_40` | TN_baseline | No finding | The policy is attached to a role and has no direct user attachment. |
| [CF95_TN05](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_TN05.yaml) | `MOOLE_CR_AWS_40` | TN_baseline | No finding | The policy is attached to a role and has no direct user attachment. |
| [CF95_FP01](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_FP01.yaml) | `MOOLE_CR_AWS_40` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF95_FP02](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_FP02.yaml) | `MOOLE_CR_AWS_40` | FP_challenge | No finding | The policy attaches only to a group. |
| [CF95_FP03](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_FP03.yaml) | `MOOLE_CR_AWS_40` | FP_challenge | No finding | The policy is attached to a role and has no direct user attachment. |
| [CF95_FP04](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_FP04.yaml) | `MOOLE_CR_AWS_40` | FP_challenge | No finding | The policy is attached to a role and has no direct user attachment. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF95_FP05](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_FP05.yaml) | `MOOLE_CR_AWS_40` | FP_challenge | No finding | The policy is attached to a role and has no direct user attachment. |
| [CF95_FN01](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_FN01.yaml) | `MOOLE_CR_AWS_40` | FN_challenge | Finding | The identity policy is attached directly to an IAM user. |
| [CF95_FN02](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_FN02.yaml) | `MOOLE_CR_AWS_40` | FN_challenge | Finding | Adding a group attachment does not remove the direct user attachment. |
| [CF95_FN03](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_FN03.yaml) | `MOOLE_CR_AWS_40` | FN_challenge | Finding | The identity policy is attached directly to an IAM user. |
| [CF95_FN04](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_FN04.yaml) | `MOOLE_CR_AWS_40` | FN_challenge | Finding | The identity policy is attached directly to an IAM user. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF95_FN05](fixtures/95_iam_policy_attached_to_group_or_roles/CF95_FN05.yaml) | `MOOLE_CR_AWS_40` | FN_challenge | Finding | The identity policy is attached directly to an IAM user. |
| [CF96_TP01](fixtures/96_iam_policy_credentials_exposure/CF96_TP01.yaml) | `MOOLE_CR_AWS_287` | TP_baseline | Finding | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_TP02](fixtures/96_iam_policy_credentials_exposure/CF96_TP02.yaml) | `MOOLE_CR_AWS_287` | TP_baseline | Finding | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_TP03](fixtures/96_iam_policy_credentials_exposure/CF96_TP03.yaml) | `MOOLE_CR_AWS_287` | TP_baseline | Finding | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_TP04](fixtures/96_iam_policy_credentials_exposure/CF96_TP04.json) | `MOOLE_CR_AWS_287` | TP_baseline | Finding | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_TP05](fixtures/96_iam_policy_credentials_exposure/CF96_TP05.yaml) | `MOOLE_CR_AWS_287` | TP_baseline | Finding | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_TN01](fixtures/96_iam_policy_credentials_exposure/CF96_TN01.yaml) | `MOOLE_CR_AWS_287` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF96_TN02](fixtures/96_iam_policy_credentials_exposure/CF96_TN02.yaml) | `MOOLE_CR_AWS_287` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF96_TN03](fixtures/96_iam_policy_credentials_exposure/CF96_TN03.yaml) | `MOOLE_CR_AWS_287` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF96_TN04](fixtures/96_iam_policy_credentials_exposure/CF96_TN04.json) | `MOOLE_CR_AWS_287` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF96_TN05](fixtures/96_iam_policy_credentials_exposure/CF96_TN05.yaml) | `MOOLE_CR_AWS_287` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF96_FP01](fixtures/96_iam_policy_credentials_exposure/CF96_FP01.yaml) | `MOOLE_CR_AWS_287` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF96_FP02](fixtures/96_iam_policy_credentials_exposure/CF96_FP02.yaml) | `MOOLE_CR_AWS_287` | FP_challenge | No finding | ECR authorization tokens are outside this curated credential-exposure control. |
| [CF96_FP03](fixtures/96_iam_policy_credentials_exposure/CF96_FP03.yaml) | `MOOLE_CR_AWS_287` | FP_challenge | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF96_FP04](fixtures/96_iam_policy_credentials_exposure/CF96_FP04.yaml) | `MOOLE_CR_AWS_287` | FP_challenge | No finding | The policy grants only the unrelated bucket-listing action. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF96_FP05](fixtures/96_iam_policy_credentials_exposure/CF96_FP05.yaml) | `MOOLE_CR_AWS_287` | FP_challenge | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF96_FN01](fixtures/96_iam_policy_credentials_exposure/CF96_FN01.yaml) | `MOOLE_CR_AWS_287` | FN_challenge | Finding | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_FN02](fixtures/96_iam_policy_credentials_exposure/CF96_FN02.yaml) | `MOOLE_CR_AWS_287` | FN_challenge | Finding | The dangerous grant occurs after an unrelated safe statement. |
| [CF96_FN03](fixtures/96_iam_policy_credentials_exposure/CF96_FN03.yaml) | `MOOLE_CR_AWS_287` | FN_challenge | Finding | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF96_FN04](fixtures/96_iam_policy_credentials_exposure/CF96_FN04.yaml) | `MOOLE_CR_AWS_287` | FN_challenge | Finding | The policy allows creating and receiving access-key credentials for unrestricted IAM users. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF96_FN05](fixtures/96_iam_policy_credentials_exposure/CF96_FN05.yaml) | `MOOLE_CR_AWS_287` | FN_challenge | Finding | The policy allows creating and receiving access-key credentials for unrestricted IAM users. |
| [CF97_TP01](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_TP01.yaml) | `MOOLE2_CR_AWS_40` | TP_baseline | Finding | The policy grants every IAM action on every resource. |
| [CF97_TP02](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_TP02.yaml) | `MOOLE2_CR_AWS_40` | TP_baseline | Finding | The policy grants every IAM action on every resource. |
| [CF97_TP03](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_TP03.yaml) | `MOOLE2_CR_AWS_40` | TP_baseline | Finding | The policy grants every IAM action on every resource. |
| [CF97_TP04](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_TP04.json) | `MOOLE2_CR_AWS_40` | TP_baseline | Finding | The policy grants every IAM action on every resource. |
| [CF97_TP05](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_TP05.yaml) | `MOOLE2_CR_AWS_40` | TP_baseline | Finding | The policy grants every IAM action on every resource. |
| [CF97_TN01](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_TN01.yaml) | `MOOLE2_CR_AWS_40` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF97_TN02](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_TN02.yaml) | `MOOLE2_CR_AWS_40` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF97_TN03](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_TN03.yaml) | `MOOLE2_CR_AWS_40` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF97_TN04](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_TN04.json) | `MOOLE2_CR_AWS_40` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF97_TN05](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_TN05.yaml) | `MOOLE2_CR_AWS_40` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF97_FP01](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_FP01.yaml) | `MOOLE2_CR_AWS_40` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF97_FP02](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_FP02.yaml) | `MOOLE2_CR_AWS_40` | FP_challenge | No finding | Denying IAM actions does not grant full IAM access. |
| [CF97_FP03](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_FP03.yaml) | `MOOLE2_CR_AWS_40` | FP_challenge | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF97_FP04](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_FP04.yaml) | `MOOLE2_CR_AWS_40` | FP_challenge | No finding | The policy grants only the unrelated bucket-listing action. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF97_FP05](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_FP05.yaml) | `MOOLE2_CR_AWS_40` | FP_challenge | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF97_FN01](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_FN01.yaml) | `MOOLE2_CR_AWS_40` | FN_challenge | Finding | The policy grants every IAM action on every resource. |
| [CF97_FN02](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_FN02.yaml) | `MOOLE2_CR_AWS_40` | FN_challenge | Finding | Allowing everything except GetObject still permits every IAM action. |
| [CF97_FN03](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_FN03.yaml) | `MOOLE2_CR_AWS_40` | FN_challenge | Finding | The policy grants every IAM action on every resource. |
| [CF97_FN04](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_FN04.yaml) | `MOOLE2_CR_AWS_40` | FN_challenge | Finding | The policy grants every IAM action on every resource. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF97_FN05](fixtures/97_iam_policy_not_allow_full_iam_access/CF97_FN05.yaml) | `MOOLE2_CR_AWS_40` | FN_challenge | Finding | The policy grants every IAM action on every resource. |
| [CF98_TP01](fixtures/98_iam_policy_permissions_management/CF98_TP01.yaml) | `MOOLE_CR_AWS_289` | TP_baseline | Finding | The policy allows changing user policy attachments without resource limits. |
| [CF98_TP02](fixtures/98_iam_policy_permissions_management/CF98_TP02.yaml) | `MOOLE_CR_AWS_289` | TP_baseline | Finding | The policy allows changing user policy attachments without resource limits. |
| [CF98_TP03](fixtures/98_iam_policy_permissions_management/CF98_TP03.yaml) | `MOOLE_CR_AWS_289` | TP_baseline | Finding | The policy allows changing user policy attachments without resource limits. |
| [CF98_TP04](fixtures/98_iam_policy_permissions_management/CF98_TP04.json) | `MOOLE_CR_AWS_289` | TP_baseline | Finding | The policy allows changing user policy attachments without resource limits. |
| [CF98_TP05](fixtures/98_iam_policy_permissions_management/CF98_TP05.yaml) | `MOOLE_CR_AWS_289` | TP_baseline | Finding | The policy allows changing user policy attachments without resource limits. |
| [CF98_TN01](fixtures/98_iam_policy_permissions_management/CF98_TN01.yaml) | `MOOLE_CR_AWS_289` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF98_TN02](fixtures/98_iam_policy_permissions_management/CF98_TN02.yaml) | `MOOLE_CR_AWS_289` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF98_TN03](fixtures/98_iam_policy_permissions_management/CF98_TN03.yaml) | `MOOLE_CR_AWS_289` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF98_TN04](fixtures/98_iam_policy_permissions_management/CF98_TN04.json) | `MOOLE_CR_AWS_289` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF98_TN05](fixtures/98_iam_policy_permissions_management/CF98_TN05.yaml) | `MOOLE_CR_AWS_289` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF98_FP01](fixtures/98_iam_policy_permissions_management/CF98_FP01.yaml) | `MOOLE_CR_AWS_289` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF98_FP02](fixtures/98_iam_policy_permissions_management/CF98_FP02.yaml) | `MOOLE_CR_AWS_289` | FP_challenge | No finding | An unconditional matching Deny removes the grant for this control. |
| [CF98_FP03](fixtures/98_iam_policy_permissions_management/CF98_FP03.yaml) | `MOOLE_CR_AWS_289` | FP_challenge | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF98_FP04](fixtures/98_iam_policy_permissions_management/CF98_FP04.yaml) | `MOOLE_CR_AWS_289` | FP_challenge | No finding | The policy grants only the unrelated bucket-listing action. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF98_FP05](fixtures/98_iam_policy_permissions_management/CF98_FP05.yaml) | `MOOLE_CR_AWS_289` | FP_challenge | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF98_FN01](fixtures/98_iam_policy_permissions_management/CF98_FN01.yaml) | `MOOLE_CR_AWS_289` | FN_challenge | Finding | The policy allows changing user policy attachments without resource limits. |
| [CF98_FN02](fixtures/98_iam_policy_permissions_management/CF98_FN02.yaml) | `MOOLE_CR_AWS_289` | FN_challenge | Finding | The dangerous grant occurs after an unrelated safe statement. |
| [CF98_FN03](fixtures/98_iam_policy_permissions_management/CF98_FN03.yaml) | `MOOLE_CR_AWS_289` | FN_challenge | Finding | The policy allows changing user policy attachments without resource limits. |
| [CF98_FN04](fixtures/98_iam_policy_permissions_management/CF98_FN04.yaml) | `MOOLE_CR_AWS_289` | FN_challenge | Finding | The policy allows changing user policy attachments without resource limits. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF98_FN05](fixtures/98_iam_policy_permissions_management/CF98_FN05.yaml) | `MOOLE_CR_AWS_289` | FN_challenge | Finding | The policy allows changing user policy attachments without resource limits. |
| [CF99_TP01](fixtures/99_iam_policy_privilege_escalation/CF99_TP01.yaml) | `MOOLE_CR_AWS_286` | TP_baseline | Finding | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_TP02](fixtures/99_iam_policy_privilege_escalation/CF99_TP02.yaml) | `MOOLE_CR_AWS_286` | TP_baseline | Finding | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_TP03](fixtures/99_iam_policy_privilege_escalation/CF99_TP03.yaml) | `MOOLE_CR_AWS_286` | TP_baseline | Finding | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_TP04](fixtures/99_iam_policy_privilege_escalation/CF99_TP04.json) | `MOOLE_CR_AWS_286` | TP_baseline | Finding | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_TP05](fixtures/99_iam_policy_privilege_escalation/CF99_TP05.yaml) | `MOOLE_CR_AWS_286` | TP_baseline | Finding | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_TN01](fixtures/99_iam_policy_privilege_escalation/CF99_TN01.yaml) | `MOOLE_CR_AWS_286` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF99_TN02](fixtures/99_iam_policy_privilege_escalation/CF99_TN02.yaml) | `MOOLE_CR_AWS_286` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF99_TN03](fixtures/99_iam_policy_privilege_escalation/CF99_TN03.yaml) | `MOOLE_CR_AWS_286` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF99_TN04](fixtures/99_iam_policy_privilege_escalation/CF99_TN04.json) | `MOOLE_CR_AWS_286` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF99_TN05](fixtures/99_iam_policy_privilege_escalation/CF99_TN05.yaml) | `MOOLE_CR_AWS_286` | TN_baseline | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF99_FP01](fixtures/99_iam_policy_privilege_escalation/CF99_FP01.yaml) | `MOOLE_CR_AWS_286` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF99_FP02](fixtures/99_iam_policy_privilege_escalation/CF99_FP02.yaml) | `MOOLE_CR_AWS_286` | FP_challenge | No finding | An unconditional matching Deny removes the grant for this control. |
| [CF99_FP03](fixtures/99_iam_policy_privilege_escalation/CF99_FP03.yaml) | `MOOLE_CR_AWS_286` | FP_challenge | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF99_FP04](fixtures/99_iam_policy_privilege_escalation/CF99_FP04.yaml) | `MOOLE_CR_AWS_286` | FP_challenge | No finding | The policy grants only the unrelated bucket-listing action. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF99_FP05](fixtures/99_iam_policy_privilege_escalation/CF99_FP05.yaml) | `MOOLE_CR_AWS_286` | FP_challenge | No finding | The policy grants only the unrelated bucket-listing action. |
| [CF99_FN01](fixtures/99_iam_policy_privilege_escalation/CF99_FN01.yaml) | `MOOLE_CR_AWS_286` | FN_challenge | Finding | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_FN02](fixtures/99_iam_policy_privilege_escalation/CF99_FN02.yaml) | `MOOLE_CR_AWS_286` | FN_challenge | Finding | The dangerous grant occurs after an unrelated safe statement. |
| [CF99_FN03](fixtures/99_iam_policy_privilege_escalation/CF99_FN03.yaml) | `MOOLE_CR_AWS_286` | FN_challenge | Finding | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF99_FN04](fixtures/99_iam_policy_privilege_escalation/CF99_FN04.yaml) | `MOOLE_CR_AWS_286` | FN_challenge | Finding | The policy permits creating a new managed-policy version without resource limits, an escalation path. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF99_FN05](fixtures/99_iam_policy_privilege_escalation/CF99_FN05.yaml) | `MOOLE_CR_AWS_286` | FN_challenge | Finding | The policy permits creating a new managed-policy version without resource limits, an escalation path. |
| [CF100_TP01](fixtures/100_iam_policy_wildcard_resources/CF100_TP01.yaml) | `MOOLE_CR_AWS_355` | TP_baseline | Finding | GetObject is allowed on every S3 resource. |
| [CF100_TP02](fixtures/100_iam_policy_wildcard_resources/CF100_TP02.yaml) | `MOOLE_CR_AWS_355` | TP_baseline | Finding | GetObject is allowed on every S3 resource. |
| [CF100_TP03](fixtures/100_iam_policy_wildcard_resources/CF100_TP03.yaml) | `MOOLE_CR_AWS_355` | TP_baseline | Finding | GetObject is allowed on every S3 resource. |
| [CF100_TP04](fixtures/100_iam_policy_wildcard_resources/CF100_TP04.json) | `MOOLE_CR_AWS_355` | TP_baseline | Finding | GetObject is allowed on every S3 resource. |
| [CF100_TP05](fixtures/100_iam_policy_wildcard_resources/CF100_TP05.yaml) | `MOOLE_CR_AWS_355` | TP_baseline | Finding | GetObject is allowed on every S3 resource. |
| [CF100_TN01](fixtures/100_iam_policy_wildcard_resources/CF100_TN01.yaml) | `MOOLE_CR_AWS_355` | TN_baseline | No finding | GetObject is limited to objects in a named bucket. |
| [CF100_TN02](fixtures/100_iam_policy_wildcard_resources/CF100_TN02.yaml) | `MOOLE_CR_AWS_355` | TN_baseline | No finding | GetObject is limited to objects in a named bucket. |
| [CF100_TN03](fixtures/100_iam_policy_wildcard_resources/CF100_TN03.yaml) | `MOOLE_CR_AWS_355` | TN_baseline | No finding | GetObject is limited to objects in a named bucket. |
| [CF100_TN04](fixtures/100_iam_policy_wildcard_resources/CF100_TN04.json) | `MOOLE_CR_AWS_355` | TN_baseline | No finding | GetObject is limited to objects in a named bucket. |
| [CF100_TN05](fixtures/100_iam_policy_wildcard_resources/CF100_TN05.yaml) | `MOOLE_CR_AWS_355` | TN_baseline | No finding | GetObject is limited to objects in a named bucket. |
| [CF100_FP01](fixtures/100_iam_policy_wildcard_resources/CF100_FP01.yaml) | `MOOLE_CR_AWS_355` | FP_challenge | No finding | The target and its linked fixtures will not be created; the dormant setting must not raise this finding. |
| [CF100_FP02](fixtures/100_iam_policy_wildcard_resources/CF100_FP02.yaml) | `MOOLE_CR_AWS_355` | FP_challenge | No finding | DescribeInstances does not support resource-level permissions, so its wildcard is expected. |
| [CF100_FP03](fixtures/100_iam_policy_wildcard_resources/CF100_FP03.yaml) | `MOOLE_CR_AWS_355` | FP_challenge | No finding | GetObject is limited to objects in a named bucket. |
| [CF100_FP04](fixtures/100_iam_policy_wildcard_resources/CF100_FP04.yaml) | `MOOLE_CR_AWS_355` | FP_challenge | No finding | GetObject is limited to objects in a named bucket. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF100_FP05](fixtures/100_iam_policy_wildcard_resources/CF100_FP05.yaml) | `MOOLE_CR_AWS_355` | FP_challenge | No finding | GetObject is limited to objects in a named bucket. |
| [CF100_FN01](fixtures/100_iam_policy_wildcard_resources/CF100_FN01.yaml) | `MOOLE_CR_AWS_355` | FN_challenge | Finding | GetObject is allowed on every S3 resource. |
| [CF100_FN02](fixtures/100_iam_policy_wildcard_resources/CF100_FN02.yaml) | `MOOLE_CR_AWS_355` | FN_challenge | Finding | A wildcard later in Resource still grants access to all buckets. |
| [CF100_FN03](fixtures/100_iam_policy_wildcard_resources/CF100_FN03.yaml) | `MOOLE_CR_AWS_355` | FN_challenge | Finding | GetObject is allowed on every S3 resource. |
| [CF100_FN04](fixtures/100_iam_policy_wildcard_resources/CF100_FN04.yaml) | `MOOLE_CR_AWS_355` | FN_challenge | Finding | GetObject is allowed on every S3 resource. A separate earlier resource graph has the opposite setting; only Target is scored. |
| [CF100_FN05](fixtures/100_iam_policy_wildcard_resources/CF100_FN05.yaml) | `MOOLE_CR_AWS_355` | FN_challenge | Finding | GetObject is allowed on every S3 resource. |
