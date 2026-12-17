# References and scope

Expected outcomes are authored from each stated configuration objective and service behavior, before comparing scanner outcomes. A passing case satisfies its particular control; it does not claim the whole example is secure.

## Resource definitions

| Positions | Resource | CloudFormation reference |
|---|---|---|
| 51 | `AWS::EC2::Instance` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-instance.html) |
| 52, 53, 54 | `AWS::ECR::Repository` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecr-repository.html) |
| 55 | `AWS::ECS::Cluster` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecs-cluster.html) |
| 56, 57, 58, 60, 61 | `AWS::ECS::TaskDefinition` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecs-taskdefinition.html) |
| 59 | `AWS::ECS::Service` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecs-service.html) |
| 62, 63 | `AWS::EFS::AccessPoint` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-efs-accesspoint.html) |
| 64 | `AWS::EFS::FileSystem` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-efs-filesystem.html) |
| 65, 67, 68 | `AWS::EKS::Cluster` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-eks-cluster.html) |
| 66 | `AWS::EKS::Nodegroup` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-eks-nodegroup.html) |
| 69 | `AWS::ElasticLoadBalancingV2::LoadBalancer` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-elasticloadbalancingv2-loadbalancer.html) |
| 70, 71 | `AWS::ElastiCache::ReplicationGroup` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-elasticache-replicationgroup.html) |
| 72, 73, 74, 75, 76, 77 | `AWS::OpenSearchService::Domain` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-opensearchservice-domain.html) |
| 78, 79, 80, 81 | `AWS::ElasticLoadBalancing::LoadBalancer` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-elasticloadbalancing-loadbalancer.html) |
| 82 | `AWS::EMR::Cluster` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-emr-cluster.html) |
| 83, 84, 85 | `AWS::EMR::SecurityConfiguration` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-emr-securityconfiguration.html) |
| 86, 94 | `AWS::IAM::Role` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iam-role.html) |
| 87 | `AWS::GlobalAccelerator::Accelerator` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-globalaccelerator-accelerator.html) |
| 88 | `AWS::Glue::DataCatalogEncryptionSettings` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-glue-datacatalogencryptionsettings.html) |
| 89 | `AWS::Glue::SecurityConfiguration` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-glue-securityconfiguration.html) |
| 90 | `AWS::Glue::Job` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-glue-job.html) |
| 91 | `AWS::Organizations::Policy` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-organizations-policy.html) |
| 92 | `AWS::GuardDuty::Detector` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-guardduty-detector.html) |
| 93, 96, 97, 98, 99, 100 | `AWS::IAM::ManagedPolicy` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iam-managedpolicy.html) |
| 95 | `AWS::IAM::Policy` | [AWS reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-iam-policy.html) |

## Service-specific interpretations

- ECR tag exclusions can reverse mutability for matching tags. [ECR documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html).
- Global Accelerator now has native FlowLogsEnabled, FlowLogsS3Bucket and FlowLogsS3Prefix properties; omitted logging is disabled. [CloudFormation documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-globalaccelerator-accelerator.html).
- EMR security configuration is JSON. Expression cases preserve native Boolean values rather than assuming arbitrary JSON converts the string "true" into a Boolean. Key and certificate locations are strings. [EMR configuration reference](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-create-security-configuration.html).
- Legacy Elasticsearch uses the documented TLS policy names for that resource. [Legacy endpoint options](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-properties-elasticsearch-domain-domainendpointoptions.html).
- GuardDuty organization policies use authored @@assign syntax. Regional blocks replace the default. The control checks every declared block and an attachment; it does not demand a default block in a region-specific policy. [Policy syntax](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_guardduty_syntax.html).
- IAM CreateAccessKey produces access credentials and is in the credential-exposure control. Secrets Manager reads belong to the separate data-access/exfiltration classification, so they are not used as that control’s baseline. [CreateAccessKey](https://docs.aws.amazon.com/IAM/latest/APIReference/API_CreateAccessKey.html).
- For the reviewed IAM controls, an unconditional matching explicit Deny can neutralize the covered grant. An MFA condition on full administrator access still grants full administrator actions when the condition is satisfied. [IAM evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html).
- Curated exceptions retained in this set include ECR authorization tokens under rule 287, Ray jobs under Glue security-configuration attachment, and HTTP-only listeners under the TLS-negotiation-policy rule. Their separate controls can still report other issues.

Review date: 17 December 2026. Source rule hashes are retained in the separate authoring manifest; fixture hashes are included in this scan repository.
