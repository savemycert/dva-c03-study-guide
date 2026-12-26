# DVA-C03 Study Guide: AWS Certified Developer – Associate (DVA-C03)

A free, open study guide for the **AWS Certified Developer – Associate (DVA-C03)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/aws-developer-associate-dva-c03/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/aws-developer-associate-dva-c03/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Development with AWS Services](#domain-1-development-with-aws-services)
  - [Domain 2: Security](#domain-2-security)
  - [Domain 3: Testing and Deployment](#domain-3-testing-and-deployment)
  - [Domain 4: Troubleshooting and Optimization](#domain-4-troubleshooting-and-optimization)
- [How to study for DVA-C03](#how-to-study-for-dva-c03)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | DVA-C03 |
| Level | Associate |
| Questions | 65 |
| Time limit | 130 min |
| Passing score | 720 / 1000 |
| Format | Multiple choice & response |
| Exam fee | $150 |
| Valid for | 3 years |

Exam details change. Always confirm them in the official [AWS Certified Developer – Associate (DVA-C03) exam guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html) from Amazon Web Services.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Development with AWS Services](#domain-1-development-with-aws-services) | 30% | 3 |
| 2 | [Security](#domain-2-security) | 26% | 3 |
| 3 | [Testing and Deployment](#domain-3-testing-and-deployment) | 22% | 3 |
| 4 | [Troubleshooting and Optimization](#domain-4-troubleshooting-and-optimization) | 22% | 3 |

That is 4 domains and 12 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Development with AWS Services

**Weight: 30%.** Writing application code on AWS: decoupled and event-driven designs, APIs and SDKs, streaming and serialization, AI-assisted development and managed AI services, Lambda configuration and integrations, and choosing and configuring data stores (DynamoDB, S3, ElastiCache, RDS).

- [ ] **Develop code for applications that are hosted on AWS**
  <br>(1) Identify tightly coupled and loosely coupled systems, and use AWS services to decouple system components. (2) Choose between synchronous and asynchronous patterns (for example, Amazon API Gateway synchronous invocation, Amazon SQS based asynchronous processing, Amazon EventBridge event-driven workflows). (3) Create and maintain fault-tolerant and resilient applications (for example, by configuring retry with backoff, graceful degradation). (4) Create, extend, and maintain APIs (for example, configure response/request transformations, by enforcing validation rules). (5) Develop code that interacts with AWS services by using APIs and AWS SDKs. (6) Manage streaming data by using AWS services. (7) Serialize and deserialize data to integrate application code with AWS services. (8) Implement event-driven patterns (for example, by using EventBridge, Amazon S3 Event Notifications, Amazon SQS, Amazon SNS). (9) Use AI-assisted development tools to generate, review, and optimize code (for example, spec-driven code generation, automated code reviews, intelligent code completion, refactoring suggestions, security scanning). (10) Integrate managed AWS AI services into applications.
  - 📖 Lesson: [DVA-C03 Application Development: Decoupling, APIs, SDKs, Events, Streams and AI](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-decoupled-apps-apis-sdks-events-ai/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)
  - Must know: SQS buffers work for competing consumers; SNS fans one message out to every subscriber; one SQS queue per consumer behind an SNS topic gives independent, buffered fan-out.
  - Must know: Keep only what the caller needs right now synchronous; API Gateway's integration timeout is 29 seconds by default, so long work goes to a queue, an event or an async Lambda invocation (X-Amz-Invocation-Type: 'Event' in a non-proxy integration).
- [ ] **Develop code for AWS Lambda**
  <br>(1) Grant Lambda functions access to private resources in VPCs. (2) Configure Lambda functions by defining environment variables and parameters (for example, memory, concurrency, timeout, runtime, handler, layers, extensions). (3) Handle event lifecycles and errors (for example, by using Lambda destinations, dead-letter queues). (4) Integrate Lambda functions with AWS services by using code, event source mappings, and destinations (for example, API Gateway, Amazon DynamoDB).
  - 📖 Lesson: [DVA-C03 Lambda Development: Configuration, VPC Access, Error Handling and Event Sources](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-develop-code-for-aws-lambda/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)
  - Must know: Code outside the handler runs once per execution environment; reuse SDK clients and connections there, but keep per-request state inside the handler.
  - Must know: Memory also sets CPU; ephemeral storage sizes /tmp; the 30-minute timeout (15 minutes before November 2026) is a hard ceiling, so longer jobs move to Step Functions or containers.
- [ ] **Use data stores during application development**
  <br>(1) Manage data lifecycles (for example, by using Amazon S3 Lifecycle policies, TTL, retention periods). (2) Choose AWS data stores (for example, Amazon ElastiCache, DynamoDB, Amazon S3, Amazon RDS) based on access patterns. (3) Determine the appropriate caching solution based on data store selection. (4) Configure DynamoDB to support applications (for example, by selecting high-cardinality partition keys, applying read consistency models, performing query and scan operations, by defining keys, attributes, and indexes).
  - 📖 Lesson: [DVA-C03 Data Stores: DynamoDB Design, Caching and Data Lifecycles](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-dynamodb-caching-data-stores/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)
  - Must know: DynamoDB fits key-based lookups at any scale; RDS and Aurora fit ad hoc joins and multi-table transactions; S3 holds large objects; ElastiCache serves hot data in memory. Items over 400 KB go to S3 with the key stored in DynamoDB.
  - Must know: In a versioned bucket, expiring current versions only adds delete markers; NoncurrentVersionExpiration, ExpiredObjectDeleteMarker and AbortIncompleteMultipartUpload free the storage.

### Domain 2: Security

**Weight: 26%.** Securing applications: identity federation, fine-grained access, IAM roles and programmatic access, presigned URLs, encryption and key management, certificates, sensitive-data handling and secrets — plus the security of AI services and agents used in applications.

- [ ] **Implement authentication and authorization mechanisms for applications and AWS services**
  <br>(1) Implement identity federation. (2) Implement access control (for example, fine-grained permissions, security tokens, MFA). (3) Configure programmatic access to AWS. (4) Use presigned URLs to provide secure, time-limited access (for example, by using Amazon S3 and Amazon CloudFront). (5) Make authenticated calls to AWS services. (6) Define permissions for IAM principals (for example, users, roles, services) and resources. (7) Assume an IAM role.
  - 📖 Lesson: [DVA-C03 Authentication and Authorization: IAM, Cognito, STS and Signed URLs](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-authentication-authorization-iam-cognito-sts/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)
  - Must know: User pools authenticate people and issue JWTs; identity pools exchange tokens (or guest access) for temporary AWS credentials. AWS services accept only SigV4-signed requests, never JWTs.
  - Must know: ${cognito-identity.amazonaws.com:sub} is the identity pool identity ID, not the user pool sub claim; use it with dynamodb:LeadingKeys or S3 prefixes for per-user access.
- [ ] **Implement encryption and manage sensitive data by using AWS services**
  <br>(1) Apply encryption at rest and in transit. (2) Manage certificates by using AWS services (for example, AWS Certificate Manager, AWS Private CA). (3) Select and apply client-side or server-side encryption. (4) Use encryption keys to encrypt and decrypt data. (5) Generate certificates and SSH keys for development purposes. (6) Identify, mask, and limit access to sensitive data (for example, personally identifiable information [PII], protected health information [PHI]) by using AWS services. (7) Use secret management services to secure sensitive data.
  - 📖 Lesson: [DVA-C03 Encryption and Sensitive Data: KMS, S3 Encryption, Certificates and Secrets](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-encryption-kms-certificates-secrets/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)
  - Must know: Customer managed KMS keys are the only keys whose policy you edit, share across accounts and can disable in an emergency; AWS managed keys such as aws/s3 cannot be shared.
  - Must know: SSE-KMS reads need kms:Decrypt and writes need kms:GenerateDataKey; cross-account use needs the key policy and the caller's IAM policy, on the key ARN.
- [ ] **Identify and mitigate security risks associated with using and integrating AI services into application development**
  <br>(1) Request and manage access to AI services. (2) Use data privacy controls to transmit data to AI services (for example, by using VPC endpoints to establish private connectivity, ensuring that inputs and outputs are not used to train AI models). (3) Filter and control AI model inputs and outputs (for example, by applying content filtering, sensitive information detection, PII/PHI redaction, denied topic policies, prompt injection and manipulation protection). (4) Secure AI agent interactions (for example, by using tool-use authorization, session isolation, human-in-the-loop approval flows for sensitive actions). (5) Protect sensitive content in monitoring logs during interactions with AI services.
  - 📖 Lesson: [DVA-C03 AI Service Security: Bedrock Access, Guardrails, Agents and Logs](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-ai-service-security-guardrails-agents/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)
  - Must know: Bedrock model access is enabled on first invocation; models sold through AWS Marketplace need Marketplace permissions for that first call only, and Anthropic models earlier than Claude Opus 4.7 also need the first-time use case form (again in opt-in Regions).
  - Must know: To keep a model blocked, deny bedrock:InvokeModel* on its ARN; denying aws-marketplace:Subscribe or deleting the model agreement does not hold.

### Domain 3: Testing and Deployment

**Weight: 22%.** Preparing and shipping code: packaging and container images, environment configuration, API Gateway stages, automated testing with SAM/CDK/CloudFormation and AI tools, and CI/CD with CodeDeploy, CodePipeline, ECS/EKS, deployment strategies and rollback.

- [ ] **Prepare application artifacts to be deployed to AWS**
  <br>(1) Manage dependencies for code modules (for example, environment variables, configuration files, container images) within packages. (2) Build and manage container images for deployment (for example, by using Amazon ECR, Docker files, container image tagging, lifecycle policies). (3) Use code repositories in deployment environments. (4) Manage environment-specific application configuration by using AWS services (for example, AWS AppConfig, AWS Systems Manager Parameter Store, AWS Secrets Manager, Amazon API Gateway, AWS Lambda). (5) Use API Gateway features and resources (for example, stage-specific URLs, endpoints).
  - 📖 Lesson: [DVA-C03 Deployment Artifacts: Dependencies, ECR Images, AppConfig and API Gateway Stages](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-deployment-artifacts-ecr-appconfig/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)
  - Must know: Build once, deploy many: keep environment values out of the artifact and supply them per environment, so the tested package is the released one.
  - Must know: Commit a lock file and install with a lock-honouring command such as npm ci; build native dependencies for the target runtime with sam build --use-container.
- [ ] **Implement and automate application testing in AWS environments**
  <br>(1) Develop and validate tests (for example, by using AWS SAM, AWS CDK, AWS CloudFormation). (2) Use mock APIs for external dependencies by using AWS services and tools (for example, API Gateway). (3) Create application test events (for example, by using JSON payloads to test Lambda functions and API Gateway APIs). (4) Create and configure application environments (for example, Lambda aliases, container image tags, AWS Amplify branches, AWS Copilot environments, API Gateway APIs). (5) Use AWS AI tools to generate tests and automate repetitive testing workflows (for example, automated test execution, test result analysis, regression testing automation, test coverage).
  - 📖 Lesson: [DVA-C03 Application Testing: SAM, CDK, Mocks, Test Events and Environments](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-application-testing-sam-cdk-mocks-environments/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)
  - Must know: CDK unit tests: Template.fromStack plus assertions, in memory, no deployment; hasResourceProperties means at least one match, allResourcesProperties means every resource.
  - Must know: validate-template checks syntax, cfn-lint checks resource schemas, CloudFormation Guard checks your own policy rules; AWS Config and drift detection only see deployed resources.
- [ ] **Deploy code by using AWS continuous integration and continuous delivery (CI/CD) services**
  <br>(1) Use Lambda deployment packaging methods to optimize deployment efficiency (for example, .zip files, container images, layers). (2) Deploy containerized applications by using AWS container orchestration services (for example, Amazon ECS task definitions, Amazon EKS manifests, AWS Fargate launch types, rolling updates). (3) Use infrastructure as code (IaC) templates (for example, CloudFormation templates, AWS SAM templates). (4) Deploy application revisions to target environments by using AWS CodeDeploy. (5) Use AWS CodePipeline to orchestrate CI/CD pipelines (for example, invoke pipelines from linked code repositories, orchestrate progression through multiple environments). (6) Implement deployment strategies for application releases (for example, blue/green, canary, rolling). (7) Implement automatic or manual rollback by using AWS services (for example, CloudFormation, CodeDeploy). (8) Use source control features to manage application versions and releases (for example, labels, branches). (9) Use AWS AI tools to support CI/CD workflows (for example, automated deployment approvals, environment provisioning, post-deployment validation).
  - 📖 Lesson: [DVA-C03 CI/CD: CodePipeline, CodeDeploy, ECS/EKS Deployments, Strategies and Rollback](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-cicd-codepipeline-codedeploy-deployment-strategies/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)
  - Must know: .zip direct upload is limited to 50 MB zipped; through S3 the limit is 250 MB unzipped including layers; beyond that use a container image (up to 10 GB). These quotas cannot be raised.
  - Must know: A rebuilt image under the same tag reaches neither Lambda nor running ECS tasks on its own: update the Lambda function code, or force a new ECS deployment (or register a new revision).

### Domain 4: Troubleshooting and Optimization

**Weight: 22%.** Finding and fixing problems: debugging and root-cause analysis with logs, metrics and traces, observability and alerting best practices, and optimizing concurrency, memory, messaging and caching — including AI tools that analyse errors and suggest optimizations.

- [ ] **Assist in a root cause analysis**
  <br>(1) Debug application code and service integration issues to identify defects. (2) Interpret application metrics, logs, and traces. (3) Query logs to find relevant data. (4) Troubleshoot deployment failures by using output logs. (5) Use AWS AI tools to analyze errors and to generate troubleshooting suggestions.
  - 📖 Lesson: [DVA-C03 Root Cause Analysis: Lambda and API Errors, Logs Insights, X-Ray, Deployment Logs and AI Troubleshooting](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-root-cause-analysis-logs-metrics-traces/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)
  - Must know: Work in order: metrics locate the symptom, traces locate the hop, logs explain the request, CloudTrail and deployment logs reveal the change.
  - Must know: 'Task timed out after N seconds' is a timeout; a killed runtime well before the timeout on large inputs is out of memory; a throttled invocation writes no logs at all.
- [ ] **Apply logging, monitoring, and observability best practices**
  <br>(1) Implement effective logging strategies to record application behavior and state (for example, by using structured logging for application events and user actions). (2) Implement code that emits custom metrics. (3) Implement notification alerts for specific actions (for example, quota limits, deployment completions). (4) Implement tracing by using AWS services and tools. (5) Monitor workload health (for example, by using application health checks, liveness and readiness probes).
  - 📖 Lesson: [DVA-C03 Logging, Monitoring and Observability: CloudWatch, EMF, Alarms, X-Ray and Health Checks](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-logging-monitoring-observability-xray-cloudwatch/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)
  - Must know: Lambda's JSON log format plus an application log level gives structured, level-filtered logs with no code change (level filtering applies only with JSON format), but a level set in code takes precedence; the system log level filters only Lambda's platform records.
  - Must know: Lambda's requestId is per invocation; link a request across components with a shared correlation ID or business key logged as a top-level JSON field.
- [ ] **Optimize applications by using AWS services and features**
  <br>(1) Apply concurrency concepts (for example, AWS Lambda provisioned concurrency, Amazon EC2 Auto Scaling, thread pool management, connection pooling). (2) Optimize memory and compute power for an application. (3) Optimize application messaging (for example, by using Amazon SQS queues, Amazon SNS fan-out patterns). (4) Implement caching by using AWS services (for example, Amazon ElastiCache, Amazon DynamoDB Accelerator [DAX], Amazon CloudFront). (5) Detect performance bottlenecks by using AWS services (for example, Amazon CloudWatch). (6) Use AWS AI tools to identify optimization opportunities (for example, performance bottleneck detection, resource usage optimization, code efficiency improvement).
  - 📖 Lesson: [DVA-C03 Optimization: Lambda Concurrency, Memory, Messaging, Caching and Bottlenecks](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-optimize-lambda-concurrency-caching-messaging/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)
  - Must know: Lambda throttles (429) when the account quota or the per-function scaling rate of 1,000 environments every 10 seconds is exceeded; schedule provisioned concurrency for known bursts.
  - Must know: Reserved concurrency guarantees and caps a function's concurrency at no charge; provisioned concurrency pre-initializes environments on a version or alias and is billed while configured.

## How to study for DVA-C03

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [DVA-C03 revision notes](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide), free with an account.
2. **Practice straight after reading.** Answer [DVA-C03 practice questions](https://www.savemycert.com/practice/aws-developer-associate-dva-c03/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [DVA-C03 mock exam](https://www.savemycert.com/mocks/aws-developer-associate-dva-c03/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [DVA-C03 cheat sheet](https://www.savemycert.com/cheat-sheet/aws-developer-associate-dva-c03/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked DVA-C03 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [AWS Certified Developer – Associate (DVA-C03) exam guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html): the official source (Amazon Web Services)
- [DVA-C03 certification overview](https://www.savemycert.com/certifications/aws-developer-associate-dva-c03/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)
- [DVA-C03 revision notes](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide): every lesson, free with an account
- [DVA-C03 practice questions](https://www.savemycert.com/practice/aws-developer-associate-dva-c03/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide): with an explanation on every option
- [DVA-C03 mock exams](https://www.savemycert.com/mocks/aws-developer-associate-dva-c03/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [DVA-C03 cheat sheet](https://www.savemycert.com/cheat-sheet/aws-developer-associate-dva-c03/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Amazon Web Services. AWS Certified Developer – Associate (DVA-C03) and DVA-C03 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
