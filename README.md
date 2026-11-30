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

| Stage | Focus |
| --- | --- |
| **Now** | Maintain Queue, Scheduler, EventBridge, and Step Functions as public services. Keep the scheduled-receipt workflow working end to end. Expand signed SDK and fixture coverage across Queue, Scheduler, and EventBridge. |
| **Next** | Match AWS retry timing and retrier counters more closely. Fix redrive after workflow timeouts and execution listings after deleting and recreating a state machine. |
| **Then** | Publish a compatibility matrix across the services. Prioritize additional AWS operations and integrations when real workflows need them, and extend failure testing to multi-host deployments. |

Start with the individual service README for setup, API coverage, and test instructions.
