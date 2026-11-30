# Reverse Engineer AWS

How much of the AWS behavior that ordinary applications depend on can we reproduce in small, independently deployable Linux services?

We start with the APIs applications already call. The aim is to run familiar queues, schedules, event routing, and workflows with the AWS SDKs and CLI pointed at a Weeny endpoint. Each service has its own repository and release cycle. Compatibility is documented by operation and behavior, so an endpoint override is a practical option for workloads that fit.

This is part of the Weeny project. We build services that a person or a coding agent can run and debug on a regular Linux server. Weeny Cloud gives coding agents a server to build and deploy on. [Weeny Cloud](https://weeny.cloud) · [Weeny CLI and deployment recipes](https://github.com/weeny-cloud/cli)

## Services

| Service | AWS interface | What it does | Repository |
| --- | --- | --- | --- |
| Queue | Amazon SQS | Durable job delivery, worker leases, retries, and dead-letter queues | [weeny-cloud/queue](https://github.com/weeny-cloud/queue) |
| Scheduler | Amazon EventBridge Scheduler | One-off and recurring schedules that dispatch work to configured targets | [weeny-cloud/scheduler](https://github.com/weeny-cloud/scheduler) |
| EventBridge | Amazon EventBridge Rules | Event ingestion, filtering, routing, and replay | [weeny-cloud/eventbridge](https://github.com/weeny-cloud/eventbridge) |
| Step Functions | AWS Step Functions and Amazon States Language | Durable Standard workflows with waits, workers, and Queue and EventBridge integrations | [weeny-cloud/step-functions](https://github.com/weeny-cloud/step-functions) · [Releases](https://github.com/weeny-cloud/step-functions/releases) · [Compatibility results](https://github.com/weeny-cloud/step-functions/blob/main/docs/compatibility-results.md) |

One end-to-end example ties the four together. Scheduler starts a workflow, Step Functions waits and queues a receipt job, and EventBridge delivers the outcome. The receipt and outcome can be correlated by message ID.

## How we build

1. **Start with the public contract.** Read AWS API and language specs, then exercise the service with real, signed AWS SDK and CLI requests. Begin with a complete application workflow and document the operations it relies on. [AWS documentation](https://docs.aws.amazon.com/) · [Amazon States Language](https://states-language.net/)
2. **Compare observable behavior.** Pin the AWS Emulator release and the evaluation suite revision. Run the same cases against Weeny and the reference emulator. Use AWS-recorded responses where available and report emulator differences separately. [AWS Emulator](https://github.com/aws/aws-emulator) · [Evaluation suite](https://github.com/aws/aws-emulator-evaluation-suite)
3. **Build and test for failure.** Use compact Rust services and local durable storage where they fit. Test what survives a restart, what happens when a delivery is retried, and what failover does to in-flight work. Keep the behavior around duplicate delivery and uncertain acknowledgements explicit.
4. **Publish the evidence with the release.** Keep the tested API surface, missing behavior, and reproduction steps alongside the code. Put workload, concurrency, storage, and hardware next to any throughput or tail-latency result.

## Roadmap

**Amazon DynamoDB is the next candidate.** First verify that signed AWS SDK requests can read and write typed items, query a partition in sort-key order, and make an atomic conditional write that survives restart. Start with a single Linux node. That test will determine the scope of the first release. [DynamoDB API](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/Welcome.html) · [DynamoDB Local usage notes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.UsageNotes.html)

Applications can use S3-compatible object storage from an existing provider. A native S3 implementation is in the unscheduled backlog.

Updated 30 November 2026. **Done** means Weeny has shipped a public release for the scope documented in its repo. **In progress** means implementation has started and links to the repo or PR. **To do** means no implementation has started. Dates show the first public release for shipped services or the kickoff date for work in progress. A dash means the roadmap has no date for that service.

### Released

| AWS service | Status | First public release | Weeny repo |
| --- | --- | --- | --- |
| Amazon SQS | Done | [2026-11-28](https://github.com/weeny-cloud/queue/releases/tag/v0.1.0-alpha.1) | [queue](https://github.com/weeny-cloud/queue) |
| Amazon EventBridge Scheduler | Done | [2026-11-29](https://github.com/weeny-cloud/scheduler/releases/tag/v0.1.0-alpha.1) | [scheduler](https://github.com/weeny-cloud/scheduler) |
| Amazon EventBridge (Rules) | Done | [2026-11-30](https://github.com/weeny-cloud/eventbridge/releases/tag/v0.1.0-alpha.1) | [eventbridge](https://github.com/weeny-cloud/eventbridge) |
| AWS Step Functions (Standard) | Done | [2026-11-30](https://github.com/weeny-cloud/step-functions/releases/tag/v0.3.0) | [step-functions](https://github.com/weeny-cloud/step-functions) |

### Build order

The waves show which services we plan to build first. The first milestone describes the workload each service should support at launch.

#### Serverless building blocks

| Order | AWS service | Status | Date | First milestone |
| ---: | --- | --- | --- | --- |
| 1 | [**Amazon DynamoDB**](https://docs.aws.amazon.com/general/latest/gr/ddb.html) | To do | — | Table creation and inspection, typed items, GetItem, PutItem, UpdateItem, DeleteItem, paginated Query, and atomic conditional writes. |
| 2 | [AWS Lambda](https://docs.aws.amazon.com/general/latest/gr/lambda-service.html) | To do | — | Deploy, configure, and invoke a function. Add Queue event sources and Step Functions invocation. |
| 3 | [Amazon SNS](https://docs.aws.amazon.com/general/latest/gr/sns.html) | To do | — | Topics, subscriptions, publish, and message fan-out to Queue. |
| 4 | [Amazon API Gateway](https://docs.aws.amazon.com/general/latest/gr/apigateway.html) | To do | — | HTTP API routes and stages with HTTP and Lambda backends. |
| 5 | [Amazon CloudWatch Logs](https://docs.aws.amazon.com/general/latest/gr/cwl_region.html) | To do | — | Log groups, streams, ingestion, and filtered reads for functions and workflows. |

#### Application platform

| Order | AWS service | Status | Date | First milestone |
| ---: | --- | --- | --- | --- |
| 6 | [Amazon EventBridge Pipes](https://docs.aws.amazon.com/general/latest/gr/ev_pipes.html) | To do | — | Filter and batch messages from Queue, then forward them to a configured target. |
| 7 | [Amazon DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html) | To do | — | Ordered change records, shard iteration, and an event source for Lambda. |
| 8 | [Amazon Kinesis Data Streams](https://docs.aws.amazon.com/general/latest/gr/ak.html) | To do | — | Put and read records with shard iterators and durable retention. |
| 9 | [AWS STS](https://docs.aws.amazon.com/general/latest/gr/sts.html) | To do | — | Caller identity and temporary role credentials. |
| 10 | [AWS IAM](https://docs.aws.amazon.com/general/latest/gr/iam-service.html) | To do | — | Roles, trust relationships, and policy evaluation for the supported services. |
| 11 | [AWS KMS](https://docs.aws.amazon.com/general/latest/gr/kms.html) | To do | — | Key management, encrypt and decrypt, and data-key generation. |
| 12 | [AWS Secrets Manager](https://docs.aws.amazon.com/general/latest/gr/asm.html) | To do | — | Create and read secrets with version stages. |
| 13 | [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) | To do | — | Read and write versioned parameters and list them by path. |
| 14 | [Amazon RDS](https://docs.aws.amazon.com/general/latest/gr/rds-service.html) | To do | — | Create, describe, and back up a PostgreSQL instance. |
| 15 | [Amazon ElastiCache](https://docs.aws.amazon.com/general/latest/gr/elasticache-service.html) | To do | — | Provision and inspect a Valkey or Redis-compatible endpoint. |
| 16 | [Amazon SES](https://docs.aws.amazon.com/general/latest/gr/ses.html) | To do | — | Send email and observe delivery status through a configured transport. |

#### Infrastructure and operations

| Order | AWS service | Status | Date | First milestone |
| ---: | --- | --- | --- | --- |
| 17 | [Amazon VPC](https://docs.aws.amazon.com/general/latest/gr/vpc-service.html) | To do | — | Networks, subnets, routes, and security groups. |
| 18 | [Amazon EC2](https://docs.aws.amazon.com/general/latest/gr/ec2-service.html) | To do | — | Launch, inspect, stop, and terminate Linux instances. |
| 19 | [Amazon EBS](https://docs.aws.amazon.com/general/latest/gr/ebs-service.html) | To do | — | Create and attach volumes, then snapshot and restore them. |
| 20 | [Amazon Route 53](https://docs.aws.amazon.com/general/latest/gr/r53.html) | To do | — | Hosted zones and DNS records, with change status. |
| 21 | [Elastic Load Balancing](https://docs.aws.amazon.com/general/latest/gr/elb.html) | To do | — | Listeners, target groups, health checks, and traffic routing. |
| 22 | [Amazon ECR](https://docs.aws.amazon.com/general/latest/gr/ecr.html) | To do | — | Registry authentication, image push, and image pull. |
| 23 | [Amazon ECS](https://docs.aws.amazon.com/general/latest/gr/ecs-service.html) | To do | — | Task definitions, task runs, and services using the registry and network APIs. |
| 24 | [AWS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) | To do | — | Run ECS tasks without provisioning a host through EC2. |
| 25 | [Amazon EKS](https://docs.aws.amazon.com/general/latest/gr/eks.html) | To do | — | Provision and inspect Kubernetes clusters and node groups. |
| 26 | [Amazon CloudWatch](https://docs.aws.amazon.com/general/latest/gr/cw_region.html) | To do | — | Publish metrics and evaluate alarms. |
| 27 | [AWS CloudFormation](https://docs.aws.amazon.com/general/latest/gr/cfn.html) | To do | — | Create, update, and delete stacks across the supported services. |

### Full AWS catalog backlog

The roadmap tracks **278 services and API surfaces** in total, including every entry in the AWS General Reference service index and selected separately documented surfaces. The entries below are all **To do** and await sequencing. Some are legacy or managed products. Their first milestone will depend on which behavior is portable to a self-hosted environment. [AWS service endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/aws-service-information.html) · [AWS product catalog](https://aws.amazon.com/products/)

<details>
<summary>Show 247 unscheduled AWS services and API surfaces</summary>

| AWS service | Status | Date |
| --- | --- | --- |
| [Account access management](https://docs.aws.amazon.com/general/latest/gr/account-access.html) | To do | — |
| [Amazon A2I](https://docs.aws.amazon.com/general/latest/gr/a2i.html) | To do | — |
| [Amazon AI Operations](https://docs.aws.amazon.com/general/latest/gr/aiops_region.html) | To do | — |
| [Amazon AppFlow](https://docs.aws.amazon.com/general/latest/gr/appflow.html) | To do | — |
| [Amazon Bedrock](https://docs.aws.amazon.com/general/latest/gr/bedrock.html) | To do | — |
| [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/general/latest/gr/bedrock_agentcore.html) | To do | — |
| [Amazon Chime](https://docs.aws.amazon.com/general/latest/gr/chime.html) | To do | — |
| [Amazon Chime SDK](https://docs.aws.amazon.com/general/latest/gr/chime-sdk.html) | To do | — |
| [Amazon CloudSearch](https://docs.aws.amazon.com/general/latest/gr/cloudsearch.html) | To do | — |
| [Amazon CodeCatalyst](https://docs.aws.amazon.com/general/latest/gr/codecatalyst.html) | To do | — |
| [Amazon Cognito](https://docs.aws.amazon.com/general/latest/gr/cognito.html) | To do | — |
| [Amazon Comprehend](https://docs.aws.amazon.com/general/latest/gr/comprehend.html) | To do | — |
| [Amazon Comprehend Medical](https://docs.aws.amazon.com/general/latest/gr/comprehend-med_region.html) | To do | — |
| [Amazon Data Lifecycle Manager](https://docs.aws.amazon.com/general/latest/gr/dlm.html) | To do | — |
| [Amazon DataZone](https://docs.aws.amazon.com/general/latest/gr/datazone.html) | To do | — |
| [Amazon DocumentDB](https://docs.aws.amazon.com/general/latest/gr/amazondocdb.html) | To do | — |
| [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/general/latest/gr/as.html) | To do | — |
| [Amazon ECR Public](https://docs.aws.amazon.com/general/latest/gr/ecr-public.html) | To do | — |
| [Amazon EFS](https://docs.aws.amazon.com/general/latest/gr/elasticfilesystem.html) | To do | — |
| [Amazon EMR](https://docs.aws.amazon.com/general/latest/gr/emr.html) | To do | — |
| [Amazon EVS](https://docs.aws.amazon.com/general/latest/gr/evs.html) | To do | — |
| [Amazon Fraud Detector](https://docs.aws.amazon.com/general/latest/gr/fraud-detector.html) | To do | — |
| [Amazon FSx](https://docs.aws.amazon.com/general/latest/gr/fsxn.html) | To do | — |
| [Amazon GameLift Servers](https://docs.aws.amazon.com/general/latest/gr/gamelift.html) | To do | — |
| [Amazon GameLift Streams](https://docs.aws.amazon.com/general/latest/gr/gameliftstreams.html) | To do | — |
| [Amazon Glacier](https://docs.aws.amazon.com/general/latest/gr/s3glacier.html) | To do | — |
| [Amazon Inspector](https://docs.aws.amazon.com/general/latest/gr/inspector2.html) | To do | — |
| [Amazon IVS](https://docs.aws.amazon.com/general/latest/gr/ivs.html) | To do | — |
| [Amazon Kendra](https://docs.aws.amazon.com/general/latest/gr/kendra.html) | To do | — |
| [Amazon Keyspaces](https://docs.aws.amazon.com/general/latest/gr/keyspaces.html) | To do | — |
| [Amazon Lex](https://docs.aws.amazon.com/general/latest/gr/lex.html) | To do | — |
| [Amazon Location Service](https://docs.aws.amazon.com/general/latest/gr/location.html) | To do | — |
| [Amazon Managed Grafana](https://docs.aws.amazon.com/general/latest/gr/grafana-service.html) | To do | — |
| [Amazon Managed Service for Prometheus](https://docs.aws.amazon.com/general/latest/gr/prometheus-service.html) | To do | — |
| [Amazon MemoryDB](https://docs.aws.amazon.com/general/latest/gr/memorydb-service.html) | To do | — |
| [Amazon ML](https://docs.aws.amazon.com/general/latest/gr/machinelearning.html) | To do | — |
| [Amazon Monitron](https://docs.aws.amazon.com/general/latest/gr/monitron.html) | To do | — |
| [Amazon MQ](https://docs.aws.amazon.com/general/latest/gr/amazon-mq.html) | To do | — |
| [Amazon MSK](https://docs.aws.amazon.com/general/latest/gr/msk.html) | To do | — |
| [Amazon MSK Connect](https://docs.aws.amazon.com/general/latest/gr/msk-connect.html) | To do | — |
| [Amazon MWAA](https://docs.aws.amazon.com/general/latest/gr/mwaa.html) | To do | — |
| [Amazon Personalize](https://docs.aws.amazon.com/general/latest/gr/personalize.html) | To do | — |
| [Amazon Pinpoint](https://docs.aws.amazon.com/general/latest/gr/pinpoint.html) | To do | — |
| [Amazon Polly](https://docs.aws.amazon.com/general/latest/gr/pol.html) | To do | — |
| [Amazon Q Business](https://docs.aws.amazon.com/general/latest/gr/amazonq.html) | To do | — |
| [Amazon Q Developer](https://docs.aws.amazon.com/general/latest/gr/amazonqdev.html) | To do | — |
| [Amazon Redshift](https://docs.aws.amazon.com/general/latest/gr/redshift-service.html) | To do | — |
| [Amazon Rekognition](https://docs.aws.amazon.com/general/latest/gr/rekognition.html) | To do | — |
| [Amazon S3](https://docs.aws.amazon.com/general/latest/gr/s3.html) | To do | — |
| [Amazon S3 Control](https://docs.aws.amazon.com/AmazonS3/latest/API/Welcome.html#Welcome_AWS_S3_Control) | To do | — |
| [Amazon S3 Files](https://docs.aws.amazon.com/AmazonS3/latest/API/Welcome.html#Welcome_Amazon_S3_Files) | To do | — |
| [Amazon S3 on Outposts](https://docs.aws.amazon.com/AmazonS3/latest/API/Welcome.html#Welcome_Amazon_S3_on_Outposts) | To do | — |
| [Amazon S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/API/Welcome.html#Welcome_Amazon_S3_Tables) | To do | — |
| [Amazon S3 Vectors](https://docs.aws.amazon.com/AmazonS3/latest/API/Welcome.html#Welcome_Amazon_S3_Vectors) | To do | — |
| [Amazon SimpleDB](https://docs.aws.amazon.com/general/latest/gr/sdb.html) | To do | — |
| [Amazon SWF](https://docs.aws.amazon.com/general/latest/gr/swf-service.html) | To do | — |
| [Amazon Textract](https://docs.aws.amazon.com/general/latest/gr/textract.html) | To do | — |
| [Amazon Transcribe](https://docs.aws.amazon.com/general/latest/gr/transcribe.html) | To do | — |
| [Amazon Translate](https://docs.aws.amazon.com/general/latest/gr/translate-service.html) | To do | — |
| [Amazon WorkMail](https://docs.aws.amazon.com/general/latest/gr/workmail.html) | To do | — |
| [Amazon WorkSpaces](https://docs.aws.amazon.com/general/latest/gr/wsp.html) | To do | — |
| [Amazon WorkSpaces Instances](https://docs.aws.amazon.com/general/latest/gr/wsp-instances.html) | To do | — |
| [Amazon WorkSpaces Secure Browser](https://docs.aws.amazon.com/general/latest/gr/workspacesweb.html) | To do | — |
| [Amplify](https://docs.aws.amazon.com/general/latest/gr/amplify.html) | To do | — |
| [App Mesh](https://docs.aws.amazon.com/general/latest/gr/appmesh.html) | To do | — |
| [App Runner](https://docs.aws.amazon.com/general/latest/gr/apprunner.html) | To do | — |
| [AppFabric](https://docs.aws.amazon.com/general/latest/gr/appfabric.html) | To do | — |
| [Application Auto Scaling](https://docs.aws.amazon.com/general/latest/gr/as-app.html) | To do | — |
| [Application Discovery Service](https://docs.aws.amazon.com/general/latest/gr/appdiscserv.html) | To do | — |
| [ARC](https://docs.aws.amazon.com/general/latest/gr/arc.html) | To do | — |
| [Athena](https://docs.aws.amazon.com/general/latest/gr/athena.html) | To do | — |
| [Audit Manager](https://docs.aws.amazon.com/general/latest/gr/audit-manager.html) | To do | — |
| [Aurora](https://docs.aws.amazon.com/general/latest/gr/aurora.html) | To do | — |
| [Aurora DSQL](https://docs.aws.amazon.com/general/latest/gr/dsql.html) | To do | — |
| [AWS Abuse Signal API](https://docs.aws.amazon.com/general/latest/gr/abuse-signal.html) | To do | — |
| [AWS App Studio](https://docs.aws.amazon.com/general/latest/gr/appstudio.html) | To do | — |
| [AWS AppConfig](https://docs.aws.amazon.com/general/latest/gr/appconfig.html) | To do | — |
| [AWS AppSync](https://docs.aws.amazon.com/general/latest/gr/appsync.html) | To do | — |
| [AWS Auto Scaling](https://docs.aws.amazon.com/general/latest/gr/autoscaling_region.html) | To do | — |
| [AWS Backup](https://docs.aws.amazon.com/general/latest/gr/bk.html) | To do | — |
| [AWS Batch](https://docs.aws.amazon.com/general/latest/gr/batch.html) | To do | — |
| [AWS Billing Conductor](https://docs.aws.amazon.com/general/latest/gr/billingconductor.html) | To do | — |
| [AWS Certificate Manager](https://docs.aws.amazon.com/general/latest/gr/acm.html) | To do | — |
| [AWS Clean Rooms](https://docs.aws.amazon.com/general/latest/gr/clean-rooms.html) | To do | — |
| [AWS Clean Rooms ML](https://docs.aws.amazon.com/general/latest/gr/clean-rooms-ml.html) | To do | — |
| [AWS Cloud Map](https://docs.aws.amazon.com/general/latest/gr/cloud_map.html) | To do | — |
| [AWS Cloud9](https://docs.aws.amazon.com/general/latest/gr/cloud9.html) | To do | — |
| [AWS CloudHSM](https://docs.aws.amazon.com/general/latest/gr/cloudhsm.html) | To do | — |
| [AWS CodeConnections](https://docs.aws.amazon.com/general/latest/gr/codeconnections.html) | To do | — |
| [AWS CodeStar Connections](https://docs.aws.amazon.com/general/latest/gr/codestar_connections.html) | To do | — |
| [AWS CodeStar Notifications](https://docs.aws.amazon.com/general/latest/gr/codestar_notifications.html) | To do | — |
| [AWS Config](https://docs.aws.amazon.com/general/latest/gr/awsconfig.html) | To do | — |
| [AWS Control Catalog](https://docs.aws.amazon.com/general/latest/gr/controlcatalog.html) | To do | — |
| [AWS Control Tower](https://docs.aws.amazon.com/general/latest/gr/controltower.html) | To do | — |
| [AWS Data Exchange](https://docs.aws.amazon.com/general/latest/gr/dataexchange.html) | To do | — |
| [AWS Data Pipeline](https://docs.aws.amazon.com/general/latest/gr/datapipeline.html) | To do | — |
| [AWS Deadline Cloud](https://docs.aws.amazon.com/general/latest/gr/deadlinecloud.html) | To do | — |
| [AWS DeepRacer](https://docs.aws.amazon.com/general/latest/gr/deepracer.html) | To do | — |
| [AWS Direct Connect](https://docs.aws.amazon.com/general/latest/gr/dc.html) | To do | — |
| [AWS DMS](https://docs.aws.amazon.com/general/latest/gr/dms.html) | To do | — |
| [AWS End User Messaging](https://docs.aws.amazon.com/general/latest/gr/end-user-messaging.html) | To do | — |
| [AWS Entity Resolution](https://docs.aws.amazon.com/general/latest/gr/entity-resolution.html) | To do | — |
| [AWS FIS](https://docs.aws.amazon.com/general/latest/gr/fis.html) | To do | — |
| [AWS Glue](https://docs.aws.amazon.com/general/latest/gr/glue.html) | To do | — |
| [AWS Ground Station](https://docs.aws.amazon.com/general/latest/gr/gs.html) | To do | — |
| [AWS Health](https://docs.aws.amazon.com/general/latest/gr/awshealth.html) | To do | — |
| [AWS HealthOmics](https://docs.aws.amazon.com/general/latest/gr/healthomics-quotas.html) | To do | — |
| [AWS IoT Core](https://docs.aws.amazon.com/general/latest/gr/iot-core.html) | To do | — |
| [AWS IoT Device Defender](https://docs.aws.amazon.com/general/latest/gr/iot_device_defender.html) | To do | — |
| [AWS IoT Device Management](https://docs.aws.amazon.com/general/latest/gr/iot_device_management.html) | To do | — |
| [AWS IoT FleetWise](https://docs.aws.amazon.com/general/latest/gr/iotfleetwise.html) | To do | — |
| [AWS IoT Greengrass V1](https://docs.aws.amazon.com/general/latest/gr/greengrass.html) | To do | — |
| [AWS IoT Greengrass V2](https://docs.aws.amazon.com/general/latest/gr/greengrassv2.html) | To do | — |
| [AWS IoT SiteWise](https://docs.aws.amazon.com/general/latest/gr/iot-sitewise.html) | To do | — |
| [AWS IoT TwinMaker](https://docs.aws.amazon.com/general/latest/gr/iot-twinmaker.html) | To do | — |
| [AWS IoT Wireless](https://docs.aws.amazon.com/general/latest/gr/iot-lorawan.html) | To do | — |
| [AWS Mainframe Modernization](https://docs.aws.amazon.com/general/latest/gr/m2.html) | To do | — |
| [AWS Managed Services](https://docs.aws.amazon.com/general/latest/gr/managedservices.html) | To do | — |
| [AWS Management Console](https://docs.aws.amazon.com/general/latest/gr/mgmt-console.html) | To do | — |
| [AWS Marketplace](https://docs.aws.amazon.com/general/latest/gr/aws-marketplace.html) | To do | — |
| [AWS MCP Server](https://docs.aws.amazon.com/general/latest/gr/aws-mcp.html) | To do | — |
| [AWS Migration Hub Refactor Spaces](https://docs.aws.amazon.com/general/latest/gr/migrationhub-refactor-spaces.html) | To do | — |
| [AWS Outposts](https://docs.aws.amazon.com/general/latest/gr/outposts_region.html) | To do | — |
| [AWS Payment Cryptography](https://docs.aws.amazon.com/general/latest/gr/payment-cryptography.html) | To do | — |
| [AWS PCS](https://docs.aws.amazon.com/general/latest/gr/pcs.html) | To do | — |
| [AWS Private CA](https://docs.aws.amazon.com/general/latest/gr/pca.html) | To do | — |
| [AWS Proton](https://docs.aws.amazon.com/general/latest/gr/proton.html) | To do | — |
| [AWS Quick Sight](https://docs.aws.amazon.com/general/latest/gr/quicksight.html) | To do | — |
| [AWS RAM](https://docs.aws.amazon.com/general/latest/gr/ram.html) | To do | — |
| [AWS re:Post Private](https://docs.aws.amazon.com/general/latest/gr/repostprivate.html) | To do | — |
| [AWS Security Incident Response](https://docs.aws.amazon.com/general/latest/gr/securityir.html) | To do | — |
| [AWS Serverless Application Repository](https://docs.aws.amazon.com/general/latest/gr/serverlessrepo.html) | To do | — |
| [AWS Service Catalog endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/servicecatalog.html) | To do | — |
| [AWS Sign-In](https://docs.aws.amazon.com/general/latest/gr/signin-service.html) | To do | — |
| [AWS Signer](https://docs.aws.amazon.com/general/latest/gr/signer.html) | To do | — |
| [AWS Systems Manager for SAP](https://docs.aws.amazon.com/general/latest/gr/ssm-sap.html) | To do | — |
| [AWS TNB](https://docs.aws.amazon.com/general/latest/gr/tnb.html) | To do | — |
| [AWS Transform](https://docs.aws.amazon.com/general/latest/gr/aws-transform.html) | To do | — |
| [AWS User Experience Customization](https://docs.aws.amazon.com/general/latest/gr/uxc.html) | To do | — |
| [AWS WAF](https://docs.aws.amazon.com/general/latest/gr/waf.html) | To do | — |
| [AWS WAF Classic](https://docs.aws.amazon.com/general/latest/gr/waf-classic.html) | To do | — |
| [AWS Well-Architected](https://docs.aws.amazon.com/general/latest/gr/wellarchitected.html) | To do | — |
| [AWS Wickr](https://docs.aws.amazon.com/general/latest/gr/wickr.html) | To do | — |
| [B2B Data Interchange](https://docs.aws.amazon.com/general/latest/gr/b2bi-service.html) | To do | — |
| [Billing and Cost Management](https://docs.aws.amazon.com/general/latest/gr/billing.html) | To do | — |
| [Braket](https://docs.aws.amazon.com/general/latest/gr/braket.html) | To do | — |
| [Cloud Control API](https://docs.aws.amazon.com/general/latest/gr/cloudcontrolapi.html) | To do | — |
| [Cloud Directory](https://docs.aws.amazon.com/general/latest/gr/clouddirectory.html) | To do | — |
| [Cloud WAN](https://docs.aws.amazon.com/general/latest/gr/cloudwan.html) | To do | — |
| [CloudFront](https://docs.aws.amazon.com/general/latest/gr/cf_region.html) | To do | — |
| [CloudShell](https://docs.aws.amazon.com/general/latest/gr/cloudshell.html) | To do | — |
| [CloudTrail](https://docs.aws.amazon.com/general/latest/gr/ct.html) | To do | — |
| [CloudWatch Application Insights](https://docs.aws.amazon.com/general/latest/gr/applicationinsights.html) | To do | — |
| [CloudWatch Application Signals](https://docs.aws.amazon.com/general/latest/gr/cwApplicationSignals_region.html) | To do | — |
| [CloudWatch Events](https://docs.aws.amazon.com/general/latest/gr/cwe_region.html) | To do | — |
| [CloudWatch Internet Monitor](https://docs.aws.amazon.com/general/latest/gr/cwim_region.html) | To do | — |
| [CloudWatch Network Synthetic Monitor](https://docs.aws.amazon.com/general/latest/gr/cwnm_region.html) | To do | — |
| [CloudWatch OAM](https://docs.aws.amazon.com/general/latest/gr/cloudwatchoam.html) | To do | — |
| [CloudWatch Observability Admin](https://docs.aws.amazon.com/general/latest/gr/cwobsadmin.html) | To do | — |
| [CloudWatch Omni](https://docs.aws.amazon.com/general/latest/gr/cwomni.html) | To do | — |
| [CloudWatch RUM](https://docs.aws.amazon.com/general/latest/gr/cw_rum_region.html) | To do | — |
| [CloudWatch Synthetics](https://docs.aws.amazon.com/general/latest/gr/cw-synthetics_region.html) | To do | — |
| [CodeArtifact](https://docs.aws.amazon.com/general/latest/gr/codeartifact.html) | To do | — |
| [CodeBuild](https://docs.aws.amazon.com/general/latest/gr/codebuild.html) | To do | — |
| [CodeCommit](https://docs.aws.amazon.com/general/latest/gr/codecommit.html) | To do | — |
| [CodeDeploy](https://docs.aws.amazon.com/general/latest/gr/codedeploy.html) | To do | — |
| [CodeGuru Profiler](https://docs.aws.amazon.com/general/latest/gr/codeguru-profiler.html) | To do | — |
| [CodeGuru Reviewer](https://docs.aws.amazon.com/general/latest/gr/codeguru-reviewer.html) | To do | — |
| [CodeGuru Security](https://docs.aws.amazon.com/general/latest/gr/codeguru-security.html) | To do | — |
| [CodePipeline](https://docs.aws.amazon.com/general/latest/gr/codepipeline.html) | To do | — |
| [Compute Optimizer](https://docs.aws.amazon.com/general/latest/gr/compute-optimizer.html) | To do | — |
| [Connect Customer](https://docs.aws.amazon.com/general/latest/gr/connect_region.html) | To do | — |
| [Connect Health](https://docs.aws.amazon.com/general/latest/gr/connecthealth.html) | To do | — |
| [DataBrew](https://docs.aws.amazon.com/general/latest/gr/gluedatabrew.html) | To do | — |
| [DataSync](https://docs.aws.amazon.com/general/latest/gr/datasync.html) | To do | — |
| [Detective](https://docs.aws.amazon.com/general/latest/gr/detective.html) | To do | — |
| [Device Farm](https://docs.aws.amazon.com/general/latest/gr/devicefarm.html) | To do | — |
| [DevOps Guru](https://docs.aws.amazon.com/general/latest/gr/devops-guru.html) | To do | — |
| [Directory Service](https://docs.aws.amazon.com/general/latest/gr/ds_region.html) | To do | — |
| [EC2 Image Builder](https://docs.aws.amazon.com/general/latest/gr/imagebuilder.html) | To do | — |
| [EC2 Instance Connect](https://docs.aws.amazon.com/general/latest/gr/ec2-instance-connect.html) | To do | — |
| [Elastic Beanstalk](https://docs.aws.amazon.com/general/latest/gr/elasticbeanstalk.html) | To do | — |
| [Elastic Disaster Recovery](https://docs.aws.amazon.com/general/latest/gr/drs.html) | To do | — |
| [Elemental Inference](https://docs.aws.amazon.com/general/latest/gr/elemental-inference.html) | To do | — |
| [EventBridge Schemas](https://docs.aws.amazon.com/general/latest/gr/eventbridgeschemas.html) | To do | — |
| [FinSpace](https://docs.aws.amazon.com/general/latest/gr/finspace.html) | To do | — |
| [Firehose](https://docs.aws.amazon.com/general/latest/gr/fh.html) | To do | — |
| [Firewall Manager](https://docs.aws.amazon.com/general/latest/gr/firewallmanager.html) | To do | — |
| [Forecast](https://docs.aws.amazon.com/general/latest/gr/forecast.html) | To do | — |
| [FreeRTOS](https://docs.aws.amazon.com/general/latest/gr/amazon-freertos.html) | To do | — |
| [Global Accelerator](https://docs.aws.amazon.com/general/latest/gr/global_accelerator.html) | To do | — |
| [Global Networks for Transit Gateways](https://docs.aws.amazon.com/general/latest/gr/network_manager.html) | To do | — |
| [GuardDuty](https://docs.aws.amazon.com/general/latest/gr/guardduty.html) | To do | — |
| [HealthImaging](https://docs.aws.amazon.com/general/latest/gr/healthimaging.html) | To do | — |
| [HealthLake](https://docs.aws.amazon.com/general/latest/gr/Amazon-HealthLake.html) | To do | — |
| [IAM Access Analyzer](https://docs.aws.amazon.com/general/latest/gr/access-analyzer.html) | To do | — |
| [IAM Identity Center](https://docs.aws.amazon.com/general/latest/gr/sso.html) | To do | — |
| [IAM Roles Anywhere](https://docs.aws.amazon.com/general/latest/gr/rolesanywhere.html) | To do | — |
| [Incident Manager](https://docs.aws.amazon.com/general/latest/gr/incident-manager.html) | To do | — |
| [Kinesis Video Streams](https://docs.aws.amazon.com/general/latest/gr/akv.html) | To do | — |
| [Lake Formation](https://docs.aws.amazon.com/general/latest/gr/lake-formation.html) | To do | — |
| [Launch Wizard](https://docs.aws.amazon.com/general/latest/gr/launchwizard.html) | To do | — |
| [License Manager](https://docs.aws.amazon.com/general/latest/gr/licensemanager.html) | To do | — |
| [Lightsail](https://docs.aws.amazon.com/general/latest/gr/lightsail.html) | To do | — |
| [Lookout for Equipment](https://docs.aws.amazon.com/general/latest/gr/lookoutequipment.html) | To do | — |
| [Macie](https://docs.aws.amazon.com/general/latest/gr/macie.html) | To do | — |
| [Managed Blockchain](https://docs.aws.amazon.com/general/latest/gr/managedblockchain.html) | To do | — |
| [Managed Service for Apache Flink](https://docs.aws.amazon.com/general/latest/gr/ka.html) | To do | — |
| [MediaConnect](https://docs.aws.amazon.com/general/latest/gr/mediaconnect.html) | To do | — |
| [MediaConvert](https://docs.aws.amazon.com/general/latest/gr/mediaconvert.html) | To do | — |
| [MediaLive](https://docs.aws.amazon.com/general/latest/gr/medialive_region.html) | To do | — |
| [MediaPackage](https://docs.aws.amazon.com/general/latest/gr/mediapackage.html) | To do | — |
| [MediaTailor](https://docs.aws.amazon.com/general/latest/gr/mediatailor.html) | To do | — |
| [MGN](https://docs.aws.amazon.com/general/latest/gr/mgn.html) | To do | — |
| [Migration Hub](https://docs.aws.amazon.com/general/latest/gr/migrationhubn.html) | To do | — |
| [Migration Hub Orchestrator](https://docs.aws.amazon.com/general/latest/gr/migrationhuborchestrator.html) | To do | — |
| [Migration Hub Strategy Recommendations](https://docs.aws.amazon.com/general/latest/gr/migrationhubstrategy.html) | To do | — |
| [Neptune](https://docs.aws.amazon.com/general/latest/gr/neptune.html) | To do | — |
| [Network Firewall](https://docs.aws.amazon.com/general/latest/gr/network-firewall.html) | To do | — |
| [Network Security Manager](https://docs.aws.amazon.com/general/latest/gr/network-security-manager.html) | To do | — |
| [OpenSearch Service](https://docs.aws.amazon.com/general/latest/gr/opensearch-service.html) | To do | — |
| [Oracle Database@AWS](https://docs.aws.amazon.com/general/latest/gr/odb-service.html) | To do | — |
| [Organizations](https://docs.aws.amazon.com/general/latest/gr/ao.html) | To do | — |
| [Quick Setup](https://docs.aws.amazon.com/general/latest/gr/quick-setup.html) | To do | — |
| [Recycle Bin](https://docs.aws.amazon.com/general/latest/gr/rbin.html) | To do | — |
| [Red Hat OpenShift Service on AWS](https://docs.aws.amazon.com/general/latest/gr/rosa.html) | To do | — |
| [Resilience Hub](https://docs.aws.amazon.com/general/latest/gr/resiliencehub.html) | To do | — |
| [Resource Explorer](https://docs.aws.amazon.com/general/latest/gr/arex.html) | To do | — |
| [Resource Groups and Tagging](https://docs.aws.amazon.com/general/latest/gr/arg.html) | To do | — |
| [SageMaker AI](https://docs.aws.amazon.com/general/latest/gr/sagemaker.html) | To do | — |
| [Security Hub CSPM](https://docs.aws.amazon.com/general/latest/gr/sechub.html) | To do | — |
| [Security Lake](https://docs.aws.amazon.com/general/latest/gr/securitylake.html) | To do | — |
| [Service Quotas](https://docs.aws.amazon.com/general/latest/gr/servicequotas.html) | To do | — |
| [Shield Advanced](https://docs.aws.amazon.com/general/latest/gr/shield.html) | To do | — |
| [Snow Family](https://docs.aws.amazon.com/general/latest/gr/snowball.html) | To do | — |
| [Storage Gateway](https://docs.aws.amazon.com/general/latest/gr/sg.html) | To do | — |
| [Support](https://docs.aws.amazon.com/general/latest/gr/awssupport.html) | To do | — |
| [Systems Manager](https://docs.aws.amazon.com/general/latest/gr/ssm.html) | To do | — |
| [Timestream](https://docs.aws.amazon.com/general/latest/gr/timestream.html) | To do | — |
| [Transfer Family](https://docs.aws.amazon.com/general/latest/gr/transfer-service.html) | To do | — |
| [Trusted Advisor API](https://docs.aws.amazon.com/general/latest/gr/trustedadvisor-pas.html) | To do | — |
| [User Notifications](https://docs.aws.amazon.com/general/latest/gr/notifications.html) | To do | — |
| [Verified Access](https://docs.aws.amazon.com/general/latest/gr/verified-access-service.html) | To do | — |
| [Verified Permissions](https://docs.aws.amazon.com/general/latest/gr/verifiedpermissions.html) | To do | — |
| [VPC Lattice](https://docs.aws.amazon.com/general/latest/gr/vpc-lattice-service.html) | To do | — |
| [WorkSpaces Applications](https://docs.aws.amazon.com/general/latest/gr/aas2.html) | To do | — |
| [X-Ray](https://docs.aws.amazon.com/general/latest/gr/xray.html) | To do | — |

</details>

Start with the individual service README for setup, API coverage, and test instructions.
