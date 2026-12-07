[← AWS exams](../README.md) · [All exams](../../README.md)

# AWS DVA-C03: Developer – Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/aws/dva-c03>)

## <a id="q-3e1689fd"></a>Question 1 · ID 3e1689fd

*Domain: Development with AWS Services*

A company sends inventory updates to an Amazon SQS FIFO queue that invokes an AWS Lambda function. All producers use the same message group ID. The event source mapping has MaximumConcurrency set to 50, but only one function instance processes messages at a time, and a backlog builds. Different warehouses can be processed independently, but updates for one warehouse must stay in order. Which solution will meet these requirements?

- **A.** Assign a unique message deduplication ID to every message so that Lambda can process the messages in parallel.
- **B.** Set the message group ID to the warehouse ID so that different warehouses can be processed concurrently.
- **C.** Raise the function's reserved concurrency to 50 so that Lambda can scale beyond one instance for the FIFO queue.
- **D.** Increase the mapping's MaximumConcurrency to 1,000 so that Lambda runs more instances against the single message group.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A message deduplication ID is used to identify duplicate messages within the 5-minute deduplication interval. It doesn't create separate ordered groups, so concurrency stays limited by the single message group ID. References: <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fifo-queue-message-identifiers.html> and <https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html>
- **B.** For FIFO queues, concurrent invocations are capped by the number of message group IDs or by the maximum concurrency setting, whichever is lower. Amazon SQS delivers messages that share a message group ID in order, so separate group IDs allow parallel processing while ordering is kept within each group. References: <https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html> and <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/using-messagegroupid-property.html> and <https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html>
- **C.** Reserved concurrency sets the function-wide maximum and minimum concurrency. For FIFO queues, concurrent invocations are still capped by the number of message group IDs. References: <https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html> and <https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html>
- **D.** For FIFO queues, concurrency is capped by the lower of the number of message group IDs and the maximum concurrency setting, so a single group still limits processing. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDVA-C03%203e1689fd%5D%20A%20company%20sends%20inventory%20updates%20to%20an%20Amazon%20SQS%20FIFO%20queu&exam=DVA-C03&question=3e1689fd>)

</details>

## <a id="q-6f44abb0"></a>Question 2 · ID 6f44abb0

*Domain: Development with AWS Services*

A developer configured 50 units of provisioned concurrency on a Lambda function's prod alias. Clients invoke prod, peak concurrency never exceeds 30, and CloudWatch shows no spillover invocations. Logs still show an occasional initialization delay, usually right after an invocation that ended with an unhandled exception. A team lead asks whether the setup is misconfigured and how the team should treat these delays. What is the MOST accurate explanation?

- **A.** The alias is misconfigured; qualified alias calls bypass provisioned concurrency, so clients need the unqualified ARN.
- **B.** The function needs reserved concurrency of 50; without it, Lambda cannot keep provisioned environments initialized.
- **C.** The function should also enable SnapStart; provisioned concurrency only covers the first start of every environment.
- **D.** The setup is correct; Lambda can reset environments after failures, so provisioned concurrency reduces but does not remove cold starts.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Provisioned concurrency is applied to a version or alias, and callers must invoke that version or alias. An unqualified ARN invokes <span>$</span>LATEST, which has no provisioned concurrency. References: <https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html> and <https://docs.aws.amazon.com/lambda/latest/dg/configuration-versions.html>
- **B.** Provisioned concurrency does not require reserved concurrency. A function with only provisioned concurrency keeps its allocation and uses unreserved concurrency for overflow. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html>
- **C.** SnapStart and provisioned concurrency cannot be used on the same function version. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html>
- **D.** Lambda still recycles provisioned environments in the background, for example after an invocation failure, while keeping the configured count ready. Even with provisioned concurrency, a cold start delay can occur when Lambda resets an environment. References: <https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html> and <https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDVA-C03%206f44abb0%5D%20A%20developer%20configured%2050%20units%20of%20provisioned%20concurrency%20o&exam=DVA-C03&question=6f44abb0>)

</details>

## <a id="q-910431f7"></a>Question 3 · ID 910431f7

*Domain: Development with AWS Services*

A company runs a web application on Amazon EC2 instances in an Auto Scaling group behind an Application Load Balancer. The application keeps each shopping cart in the memory of the instance that serves the user, and stickiness is enabled on the target group. When the group scales in or replaces an unhealthy instance, the users on that instance lose their carts. A developer must make every cart available from any instance. Which solution will meet these requirements?

- **A.** Increase the target group's deregistration delay so that an instance finishes in-flight requests first
- **B.** Store each cart in a shared Valkey cache that all instances use, keyed by session ID, with a TTL
- **C.** Increase the target group's stickiness duration to 7 days so that users stay on the same instance longer
- **D.** Save each cart to a file on the instance's root volume so that the cart survives an application restart

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Deregistration delay lets in-flight requests complete, but the carts still live only in the memory of the instance that is removed, so later requests on other instances cannot find them. References: <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html#sticky-sessions> and <https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-asp-net-web-forms/ha-scaling.html>
- **B.** A shared backing store such as an Amazon ElastiCache for Valkey cache decouples session state from individual instances, so any instance can load a cart by session ID. A TTL makes abandoned carts expire instead of filling the cache. References: <https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-asp-net-web-forms/ha-scaling.html>, <https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html>, and <https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/elasticache-use-cases.html>
- **C.** Stickiness only routes a user back to the same target. When that instance fails or is removed, the load balancer picks a new target and the in-memory cart is lost. References: <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html#sticky-sessions> and <https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-asp-net-web-forms/ha-scaling.html>
- **D.** A local file is still tied to one instance. When Auto Scaling terminates or replaces the instance, the other instances have no access to that file, so the cart state is not shared. References: <https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-asp-net-web-forms/ha-scaling.html> and <https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/elasticache-use-cases.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDVA-C03%20910431f7%5D%20A%20company%20runs%20a%20web%20application%20on%20Amazon%20EC2%20instances%20in%20&exam=DVA-C03&question=910431f7>)

</details>

## <a id="q-daa78506"></a>Question 4 · ID daa78506

*Domain: Troubleshooting and Optimization*

A checkout service on Amazon ECS calls an internal recommendations service, and both services are instrumented with the AWS X-Ray SDK. Users report slow checkouts, yet the recommendations node in the CloudWatch X-Ray trace map shows an average response time of 40 ms. The developer wants to see the checkout service's own measurement of its calls to recommendations, including the time those requests spent traveling between the two services. Which trace map element shows this view MOST directly?

- **A.** The edge between the two nodes, since it uses the checkout service's client subsegments
- **B.** The client node at the left of the map, since it records the round trip of every downstream call
- **C.** The recommendations node, since its timing comes from the checkout service's client subsegments
- **D.** The checkout node, since its response time records only the time spent waiting on recommendations

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Choosing an edge between two nodes shows the requests that traveled that connection. When an instrumented service calls another instrumented service, each node uses timing from that service's own segment, while the edge uses the upstream service's subsegment, which records the round trip latency, including time the request spent traveling between the two services. References: <https://docs.aws.amazon.com/xray/latest/devguide/xray-console-servicemap.html> and <https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html>
- **B.** Upstream client nodes represent the origins of the requests that reach the services on the trace map. The round trip of a downstream call is recorded by the calling service's subsegment, and the edge between the caller and the downstream node uses that subsegment. References: <https://docs.aws.amazon.com/xray/latest/devguide/xray-console-servicemap.html> and <https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html>
- **C.** Because the recommendations service is instrumented, the segment it sends replaces the inferred segment, and the node always uses information from the service's own segment when it is available. That segment records when the downstream service started and ended its own work, not the caller's round trip. Reference: <https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html>
- **D.** The checkout node uses the checkout service's own segment, which records the work done for the whole request, from start to end time, with an array of subsegments for its downstream calls. It does not isolate the calls to recommendations; the edge carries the checkout service's subsegment for that connection. References: <https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html> and <https://docs.aws.amazon.com/xray/latest/devguide/xray-api-segmentdocuments.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDVA-C03%20daa78506%5D%20A%20checkout%20service%20on%20Amazon%20ECS%20calls%20an%20internal%20recommend&exam=DVA-C03&question=daa78506>)

</details>

## <a id="q-6b4606fd"></a>Question 5 · ID 6b4606fd

*Domain: Testing and Deployment*

A developer's build phase starts a local test database container, runs integration tests, and then stops the container and copies diagnostic logs to Amazon S3 with the aws s3 cp command. When a test fails, the stop and copy commands are skipped, which leaves the container running and loses the logs needed for troubleshooting. The build must still fail when a test fails. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Split the integration test command into several commands so that a failed test skips only itself.
- **B.** Move the stop and copy commands into the pre\_build phase's finally block so that they run regardless of the test results.
- **C.** Move the stop and copy commands into the build phase's finally block, and keep the test command in the commands block.
- **D.** Append \|\| true to the test command so that the stop and copy commands always run after the integration tests finish.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** When a command in the commands block fails, CodeBuild skips the remaining commands in that block and then runs any finally commands. Splitting the test command does not let later cleanup commands run. Reference: <https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html>
- **B.** CodeBuild runs pre\_build commands before the build, so that finally block would stop the container and copy the logs before the integration tests start. Reference: <https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html>
- **C.** Commands in a finally block run after the commands block even if a command in the commands block fails, and the phase succeeds only when all commands in both blocks succeed, so a failed test still fails the build. The aws s3 cp command copies a local file to S3. References: <https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html> and <https://docs.aws.amazon.com/cli/latest/reference/s3/cp.html>
- **D.** A phase fails only when a command in it fails, and a test command that ends with \|\| true reports success. A test report could still show FAILED test cases, but the build would no longer fail, which the requirements forbid. References: <https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html> and <https://docs.aws.amazon.com/codebuild/latest/userguide/test-report.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDVA-C03%206b4606fd%5D%20A%20developer's%20build%20phase%20starts%20a%20local%20test%20database%20conta&exam=DVA-C03&question=6b4606fd>)

</details>

## <a id="q-56f2b4ef"></a>Question 6 · ID 56f2b4ef

*Domain: Testing and Deployment*

A developer manages an application that AWS CodeDeploy deploys to Amazon EC2 instances in a single deployment group. Automatic rollback is not configured for the deployment group. Yesterday, revision 24 was deployed successfully. Today, revision 25 also completed successfully, but users report that a new feature in revision 25 corrupts their session data. The developer must return the instances to revision 24 as quickly as possible without replacing the instances. Which action will meet these requirements with the LEAST operational overhead?

- **A.** Remove the instances from the deployment group so that CodeDeploy uninstalls revision 25 from each instance.
- **B.** Turn on the roll back when a deployment fails setting for the deployment group to revert revision 25.
- **C.** Create a new CodeDeploy deployment to the same deployment group that specifies revision 24 as the application revision.
- **D.** Run the AWS CloudFormation rollback-stack command on the stack that created the deployment group and the application's EC2 instances.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Removing an instance from a deployment group does not uninstall anything that is already installed on the instance. The instance keeps running revision 25 until another revision is deployed to it. Reference: <https://docs.aws.amazon.com/codedeploy/latest/userguide/deployments-rollback-and-redeploy.html>
- **B.** This setting rolls back a deployment only when that deployment fails, by redeploying the last known good revision. Revision 25 completed successfully, so turning the setting on now does not start any rollback; a manual rollback is a new deployment of revision 24. References: <https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-groups-configure-advanced-options.html> and <https://docs.aws.amazon.com/codedeploy/latest/userguide/deployments-rollback-and-redeploy.html>
- **C.** A manual rollback in CodeDeploy is a new deployment of any previously deployed revision to the deployment group. Redeploying revision 24 replaces revision 25 on the existing instances, and the redeployment receives its own deployment ID. Reference: <https://docs.aws.amazon.com/codedeploy/latest/userguide/deployments-rollback-and-redeploy.html>
- **D.** RollbackStack works only on a stack in the CREATE\_FAILED or UPDATE\_FAILED state. The stack is not in a failed state, and the application revision on the instances is managed by CodeDeploy deployments rather than by the stack. References: <https://docs.aws.amazon.com/AWSCloudFormation/latest/APIReference/API_RollbackStack.html> and <https://docs.aws.amazon.com/codedeploy/latest/userguide/deployments-rollback-and-redeploy.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDVA-C03%2056f2b4ef%5D%20A%20developer%20manages%20an%20application%20that%20AWS%20CodeDeploy%20deplo&exam=DVA-C03&question=56f2b4ef>)

</details>

## <a id="q-a81c27b6"></a>Question 7 · ID a81c27b6

*Domain: Security*

A banking app's API validates Amazon Cognito access tokens offline with a cached JWKS, checking the signature, exp, iss, client\_id, and token\_use claims. Access tokens last 60 minutes and include the aws.cognito.signin.user.admin scope. When a user reports a stolen phone, support calls AdminUserGlobalSignOut, but the API keeps accepting that user's access token until it expires. The funds-transfer route must reject signed-out users immediately. Which solution will meet these requirements?

- **A.** Refresh the cached JWKS before each funds-transfer request so the API picks up the revocation.
- **B.** Lower the access token lifetime to 5 minutes in the app client, and keep validating tokens offline with the cached JWKS on each request.
- **C.** For the funds-transfer route, also call the Cognito GetUser API with the access token, and deny the request if Cognito rejects it.
- **D.** Check the origin\_jti claim offline on each funds-transfer request to detect revoked tokens.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Sign-out does not change the user pool signing keys, so a fresh JWKS still validates the revoked token. Revocation is enforced by Cognito APIs, not by the JWKS. References: <https://docs.aws.amazon.com/cognito/latest/developerguide/token-revocation.html> and <https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html>
- **B.** Short lifetimes reduce exposure, but a revoked token would still be accepted for up to 5 minutes. That fails the requirement to reject signed-out users immediately. References: <https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html> and <https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html>
- **C.** A revoked token still passes JWT libraries that check only the signature and expiration, but Cognito rejects revoked tokens on its token-authorized APIs. Calling GetUser with the user's access token surfaces the revocation for this sensitive route. References: <https://docs.aws.amazon.com/cognito/latest/developerguide/token-revocation.html> and <https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_AdminUserGlobalSignOut.html>
- **D.** The origin\_jti claim is a revocation identifier tied to the refresh token, but the token's contents do not change when Cognito revokes it. An offline claim check cannot tell that the user was signed out. References: <https://docs.aws.amazon.com/cognito/latest/developerguide/token-revocation.html> and <https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDVA-C03%20a81c27b6%5D%20A%20banking%20app's%20API%20validates%20Amazon%20Cognito%20access%20tokens%20o&exam=DVA-C03&question=a81c27b6>)

</details>

## <a id="q-304c9713"></a>Question 8 · ID 304c9713

*Domain: Security*

A developer runs an application on Amazon ECS tasks in private subnets in us-west-2. The subnets have no NAT gateway or internet gateway, and all requests to Amazon Bedrock must use private connectivity. The application calls the Responses API at `https://bedrock-mantle.us-west-2.api.aws/v1` and depends on background inference, which only the bedrock-mantle endpoint supports. The VPC has an interface endpoint for com.amazonaws.us-west-2.bedrock-runtime with private DNS enabled, but every Responses API request times out. Which solution will meet these requirements?

- **A.** Create an interface VPC endpoint for com.amazonaws.us-west-2.bedrock, and enable private DNS on it.
- **B.** Create an interface VPC endpoint for com.amazonaws.us-west-2.bedrock-mantle in the task subnets, and enable private DNS on it.
- **C.** Add the bedrock-mantle:CreateInference action to the policy of the existing bedrock-runtime interface endpoint.
- **D.** Set the client's base URL to the DNS name of the existing bedrock-runtime interface endpoint, and keep the /v1 Responses API path.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The com.amazonaws.region.bedrock endpoint service carries Amazon Bedrock control plane API actions. The bedrock-mantle.region.api.aws endpoint that serves the Responses API uses Mantle API actions, which have their own endpoint service, so a control plane endpoint gives the application no private path to bedrock-mantle. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/endpoints.html>
- **B.** Amazon Bedrock offers bedrock-mantle as a separate interface endpoint service, com.amazonaws.region.bedrock-mantle, for Mantle API actions. With private DNS enabled, requests to the default bedrock-mantle.region.api.aws name resolve to the endpoint network interfaces without code changes. Background inference on the Responses API is available only on bedrock-mantle, so a bedrock-runtime endpoint can't serve these calls. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html> and <https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/inference-responses-api.html>
- **C.** An endpoint policy controls which principals can use the endpoint that it is attached to; it doesn't add another service to that endpoint. The bedrock-runtime endpoint serves Runtime API actions, and Mantle API actions use the separate bedrock-mantle endpoint service, so requests to the bedrock-mantle hostname still have no private path. References: <https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html>
- **D.** On bedrock-runtime, the Responses API is served under the /openai/v1 path, requests are always synchronous, and background requests are rejected with a 400 error. Background inference is available only on bedrock-mantle, so sending the calls to the bedrock-runtime endpoint can't keep the feature that the application depends on. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/inference-responses-api.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/endpoints.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDVA-C03%20304c9713%5D%20A%20developer%20runs%20an%20application%20on%20Amazon%20ECS%20tasks%20in%20priva&exam=DVA-C03&question=304c9713>)

</details>

## <a id="q-a6595bd1"></a>Question 9 · ID a6595bd1

*Domain: Security*

A company stores millions of customer records in Amazon DynamoDB. The application encrypts each record locally with a data key that the GenerateDataKey operation returned, and it stores the encrypted copy of that data key in an attribute of the same item. The security team requires all data keys to move from a retiring symmetric KMS key to a new symmetric KMS key. The plaintext data keys must never be returned to application code. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Call ReEncrypt with each stored encrypted data key as the CiphertextBlob and the new key as the DestinationKeyId, and then overwrite the attribute value.
- **B.** Call ReEncrypt with each encrypted record payload as the CiphertextBlob and the new key as the DestinationKeyId, and then store the returned values.
- **C.** Call Encrypt with the new key on each stored encrypted data key, and then store the doubly wrapped ciphertext in the item attribute.
- **D.** Call Decrypt on each stored encrypted data key, call Encrypt on the returned plaintext data key with the new key, and store the new ciphertext.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** ReEncrypt decrypts ciphertext and then reencrypts it entirely within AWS KMS, so the plaintext data key is never returned to the application. ReEncrypt accepts ciphertext that GenerateDataKey produced and supports manual rotation to a different KMS key. Only the encrypted copy of the data key changes. The record payload stays encrypted under the same data key, so the payloads do not need to be decrypted or rewritten. Keep the retiring key enabled until every data key has been rewrapped. References: <https://docs.aws.amazon.com/kms/latest/APIReference/API_ReEncrypt.html>, <https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys-manually.html>, and <https://docs.aws.amazon.com/kms/latest/APIReference/API_Decrypt.html>
- **B.** The record payloads were encrypted locally with the data key, not by AWS KMS. ReEncrypt accepts ciphertext from AWS KMS operations or from the public key of an asymmetric KMS key, and its CiphertextBlob is limited to 6,144 bytes. The encrypted data key is the value that must be rewrapped. References: <https://docs.aws.amazon.com/kms/latest/APIReference/API_ReEncrypt.html> and <https://docs.aws.amazon.com/kms/latest/APIReference/API_Decrypt.html>
- **C.** Encrypt treats the existing ciphertext as new plaintext. Recovering a data key would then require Decrypt with the new key followed by Decrypt with the retiring key, so every data key would still depend on the retiring key. References: <https://docs.aws.amazon.com/kms/latest/APIReference/API_Encrypt.html> and <https://docs.aws.amazon.com/kms/latest/APIReference/API_Decrypt.html>
- **D.** Decrypt returns the plaintext data key in the Plaintext field of its response, so this approach exposes every plaintext data key to application code, which the requirement forbids. ReEncrypt performs the same key change entirely within AWS KMS. References: <https://docs.aws.amazon.com/kms/latest/APIReference/API_Decrypt.html> and <https://docs.aws.amazon.com/kms/latest/APIReference/API_ReEncrypt.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDVA-C03%20a6595bd1%5D%20A%20company%20stores%20millions%20of%20customer%20records%20in%20Amazon%20Dyna&exam=DVA-C03&question=a6595bd1>)

</details>

## <a id="q-b8c5c532"></a>Question 10 · ID b8c5c532

*Domain: Troubleshooting and Optimization*

A developer has rebuilt a Java 21 order-pricing Lambda function and its layer for arm64 and published the build as version 8. Version 7 is the x86\_64 build, and the live alias that the Amazon API Gateway integration invokes points to version 7. Both versions use the same execution role. Before the migration is approved, the team wants to compare duration and latency between the two builds under real production requests while limiting the impact of any regression. Which approach should the developer take?

- **A.** Add weighted routing to the live alias that sends a small share of requests to version 8, then compare the two versions
- **B.** Configure version 8 to run on one specific Graviton processor generation so that every request in the comparison uses the same chipset
- **C.** Add <span>$</span>LATEST, which holds the arm64 code, as the weighted second version of the live alias
- **D.** Opt in to AWS Compute Optimizer and compare its recommendations for version 7 and version 8 of the function

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** AWS recommends staging an arm64 migration by using alias routing to split traffic between the x86 and arm64 versions and comparing performance and latency. A weighted alias can point to two published versions that share the same execution role and dead-letter queue configuration, which exposes only a portion of requests to the new build. References: <https://docs.aws.amazon.com/lambda/latest/dg/foundation-arch.html> and <https://docs.aws.amazon.com/lambda/latest/dg/configuring-alias-routing.html>
- **B.** Lambda manages the hardware and does not guarantee a specific processor generation; a function might run on different Graviton generations depending on regional availability. Code only needs to be compatible with the arm64 architecture, so there is no generation setting to pin. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/foundation-arch.html>
- **C.** Both versions in a weighted alias must be published, and the alias cannot point to <span>$</span>LATEST. The comparison has to route between published versions 7 and 8. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/configuring-alias-routing.html>
- **D.** Compute Optimizer supports only functions that use the x86\_64 architecture, so it cannot assess the arm64 build. It produces memory recommendations rather than a side-by-side latency comparison under live traffic. References: <https://docs.aws.amazon.com/lambda/latest/dg/configuration-memory.html> and <https://docs.aws.amazon.com/compute-optimizer/latest/ug/view-lambda-recommendations.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDVA-C03%20b8c5c532%5D%20A%20developer%20has%20rebuilt%20a%20Java%2021%20order-pricing%20Lambda%20funct&exam=DVA-C03&question=b8c5c532>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Amazon Web Services. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← AWS exams](../README.md) · [All exams](../../README.md)
