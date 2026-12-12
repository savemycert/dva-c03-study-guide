# DVA-C03 Sample Questions with Answers

20 worked practice questions for the **AWS Certified Developer – Associate (DVA-C03)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [DVA-C03 practice questions](https://www.savemycert.com/practice/aws-developer-associate-dva-c03/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide) on SaveMyCert.

## Question 1

*Development with AWS Services*

**A developer maintains an order application in which the web tier calls the fulfillment service directly over HTTP. During sales events the fulfillment service slows down, web requests time out, and orders are lost. The web tier must keep accepting orders even when fulfillment is slow or unavailable, and the orders can be fulfilled a few minutes later. What should the developer do?** Choose one.

- **a.** Have the web tier call the fulfillment service through an Amazon API Gateway REST API
- **b.** Have the web tier send each order to an Amazon SQS queue that the fulfillment service polls
- **c.** Place an Application Load Balancer in front of a larger group of fulfillment service instances
- **d.** Raise the HTTP client timeout in the web tier and retry each failed fulfillment call inline

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ API Gateway adds a managed front door but the call is still synchronous request/response, so a slow backend still times out the web tier.
- **b** ✅ The queue stores orders durably and absorbs bursts. The web tier only needs SQS to be available, and the fulfillment service works through the backlog at its own pace.
- **c** ❌ A load balancer spreads requests across instances, but the web tier still waits on fulfillment synchronously. If the service is slow or down, orders still fail.
- **d** ❌ Longer timeouts and inline retries keep the web request waiting even longer, and an unavailable service still loses the order.

**The concept.** A queue between two components removes the requirement that both are available and fast at the same moment.

**Why this is correct.** The requirement is that the producer keeps working when the consumer is slow or down, and that work can happen later. That is the definition of temporal decoupling, which an SQS queue provides: the web tier enqueues and returns, and the fulfillment service consumes when it can. A load balancer, API Gateway and longer timeouts all keep a synchronous dependency in place.

**How to reason it out**

1. Identify the coupling: the web tier waits for fulfillment on every request.
2. Note that a delay of minutes is acceptable, so the work can be asynchronous.
3. Choose the component that stores work durably between producer and consumer: an SQS queue.
4. Reject options that only scale or front the synchronous call.

> **Exam tip:** If the caller does not need the result now, put a queue between it and the slow dependency.

</details>

📖 Learn this topic: [DVA-C03 Application Development: Decoupling, APIs, SDKs, Events, Streams and AI](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-decoupled-apps-apis-sdks-events-ai/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 2

*Development with AWS Services*

**An upload handler synchronously calls a thumbnail service, a metadata service and a notification service in sequence. If any one of them fails, the whole upload fails. The team wants each downstream service to process every upload independently and at its own pace, and wants to add new consumers later without changing the upload handler. Which combination of steps meets these requirements? (Select TWO.)** Choose 2.

- **a.** Subscribe one Amazon SQS queue to an Amazon SNS topic and have the three services poll that queue
- **b.** Invoke each downstream service as a Lambda function with the RequestResponse invocation type
- **c.** Place the downstream services behind one Application Load Balancer with path-based rules
- **d.** Have the handler publish one message per new file to an Amazon SNS topic
- **e.** Give each downstream service its own Amazon SQS queue subscribed to an Amazon SNS topic

<details>
<summary>Show answer and explanation</summary>

**Answer: d, e**

- **a** ❌ SNS delivers one copy to that queue, and consumers sharing a queue compete for messages, so each upload would reach just one of the services instead of each of them.
- **b** ❌ RequestResponse is synchronous invocation, so the handler still waits on each service and still fails when one of them fails.
- **c** ❌ Path-based routing sends each request to one target group; the handler would still call each service synchronously and know about each one.
- **d** ✅ The handler publishes once and no longer knows who consumes the event, so new consumers can subscribe without any change to the handler.
- **e** ✅ Each service gets its own durable copy of every event and processes it at its own pace; a failure in one service no longer affects the others.

**The concept.** SNS-to-SQS fan-out decouples one producer from many independent consumers.

**Why this is correct.** Two separate problems are stated: the producer must not know its consumers (so it can grow without code changes), and each consumer must be isolated and able to work at its own pace. SNS solves the first by delivering one published message to every subscriber. An SQS queue per subscriber solves the second by buffering each consumer's copy. A single shared queue is the tempting near-twin, but competing consumers split messages between them instead of each receiving all of them.

**How to reason it out**

1. Separate the two requirements: unknown future consumers, and independent processing.
2. Publish/subscribe (SNS) removes the producer's knowledge of consumers.
3. A queue per consumer gives each one a durable buffer and isolates failures.
4. Remember that consumers sharing one queue compete for messages.

> **Exam tip:** One copy to every consumer is SNS fan-out; a queue per consumer lets each one fail and recover alone.

</details>

📖 Learn this topic: [DVA-C03 Application Development: Decoupling, APIs, SDKs, Events, Streams and AI](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-decoupled-apps-apis-sdks-events-ai/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 3

*Development with AWS Services*

**A developer exposes a report feature through an Amazon API Gateway REST API that uses a Lambda non-proxy (custom) integration. The function builds a PDF in 2-4 minutes and emails a link when it is done. Clients receive 504 errors, although every report is eventually emailed. The client only needs an acknowledgement that the request was accepted. Which change requires the least code?** Choose one.

- **a.** Add an X-Amz-Invocation-Type header with the static value 'Event' to the integration request
- **b.** Switch to a Lambda proxy integration and return a 202 status code from the function at the end
- **c.** Raise the function timeout to 15 minutes and keep the synchronous integration with Lambda
- **d.** Turn on stage caching with a TTL longer than the time that the function needs to build a report

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ With this header, API Gateway invokes the function asynchronously: Lambda queues the event and API Gateway returns immediately, while the function keeps running and sends the email.
- **b** ❌ The invocation stays synchronous, so the 202 would only be sent after the multi-minute build, still past the integration timeout.
- **c** ❌ The function already finishes. The 504 comes from the API Gateway integration timeout, which a longer function timeout does not change.
- **d** ❌ Caching only helps repeated identical requests. The first request still waits for the slow synchronous invocation and times out.

**The concept.** API Gateway can invoke a Lambda non-proxy integration asynchronously so the API returns at once.

**Why this is correct.** The client only needs an acknowledgement, so the work does not belong in the request/response path. API Gateway's integration timeout (29 seconds by default) is well below the build time, so any synchronous design returns 504. In a Lambda non-proxy integration, mapping the X-Amz-Invocation-Type header to 'Event' makes API Gateway use asynchronous invocation, which returns at once and needs no function code change. A longer Lambda timeout or a 202 sent after the build both leave the call synchronous.

**How to reason it out**

1. Find where the 504 comes from: the API Gateway integration timeout, not Lambda.
2. Note that the client needs only an acknowledgement, so asynchronous processing fits.
3. Recall that a non-proxy Lambda integration can request asynchronous invocation through the X-Amz-Invocation-Type header.
4. Reject changes that keep the invocation synchronous.

> **Exam tip:** Long work behind API Gateway: invoke it asynchronously and acknowledge, rather than make the client wait.

</details>

📖 Learn this topic: [DVA-C03 Application Development: Decoupling, APIs, SDKs, Events, Streams and AI](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-decoupled-apps-apis-sdks-events-ai/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 4

*Development with AWS Services*

**A developer is writing a Lambda function that must read from an Amazon ElastiCache for Redis OSS cluster. The cluster runs in private subnets of the company's VPC and has no public endpoint. The function currently runs with default networking and its connection attempts time out. What should the developer do so the function can reach the cluster?** Choose one.

- **a.** Connect the function to the cluster's VPC with a security group the cache allows
- **b.** Add a resource-based policy to the function that grants access to the cluster's ARN
- **c.** Create a Lambda function URL and register its address in the cache's security group
- **d.** Grant the execution role permission to the cluster and keep the default networking

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. A VPC-attached function gets network interfaces in the chosen subnets, and the cache's security group can then allow inbound traffic from the function's security group.
- **b** ❌ A function's resource-based policy controls who can invoke the function. It does not create a network path into a private subnet.
- **c** ❌ A function URL is an inbound HTTPS endpoint for calling the function. It gives the function no outbound route into the VPC.
- **d** ❌ IAM permissions do not create network connectivity. With default networking the function runs outside the VPC and cannot route to private addresses.

**The concept.** A Lambda function reaches private VPC resources only when it is configured with VPC subnets and security groups.

**Why this is correct.** By default a function runs in a Lambda-managed VPC with internet access but no route into customer VPCs. Configuring the function with private subnets and a security group places elastic network interfaces in those subnets; the cache's security group then allows the function's security group on the Redis port. IAM, function URLs and resource policies do not change network reachability.

**How to reason it out**

1. Notice the target has only private addresses and the symptom is a timeout, which points to networking.
2. Rule out options that change only permissions or inbound access to the function.
3. Attach the function to the VPC subnets and allow its security group on the target.

> **Exam tip:** Private resource unreachable from Lambda: attach the function to the VPC (subnets + security group), not more IAM.

</details>

📖 Learn this topic: [DVA-C03 Lambda Development: Configuration, VPC Access, Error Handling and Event Sources](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-develop-code-for-aws-lambda/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 5

*Development with AWS Services*

**A developer's application writes diagnostic log files to an Amazon S3 bucket under the logs/ prefix. The files are read often for the first 30 days, rarely until they are one year old, and can be discarded after that. The team wants storage costs to fall automatically as the files age, without writing or scheduling any code. What should the developer configure?** Choose one.

- **a.** S3 Intelligent-Tiering for logs/ objects with the optional archive tiers turned on and no expiration date
- **b.** A Lifecycle rule on logs/ that moves objects to S3 Standard-IA at 30 days and to Glacier Deep Archive at 365 days
- **c.** A Lifecycle rule on logs/ that moves objects to S3 Standard-IA at 30 days and expires them at 365 days
- **d.** A scheduled Lambda function that copies logs/ objects to S3 Standard-IA at 30 days and deletes them at 365 days

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Intelligent-Tiering moves objects between access tiers, but it never deletes them, so year-old files would keep costing money.
- **b** ❌ Archiving keeps paying for files that can be discarded; the requirement after one year calls for an expiration action, not another transition.
- **c** ✅ A Lifecycle rule applies both actions automatically: the transition lowers the cost of rarely read files and the expiration deletes them once they are no longer needed.
- **d** ❌ This produces the same result, but it is custom code on a schedule, which the team ruled out; Lifecycle rules do it natively.

**The concept.** S3 Lifecycle rules: transition actions change an object's storage class at a set age; expiration actions delete it.

**Why this is correct.** The access pattern has three phases: frequent reads, rare reads, then no value. A Lifecycle rule filtered on the logs/ prefix maps directly onto that: transition to S3 Standard-IA at 30 days (the earliest a Lifecycle rule can move objects to Standard-IA) and expire at 365 days. A Lambda job could do the same but is the custom code the team wants to avoid, an extra archive transition keeps data that should be deleted, and Intelligent-Tiering has no deletion step.

**How to reason it out**

1. Map each phase of the access pattern to a storage action.
2. Rare reads after 30 days point to an infrequent-access storage class.
3. No value after a year points to an expiration action, not an archive.
4. Lifecycle rules run both actions with no code, scoped by prefix.

> **Exam tip:** Age-based storage-class changes and deletions belong in an S3 Lifecycle rule, not in scheduled code.

</details>

📖 Learn this topic: [DVA-C03 Data Stores: DynamoDB Design, Caching and Data Lifecycles](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-dynamodb-caching-data-stores/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 6

*Development with AWS Services*

**A checkout API runs one Lambda function that charges the card, adds loyalty points, sends a receipt email and records analytics. The mobile app must show the shopper at once whether the payment succeeded. The other three steps can lag by several minutes. When the email provider is slow, checkout latency spikes. Which design meets the requirements?** Choose one.

- **a.** Start a Step Functions Standard workflow for the four steps and return its execution ARN
- **b.** Take payment in the API call, then publish an EventBridge event that the remaining steps consume
- **c.** Keep the four steps in the API call and add backoff with jitter to the email client's retries
- **d.** Send the checkout, payment included, to an SQS queue and return HTTP 202 to the app at once

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Starting a Standard workflow is asynchronous, so the app gets an execution ARN instead of the payment outcome.
- **b** ✅ Payment stays synchronous, so the app gets its result at once, and the slow, non-urgent steps run asynchronously as event consumers that cannot delay checkout.
- **c** ❌ Backoff makes the email step more reliable but even slower when the provider struggles, and it still runs inside the shopper's request.
- **d** ❌ This removes the latency, but the app no longer learns whether the payment succeeded, which breaks the stated requirement.

**The concept.** Split a request into the part the caller must wait for and the parts that can run later.

**Why this is correct.** Two requirements pull in different directions: the payment result is needed immediately (synchronous), while the other steps tolerate delay and must not affect latency (asynchronous). Only the split design satisfies both. Making everything asynchronous (SQS or a Standard workflow) fixes latency but loses the immediate payment result; keeping everything synchronous keeps the slow email step on the critical path.

**How to reason it out**

1. Mark which outputs the caller needs in the response: only the payment result.
2. Move every step not needed in the response off the request path.
3. Check each option against both requirements: immediate payment result and no email-driven latency.
4. Prefer the design that is synchronous only where the caller truly waits.

> **Exam tip:** Synchronous only for what the caller must see now; everything else becomes an event.

</details>

📖 Learn this topic: [DVA-C03 Application Development: Decoupling, APIs, SDKs, Events, Streams and AI](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-decoupled-apps-apis-sdks-events-ai/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 7

*Development with AWS Services*

**A developer updates a function's configuration in AWS SAM to add VpcConfig with two private subnets and a security group so the function can query an internal API. The deployment fails, and the error states that the execution role does not have permissions to call CreateNetworkInterface on EC2. Which change resolves the error with the least privilege?** Choose one.

- **a.** Attach the AWSLambdaVPCAccessExecutionRole managed policy to the function's execution role
- **b.** Attach the AWSLambdaBasicExecutionRole managed policy to the function's execution role
- **c.** Attach the AmazonVPCFullAccess managed policy to the function's execution role
- **d.** Add an ec2:CreateNetworkInterface statement to the function's resource-based policy

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. This managed policy grants the EC2 network interface actions (create, describe, delete and assign addresses) that Lambda needs to attach the function to the VPC, plus CloudWatch Logs access.
- **b** ❌ This policy grants only the CloudWatch Logs actions (create log group and stream, put log events); it has no EC2 network-interface actions, so the VPC attachment still fails.
- **c** ❌ It would include the needed actions, but it grants broad VPC management rights the function does not need, so it fails the least-privilege requirement.
- **d** ❌ A resource-based policy says who may invoke or manage the function; it does not give the function's own role permissions to call EC2.

**The concept.** Lambda uses the function's execution role to create and manage the elastic network interfaces of a VPC-attached function.

**Why this is correct.** Attaching a function to a VPC requires its execution role to allow ec2:CreateNetworkInterface, ec2:DescribeNetworkInterfaces, ec2:DeleteNetworkInterface and related actions. The AWS managed policy AWSLambdaVPCAccessExecutionRole contains exactly these plus logging. AWSLambdaBasicExecutionRole covers logging only, a resource-based policy controls who may invoke the function rather than what the function may call, and a full VPC access policy works but is far broader than needed.

**How to reason it out**

1. Read the error: the principal missing the permission is the execution role.
2. Find the policy scoped to Lambda's VPC networking needs.
3. Reject the broader policy because the stem asks for least privilege.

> **Exam tip:** VPC-attached function failing on CreateNetworkInterface: give the execution role AWSLambdaVPCAccessExecutionRole.

</details>

📖 Learn this topic: [DVA-C03 Lambda Development: Configuration, VPC Access, Error Handling and Event Sources](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-develop-code-for-aws-lambda/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 8

*Security*

**A developer is building a mobile app in which users sign up and sign in with an email address and password. After signing in, the app must upload each user's photos directly to an Amazon S3 bucket. The app must not contain long-term AWS credentials, and the team does not want to run a backend for uploads. What should the developer do?** Choose one.

- **a.** Create an IAM user for each app user at sign-up and store that user's access keys in the device keychain
- **b.** Sign users in with an Amazon Cognito user pool and exchange its tokens at a Cognito identity pool for temporary credentials
- **c.** Sign users in with an Amazon Cognito user pool and send its ID token to Amazon S3 in the Authorization header of each upload
- **d.** Sign users in with an Amazon Cognito identity pool alone and store each user's password hash in the identity pool's dataset

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ This puts long-term credentials on devices, which the stem rules out, and IAM users are not meant to represent application end users.
- **b** ✅ The user pool handles sign-up and sign-in and issues JWTs. The identity pool trades those tokens for temporary AWS credentials from an IAM role, which the app uses to call S3 directly.
- **c** ❌ S3 does not accept Cognito JWTs. S3 requests must be signed with AWS credentials (SigV4), so the token must first be exchanged for credentials.
- **d** ❌ An identity pool does not provide a user directory or password sign-in. It federates identities from providers such as a user pool and vends credentials.

**The concept.** A Cognito user pool is a user directory that authenticates users; a Cognito identity pool exchanges an identity token for temporary AWS credentials.

**Why this is correct.** The app needs two things: a place for users to sign up and sign in, and AWS credentials to call S3 without a backend. The user pool provides the first and returns JWTs. AWS services such as S3 only accept SigV4-signed requests, so the identity pool exchanges the user pool token for short-lived credentials from its authenticated role. Sending a JWT straight to S3 fails, and per-user IAM access keys break the no-long-term-credentials requirement.

**How to reason it out**

1. Split the need into authentication (who is the user) and authorization to call AWS APIs.
2. Use a user pool for sign-up and sign-in.
3. Use an identity pool to turn the user pool token into temporary AWS credentials.
4. Reject options that send JWTs to AWS service APIs or embed access keys.

> **Exam tip:** User pool = who you are (JWTs); identity pool = temporary AWS credentials.

</details>

📖 Learn this topic: [DVA-C03 Authentication and Authorization: IAM, Cognito, STS and Signed URLs](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-authentication-authorization-iam-cognito-sts/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 9

*Security*

**A developer's app uses an Amazon Cognito user pool and identity pool. Signed-in users upload images to an Amazon S3 bucket with credentials from the identity pool. The product team now wants visitors who have not signed in to view the images in the catalog/ prefix. The bucket must stay private, and no backend compute may be added. What should the developer do?** Choose one.

- **a.** Serve the images through an Amazon API Gateway API whose Lambda function reads the catalog/ prefix for each request
- **b.** Create one shared guest account in the user pool and embed its password in the app for visitors to sign in with
- **c.** Give the identity pool's authenticated role read access to catalog/ and have visitors call GetId without signing in
- **d.** Turn on guest access in the identity pool and give its unauthenticated role read access to the catalog/ prefix

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ This works, but it adds backend compute, which the stem rules out.
- **b** ❌ A shared password in the app is a credential anyone can extract, and every visitor would get the signed-in role's upload permissions.
- **c** ❌ A GetId call without a login token creates an unauthenticated identity, which only works when guest access is turned on. The authenticated role is never used for it.
- **d** ✅ Guest (unauthenticated) identities receive temporary credentials from the unauthenticated role, so visitors can read catalog/ without signing in while the bucket stays private.

**The concept.** Identity pools can issue credentials to guests through an unauthenticated IAM role, separate from the authenticated role.

**Why this is correct.** The requirement is read-only access for people who have not signed in, with no new compute and a private bucket. An identity pool with guest access turned on gives each visitor an unauthenticated identity and temporary credentials from the unauthenticated role, which can be scoped to s3:GetObject on catalog/. Calling GetId without a login only yields such an identity when guest access is on, and the authenticated role is not involved. A shared user pool account leaks a credential and over-grants, and an API plus Lambda adds compute.

**How to reason it out**

1. Note that visitors have no login token.
2. Recall that identity pools have an unauthenticated role for guests.
3. Scope that role to read the catalog/ prefix only.
4. Reject the option that adds compute and the one that shares a password.

> **Exam tip:** Guests get credentials only from an identity pool's unauthenticated role, and only when guest access is on.

</details>

📖 Learn this topic: [DVA-C03 Authentication and Authorization: IAM, Cognito, STS and Signed URLs](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-authentication-authorization-iam-cognito-sts/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 10

*Security*

**A developer is building an application that stores customer contracts in an Amazon S3 bucket. The security team requires encryption at rest, wants to decide who may use the encryption key through a key policy that it edits itself, and wants every use of the key recorded in AWS CloudTrail. Which default encryption setting should the developer configure on the bucket?** Choose one.

- **a.** SSE-KMS with a customer managed key whose key policy names the application role
- **b.** SSE-C with a key the application generates and sends with each upload request
- **c.** SSE-S3 with S3 managed keys and a bucket policy that names the application role
- **d.** SSE-KMS with the AWS managed key aws/s3 and an IAM policy for the application role

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A customer managed key has a key policy the team owns and edits, and every Encrypt/Decrypt/GenerateDataKey call S3 makes with it is logged in CloudTrail.
- **b** ❌ With SSE-C the application owns the key outside AWS, so there is no key policy and no KMS usage events; it is also blocked by default on new buckets.
- **c** ❌ SSE-S3 encrypts at rest, but S3 owns those keys: there is no key policy to edit and no per-use KMS events in CloudTrail.
- **d** ❌ Use of aws/s3 is logged, but the key policy of an AWS managed key cannot be edited, so the team cannot control access through it.

**The concept.** S3 server-side encryption options differ in who controls the key: SSE-S3 (S3 owns it), SSE-KMS with an AWS managed key (AWS owns the policy), SSE-KMS with a customer managed key (you own the policy), SSE-C (you supply the key on each request).

**Why this is correct.** Two requirements decide it: a key policy the team can edit and an audit trail of each key use. Only a customer managed KMS key gives both. SSE-S3 has no customer-visible key at all. The AWS managed key aws/s3 is logged in CloudTrail, but its key policy is fixed by AWS. SSE-C keys live outside AWS, so neither KMS policies nor KMS logs apply.

**How to reason it out**

1. List what each option lets you control: the key, its policy, its audit trail.
2. An editable key policy rules out SSE-S3 and AWS managed keys.
3. Per-use audit in CloudTrail rules out SSE-C.
4. A customer managed key with SSE-KMS meets every requirement.

> **Exam tip:** Need your own key policy plus a CloudTrail record of every key use: SSE-KMS with a customer managed key.

</details>

📖 Learn this topic: [DVA-C03 Encryption and Sensitive Data: KMS, S3 Encryption, Certificates and Secrets](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-encryption-kms-certificates-secrets/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 11

*Security*

**A developer adds a feature that calls Anthropic Claude Sonnet 4.6 through the Amazon Bedrock Converse API for the first time in a new AWS account. The application's IAM role allows bedrock:InvokeModel and the required AWS Marketplace actions, yet every call returns AccessDeniedException. Models from other providers work from the same role. What should the developer do?** Choose one.

- **a.** Submit the Anthropic first-time use case details for the account
- **b.** Request a service quota increase for the model's on-demand tokens
- **c.** Create a VPC interface endpoint for the Bedrock runtime service
- **d.** Purchase Provisioned Throughput for the model in this account

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Anthropic models earlier than Claude Opus 4.7, such as Claude Sonnet 4.6, need a one-time use case submission per account (or once at the organization's management account) before they can be invoked. Until it is accepted, calls return AccessDeniedException even when IAM allows them.
- **b** ❌ Quota limits produce throttling errors, not AccessDeniedException, and other models work from the same role, so capacity is not the problem.
- **c** ❌ An endpoint changes the network path. The calls already reach Bedrock and are refused for access reasons, so a new path does not help.
- **d** ❌ Provisioned Throughput buys dedicated capacity. On-demand invocation does not need it, and it does not satisfy the provider's first-use requirement.

**The concept.** Most Bedrock serverless models are enabled on first invocation, but some providers add prerequisites before the first call succeeds.

**Why this is correct.** Access to most Bedrock models starts automatically on the first invocation when the caller has the AWS Marketplace permissions. Anthropic models earlier than Claude Opus 4.7 add one more prerequisite: the first-time use case form, submitted once per account or at the organization's management account. Because other providers' models work from the same role, IAM and networking are fine; the missing piece is specific to the Anthropic provider. Quotas and Provisioned Throughput are about capacity, not access.

**How to reason it out**

1. Note that the error is AccessDeniedException, which points to access, not capacity.
2. Note that only one provider's models fail from the same role.
3. Recall that Anthropic models earlier than Claude Opus 4.7 require a first-time use case submission.
4. Submit the use case details, then retry the call.

> **Exam tip:** AccessDenied on an Anthropic model while other models work: submit the first-time use case details.

</details>

📖 Learn this topic: [DVA-C03 AI Service Security: Bedrock Access, Guardrails, Agents and Logs](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-ai-service-security-guardrails-agents/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 12

*Security*

**A developer's GitHub Actions workflow deploys an application to AWS. The workflow authenticates with an IAM user's access key that is stored as a repository secret. A security review requires the team to remove every long-term AWS credential from the CI system while the workflow keeps deploying. What should the developer do?** Choose one.

- **a.** Store the IAM user's access key in AWS Secrets Manager and have the workflow read it at the start of each run
- **b.** Keep the IAM user's access key in the repository secret and rotate the key each day with a scheduled AWS Lambda function
- **c.** Create an IAM OIDC provider for GitHub and have the workflow assume a deploy role with web identity federation
- **d.** Create an IAM SAML identity provider for GitHub and have the workflow assume a deployment role with AssumeRoleWithSAML

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The workflow still needs credentials to read the secret, and the access key it retrieves is still a long-term credential.
- **b** ❌ Frequent rotation shortens exposure but the stored key is still a long-term credential, which the review forbids.
- **c** ✅ GitHub issues the workflow a signed OIDC token. The workflow exchanges it for temporary credentials with AssumeRoleWithWebIdentity, so no access key is stored anywhere.
- **d** ❌ GitHub Actions issues OIDC tokens to workflows, not SAML assertions, so there is no SAML response for the workflow to present.

**The concept.** External workloads that can present an OIDC token can obtain temporary AWS credentials through web identity federation.

**Why this is correct.** The requirement is no long-term credentials in CI. GitHub Actions can request an OIDC token for each job. With an IAM OIDC identity provider for token.actions.githubusercontent.com and a role that trusts it, the workflow calls AssumeRoleWithWebIdentity (for example through the aws-actions/configure-aws-credentials action) and receives short-lived credentials. Moving or rotating the access key keeps a long-term credential, and GitHub does not issue SAML assertions to workflows.

**How to reason it out**

1. Identify that the requirement is to eliminate long-term keys, not to protect them better.
2. Recall that GitHub Actions can issue an OIDC token to each job.
3. Trust that token with an IAM OIDC identity provider and a role.
4. Use AssumeRoleWithWebIdentity to get temporary credentials.

> **Exam tip:** CI systems that issue OIDC tokens should assume a role with web identity federation instead of storing access keys.

</details>

📖 Learn this topic: [DVA-C03 Authentication and Authorization: IAM, Cognito, STS and Signed URLs](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-authentication-authorization-iam-cognito-sts/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 13

*Testing and Deployment*

**A developer adds a CodeBuild project that builds a container image and pushes it to an Amazon ECR private repository in the same account. The docker build step succeeds, but the docker push step fails with the message "no basic auth credentials". The build role already has the ECR push permissions. What should the developer add to the buildspec?** Choose one.

- **a.** Set privileged mode on the build project so Docker can reach the registry
- **b.** Add the repository URI to the env variables section of the buildspec file
- **c.** Run aws ecr get-login-password and pipe it to docker login for the registry
- **d.** Run aws ecr describe-repositories to warm the registry session before pushing

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Privileged mode lets the build container run the Docker daemon. The image already built, so the daemon works; the push fails because Docker holds no credentials for ECR.
- **b** ❌ Storing the URI in a variable only changes how the tag is written. It gives Docker no credential, so the push still has no auth.
- **c** ✅ Docker needs a registry credential before it can push. get-login-password returns an ECR authorization token that docker login stores for the registry URI, which is exactly what the error says is missing.
- **d** ❌ describe-repositories is an ordinary API call made with the role's AWS credentials. It does not configure Docker, which keeps its own credential store.

**The concept.** Docker clients authenticate to an ECR registry with a short-lived authorization token, not with IAM credentials directly.

**Why this is correct.** The Docker CLI cannot sign requests with AWS credentials, so ECR issues an authorization token through GetAuthorizationToken. The usual command is aws ecr get-login-password piped to docker login --username AWS --password-stdin <account>.dkr.ecr.<region>.amazonaws.com, run in the pre_build phase. The token lasts 12 hours. Privileged mode is about running Docker at all, and IAM API calls do not populate Docker's credential store.

**How to reason it out**

1. Read the error: "no basic auth credentials" means Docker has no login for the registry.
2. Note the build succeeded, so the Docker daemon and privileged mode are fine.
3. Recall that ECR issues a Docker password through get-login-password.
4. Log Docker in to the registry URI before the push step.

> **Exam tip:** Docker talks to ECR only after docker login with the token from aws ecr get-login-password.

</details>

📖 Learn this topic: [DVA-C03 Deployment Artifacts: Dependencies, ECR Images, AppConfig and API Gateway Stages](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-deployment-artifacts-ecr-appconfig/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 14

*Testing and Deployment*

**A deployment role pushes images to one ECR repository. Its policy allows ecr:BatchCheckLayerAvailability, ecr:InitiateLayerUpload, ecr:UploadLayerPart, ecr:CompleteLayerUpload and ecr:PutImage on the repository's ARN. When the pipeline runs aws ecr get-login-password, the call fails with AccessDeniedException. The team wants to keep the push actions limited to that repository. Which policy change fixes the login?** Choose one.

- **a.** Allow ecr:GetAuthorizationToken with the resource set to the repository ARN
- **b.** Allow sts:GetServiceBearerToken with the resource set to "*"
- **c.** Allow ecr:BatchGetImage and ecr:GetDownloadUrlForLayer on the repository ARN
- **d.** Allow ecr:GetAuthorizationToken in a separate statement with the resource "*"

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ This is the tempting near-twin. The action is not tied to a repository, so a statement scoped to a repository ARN never matches and the login is still denied.
- **b** ❌ GetServiceBearerToken is what AWS CodeArtifact logins need. ECR's Docker login uses ecr:GetAuthorizationToken instead.
- **c** ❌ These are pull actions. They let an authenticated client download layers but do not let it obtain the registry token that login needs.
- **d** ✅ GetAuthorizationToken is a registry-level action that does not support resource-level permissions, so it must be granted on "*". The push actions can stay scoped to the repository ARN.

**The concept.** ecr:GetAuthorizationToken retrieves a registry-wide token and cannot be scoped to a repository.

**Why this is correct.** get-login-password calls GetAuthorizationToken, which returns a token for the whole registry, so IAM evaluates it against Resource "*". A statement limited to a repository ARN does not match. The layer upload and PutImage actions are repository-level and can stay scoped to one ARN, which keeps least privilege. sts:GetServiceBearerToken belongs to CodeArtifact, and pull actions do not help a login.

**How to reason it out**

1. Identify the failing call: get-login-password uses ecr:GetAuthorizationToken.
2. Note the policy has no statement for that action.
3. Recall that the action is registry-level and only matches Resource "*".
4. Grant it on "*" while keeping the push actions scoped to the repository.

> **Exam tip:** Scope ECR push/pull actions to the repository; grant ecr:GetAuthorizationToken on "*".

</details>

📖 Learn this topic: [DVA-C03 Deployment Artifacts: Dependencies, ECR Images, AppConfig and API Gateway Stages](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-deployment-artifacts-ecr-appconfig/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 15

*Testing and Deployment*

**A developer maintains an AWS CDK application written in TypeScript. The team wants a Jest test that fails the build if the order-processing Lambda function is ever synthesized with a runtime other than Node.js 22 or with less than 1,024 MB of memory. The test must run in seconds on every commit without deploying anything. What should the developer do?** Choose one.

- **a.** Run cdk diff against the deployed stack and fail the build whenever the diff is not empty
- **b.** Run cfn-lint against the synthesized template in the cdk.out directory before merging
- **c.** Deploy the stack to a test account and check the function with GetFunctionConfiguration
- **d.** Synthesize the stack with Template.fromStack and check the function with hasResourceProperties

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ cdk diff reports any change against a deployed stack, so every legitimate change fails the build, and it needs a deployed stack to compare with.
- **b** ❌ cfn-lint checks that the template is valid against the resource schemas. It does not know the team's rule about the runtime or memory size.
- **c** ❌ This checks the real function, but it needs a deployment on every commit, which the team ruled out and which takes minutes rather than seconds.
- **d** ✅ The assertions module synthesizes the stack in memory and checks the generated CloudFormation resource properties, so the test runs locally in seconds with no deployment.

**The concept.** AWS CDK unit tests use the assertions module to check the synthesized template.

**Why this is correct.** The aws-cdk-lib/assertions module turns a stack into a Template object (Template.fromStack) and lets a test assert on resources and their properties, for example hasResourceProperties('AWS::Lambda::Function', { Runtime: 'nodejs22.x' }). Synthesis happens in memory, so the test is fast and needs no AWS account. Deploying and querying the function tests the same thing far more slowly, cdk diff flags every change, and cfn-lint validates schema correctness rather than team-specific expectations.

**How to reason it out**

1. Note the constraints: runs on every commit, in seconds, without a deployment.
2. Recall that CDK tests synthesize the stack into a CloudFormation template in memory.
3. Use Template.fromStack and hasResourceProperties to assert the runtime and memory.
4. Reject approaches that need a deployed stack or that cannot express the team's rule.

> **Exam tip:** CDK unit test = Template.fromStack + assertions on the synthesized resources; no deployment needed.

</details>

📖 Learn this topic: [DVA-C03 Application Testing: SAM, CDK, Mocks, Test Events and Environments](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-application-testing-sam-cdk-mocks-environments/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 16

*Testing and Deployment*

**A developer is moving a Python inference function to AWS Lambda. Its libraries and model files total 1.8 GB unzipped. The team wants the code and all dependencies in one versioned deployment artifact, without adding code that fetches dependencies when the function starts. How should the developer package the function?** Choose one.

- **a.** Upload the .zip deployment package through Amazon S3
- **b.** Mount the libraries from an Amazon EFS file system access point
- **c.** Split the libraries across five separate Lambda layers
- **d.** Package the function as a container image in Amazon ECR

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Uploading through S3 avoids the 50 MB direct-upload limit, but the unzipped contents are still capped at 250 MB, far below 1.8 GB.
- **b** ❌ EFS could hold the files, but they would live outside the deployment artifact and be versioned separately, which breaks the one-artifact requirement.
- **c** ❌ The 250 MB unzipped limit covers the function and all its layers together, so five layers cannot hold 1.8 GB.
- **d** ✅ A Lambda container image can be up to 10 GB uncompressed, so 1.8 GB of code and libraries fits in one versioned artifact with no runtime downloads.

**The concept.** Lambda offers two package types with very different size limits: .zip archives and container images.

**Why this is correct.** A .zip deployment package is limited to 50 MB zipped for direct upload and 250 MB unzipped including layers; uploading through Amazon S3 only lifts the first limit. A container image stored in Amazon ECR can be up to 10 GB uncompressed, so large ML dependencies fit in one artifact that is built, tagged and deployed as a unit. EFS can hold large files but splits the dependencies from the versioned package.

**How to reason it out**

1. Compare the 1.8 GB unzipped size with the 250 MB .zip limit, which includes layers.
2. Note that S3 upload changes only the upload limit, not the unzipped limit.
3. Recall that container images can be up to 10 GB.
4. Choose a container image so code and dependencies ship as one artifact.

> **Exam tip:** Over 250 MB unzipped (layers included): package the function as a container image.

</details>

📖 Learn this topic: [DVA-C03 CI/CD: CodePipeline, CodeDeploy, ECS/EKS Deployments, Strategies and Rollback](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-cicd-codepipeline-codedeploy-deployment-strategies/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 17

*Troubleshooting and Optimization*

**A developer's AWS Lambda function processes uploaded invoices and calls a third-party tax API that sometimes takes 5–8 seconds to respond. Some uploads are never processed. For those requests, the function's CloudWatch Logs show `Task timed out after 3.00 seconds`, and the REPORT lines show Max Memory Used well below the configured memory. What should the developer change first?** Choose one.

- **a.** Raise the function's reserved concurrency for the busiest hours
- **b.** Raise the function's memory to the next larger configured size
- **c.** Raise the function's timeout above the API's slowest response time
- **d.** Raise the retry attempts in the function's asynchronous invoke config

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Reserved concurrency controls how many copies run at once. Each copy would still time out after 3 seconds.
- **b** ❌ More memory adds CPU, which helps compute-bound code. Here the function is waiting on a network call, and memory use is already low.
- **c** ✅ The log says the invocation hit its 3-second timeout while waiting on an API that can take 8 seconds. A longer timeout lets those calls finish.
- **d** ❌ A retry gets the same 3-second limit and the same slow API, so it would time out again.

**The concept.** Lambda logs show which limit an invocation hit, and the fix should match that limit.

**Why this is correct.** 'Task timed out after 3.00 seconds' means the invocation reached the function's configured timeout. The dependency can take up to 8 seconds, so the timeout must be longer than that. Memory is not the problem, because Max Memory Used is low and the time is spent waiting on I/O. Concurrency and retries change how many invocations run or how often they run, but every one of them would still stop at 3 seconds.

**How to reason it out**

1. Read the error line: it names the timeout and its value.
2. Compare the timeout with the dependency's worst-case latency.
3. Check REPORT Max Memory Used to rule out memory pressure.
4. Raise the timeout (and consider a client-side timeout on the API call).

> **Exam tip:** 'Task timed out after N seconds' points at the function timeout, not memory or concurrency.

</details>

📖 Learn this topic: [DVA-C03 Root Cause Analysis: Lambda and API Errors, Logs Insights, X-Ray, Deployment Logs and AI Troubleshooting](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-root-cause-analysis-logs-metrics-traces/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 18

*Troubleshooting and Optimization*

**A Python Lambda function that resizes images fails on some large files. The log stream for a failed invocation ends with `Runtime exited with error: signal: killed` and `Runtime.ExitError`, and its REPORT line shows `Duration: 4120.55 ms Memory Size: 512 MB`. Smaller images finish in under 2 seconds, and the function timeout is 60 seconds. What is the most likely root cause?** Choose one.

- **a.** The function lost S3 read access while it processed the larger images
- **b.** The function was throttled while it processed the larger images
- **c.** The function ran out of memory while it processed the larger images
- **d.** The function hit its timeout while it processed the larger images

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A permission problem would show an AccessDenied exception from the SDK call, not the runtime process being killed.
- **b** ❌ A throttled invocation never starts, so it writes no log stream or REPORT line. This one ran and was then killed.
- **c** ✅ The runtime process being killed partway through, with no timeout message and only on the largest inputs, is the usual sign that the process hit its memory limit.
- **d** ❌ A timeout logs 'Task timed out after N seconds'. These invocations stopped well before the 60-second limit.

**The concept.** The REPORT line's memory fields, together with how the runtime exits, separate memory failures from timeouts and code errors.

**Why this is correct.** When a function uses all of its configured memory, the runtime process is killed and Lambda reports an error such as Runtime.ExitError (newer runtimes may report Runtime.OutOfMemory). Here the invocation stopped after about 4 seconds, far below the 60-second timeout, and only for large images, which points at memory use that grows with input size. The REPORT line's Max Memory Used field, when it is present, usually equals Memory Size in this case. A timeout writes a different message, a throttled request never runs, and an IAM problem raises an AccessDenied exception from the SDK. The fix is to raise the memory setting or to stream the image instead of loading it all into memory.

**How to reason it out**

1. Find the last lines of the failed invocation's log stream.
2. Note that the runtime was killed by a signal rather than raising an exception from the code.
3. Rule out a timeout: no 'Task timed out' message and a run time far below the limit.
4. Conclude the process hit its memory limit (Max Memory Used would equal Memory Size), then raise memory or reduce memory use.

> **Exam tip:** 'signal: killed' with Runtime.ExitError (or Runtime.OutOfMemory), well before the timeout, means the function ran out of memory.

</details>

📖 Learn this topic: [DVA-C03 Root Cause Analysis: Lambda and API Errors, Logs Insights, X-Ray, Deployment Logs and AI Troubleshooting](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-root-cause-analysis-logs-metrics-traces/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 19

*Troubleshooting and Optimization*

**A developer maintains a Python AWS Lambda function that logs with the standard logging library. The logs reach Amazon CloudWatch Logs as plain text. The team wants every application log entry recorded as a JSON object with its level and request ID, and wants DEBUG entries dropped in production. The team cannot change the function code. What should the developer configure?** Choose one.

- **a.** Add a LOG_LEVEL environment variable set to INFO on the function
- **b.** Set the log format to JSON and the application log level to INFO
- **c.** Set the log format to JSON and the system log level to INFO
- **d.** Add a subscription filter that excludes DEBUG entries from the log group

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A custom environment variable has no effect unless the code reads it, and the code cannot change. Lambda's own filtering is set through the logging configuration.
- **b** ✅ With the JSON log format Lambda wraps each standard-library log entry in a JSON object with timestamp, level, message and requestId, and the application log level filters out DEBUG entries without a code change.
- **c** ❌ The system log level filters only the platform logs that Lambda itself writes, such as START and REPORT. DEBUG entries from the function code would still be sent.
- **d** ❌ A subscription filter forwards matching events to another destination. It does not stop events from being stored in the log group.

**The concept.** Lambda advanced logging controls set the log format and filter log levels outside the function code.

**Why this is correct.** For supported runtimes and their built-in logging methods (such as Python's logging library), switching the function's log format to JSON makes Lambda emit each application log entry as a JSON object with timestamp, level, message and requestId. With JSON format, the application log level filters entries from the code and the system log level filters Lambda's own platform events. Setting the application log level to INFO drops DEBUG entries without touching the code.

**How to reason it out**

1. Note that the code cannot change, so the fix must be function configuration.
2. Recall that JSON log format structures standard-library log entries automatically.
3. Separate application logs (from code) from system logs (from Lambda).
4. Filter the code's DEBUG entries with the application log level.

> **Exam tip:** Lambda JSON log format + application log level = structured, filtered logs without code changes.

</details>

📖 Learn this topic: [DVA-C03 Logging, Monitoring and Observability: CloudWatch, EMF, Alarms, X-Ray and Health Checks](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-logging-monitoring-observability-xray-cloudwatch/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

## Question 20

*Troubleshooting and Optimization*

**A developer runs a Python 3.13 function behind Amazon API Gateway. Its initialization code imports large libraries and takes about 4 seconds, so the first requests after a scale-out are slow. Traffic is spiky and hard to predict. The team wants faster startups but does not want to pay to keep execution environments initialized when there is no traffic. What should the developer do?** Choose one.

- **a.** Set reserved concurrency on the function equal to its peak concurrent executions
- **b.** Increase the function timeout so slow first requests are allowed to finish
- **c.** Configure provisioned concurrency on an alias that points to the function's published version
- **d.** Turn on SnapStart for the function and invoke a published version through an alias

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Reserved concurrency only guarantees and caps how many environments the function may use; it does not initialize any of them in advance.
- **b** ❌ A longer timeout lets slow requests complete but does nothing to shorten the 4-second initialization that users wait for.
- **c** ❌ Provisioned concurrency would remove the cold starts, but it bills for the configured environments all the time, which the team does not want.
- **d** ✅ SnapStart initializes the function once when a version is published and resumes new environments from a cached snapshot, so startups get faster without keeping environments running.

**The concept.** Two Lambda features target cold starts: SnapStart and provisioned concurrency.

**Why this is correct.** SnapStart (Java, Python 3.12 and later, .NET 8 and later) runs the initialization code when a version is published, snapshots the initialized environment, and resumes new environments from that snapshot. It works only on published versions and aliases that point to them, not on $LATEST. Provisioned concurrency also removes cold starts, but it keeps a fixed number of environments initialized and billed, which conflicts with the cost constraint for spiky traffic. (For Python and .NET, SnapStart adds snapshot caching and restore charges, but nothing is billed for idle pre-initialized environments.) Reserved concurrency and timeouts do not change initialization time.

**How to reason it out**

1. Identify the problem as initialization latency during scale-out.
2. Note the constraint: no paying for idle initialized environments.
3. Recall that SnapStart restores from a snapshot taken at publish time, on published versions only.
4. Choose SnapStart over provisioned concurrency because of the cost constraint.

> **Exam tip:** Cold starts with unpredictable traffic and no idle spend: SnapStart on a published version; strict always-warm latency: provisioned concurrency.

</details>

📖 Learn this topic: [DVA-C03 Optimization: Lambda Concurrency, Memory, Messaging, Caching and Bottlenecks](https://www.savemycert.com/revision/aws-developer-associate-dva-c03/dva-c03-optimize-lambda-concurrency-caching-messaging/?utm_source=github&utm_medium=readme&utm_campaign=dva-c03-study-guide)

---

[← Back to the DVA-C03 study guide](README.md)
