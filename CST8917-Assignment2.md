# CST8917 - Assignment 2 Serverless Service Alternatives Report

## Step 1 - Required Services to Compare

The Azure services that will be compared:

- Azure Functions (Triggers & Bindings)
- Durable Functions (Chaining, Orchestration, Fan-out/Fan-in)
- Azure Logic Apps
- Azure Service Bus (Queues & Topics)
- Azure Event Grid
- Azure Event Hubs

## Step 2 - Find AWS & GCP Equivalents

| Azure Service | AWS Service | GCP Service |
| --- | --- | --- |
| Azure Functions | AWS Lambda | Cloud Run Functions |
| Durable Functions | Lambda Durable Functions | Workflows |
| Azure Logic Apps | AWS Step Functions | Application Integration / Workflows |
| Azure Service Bus | Amazon SQS | Pub/Sub |
| Azure Event Grid | Amazon EventBridge | Eventarc |
| Azure Event Hubs | Amazon Kinesis Data Streams | Pub/Sub |

## Step 3 - Compare the Services

| Service | Overview | Core Features | Integration Options | Monitoring and Observability | Pricing Model | Strengths/Weaknesses |
| --- | --- | --- | --- | --- | --- | --- |
| Azure Functions | Serverless solution that allows you to build robust apps while using less code, and with less infrastructure and lower costs. | Triggers & Bindings, Durable Functions | Deep Integration with Azure/Microsoft ecosystem, Integration with GitHub Actions | Application Insights, Log Analytics, Azure Monitor | 3 Models: Consumption, Flex, Premium | Best for code bindings, Cold starts on Consumption tier |
| AWS Lambda | Run code without thinking about servers or clusters | Provisioned Concurrency | Tight integration with S3 and DynamoDB | CloudWatch, AWS X-Ray, Lambda Insights | Pay-as-you-go | Largest ecosystem, Maximum of 15 minute execution limit |
| Cloud Run Functions | Cloud Run functions allows you to trigger your code from Google Cloud, Firebase, and Google Assistant, or call it directly from any web, mobile, or backend application via HTTP. | Built on Knative, Native support for CloudEvents | Direct integration with Pub/Sub, Cloud Storage, Firestore | Cloud Logging, Cloudtrace | 2 million invocations, 5 GiB of outbound data transfer and 400,000 GB-seconds, 200,000 GHz-seconds of compute time for free per month then Pay-as-you-go | Seamless integration with firebase and other google services, Smallest trigger library |

| Service | Overview | Core Features | Integration Options | Monitoring and Observability | Pricing Model | Strengths/Weaknesses |
| --- | --- | --- | --- | --- | --- | --- |
| Durable Functions | Durable Functions is an extension of Azure Functions that lets you build stateful workflows in a serverless environment by writing orchestrator, activity, and entity functions in code. | Chaining, Fan-out/Fan-In, Durable Timers | Integrates well with all Azure services | Application Insights, Log Analytics, Azure Monitor | Consumption, Dedicated | Highest coding language support, Non-deterministic |
| Lambda Durable Functions | Lambda durable functions enable you to build resilient multi-step applications and AI workflows that can execute for up to one year while maintaining reliable progress despite interruptions | Checkpoints, Steps, and Parallel processing | Integrates well with all AWS services | CloudWatch, AWS X-Ray, Lambda Insights | Pay-as-you-go | Native AWS integration, limited language support |
| Workflows | Reliably automate processes that include waiting and retries for up to one year | Fast execution and wait states | Integrates well with all GCP services | Cloud Logging, Cloudtrace | All customers get 5,000 steps and 2,000 external API calls per month then pay-as-you-go | Low Latency and inexpensive compared to others, No code-first SDK |

| Service | Overview | Core Features | Integration Options | Monitoring and Observability | Pricing Model | Strengths/Weaknesses |
| --- | --- | --- | --- | --- | --- | --- |
| Azure Logic Apps | Azure Logic Apps is a cloud platform where you can create and run automated workflows in, across, and outside the software ecosystems in your enterprise or organization. This platform greatly reduces or removes the need to write code when your workflows must connect and work with resources from different components, such as services, systems, apps, and data sources. | Adaptice workflow, 1400+ pre-built connectors, visual workflow | Microsoft, Salesforce, Dynamics 365, SAP, IBM Mainframe etc. | Application Insights, Log Analytics, Azure Monitor | Pay per action or monthly | Largest connector ecosystem, higher latency and high cost |
| AWS Step Functions | With AWS Step Functions, you can create workflows, also called State machines, to build distributed applications, automate processes, orchestrate microservices, and create data and machine learning pipelines. | Retry logic, Parallel States, visual workflow | Native optimized integration with all other AWS services | CloudWatch, AWS X-Ray, Lambda Insights | Priced per execution | Native AWS integrations, Vendor lock-in |
| Workflows | Reliably automate processes that include waiting and retries for up to one year | Reliable workflow execution, powerful execution control | Ideal integration with other Google connections like Firestore, Pub/Sub and HTTP endpoints | Cloud Logging, Cloud Monitoring, Cloudtrace | Priced per 1000 calls | Lowest latency, Significant payload limitations |

| Service | Overview | Core Features | Integration Options | Monitoring and Observability | Pricing Model | Strengths/Weaknesses |
| --- | --- | --- | --- | --- | --- | --- |
| Azure Service Bus | Reliable cloud messaging as a service (MaaS) and simple hybrid integration | Sessions, Dead-lettering, Transactions | Integrates best with Azure services  but can also handle on-premises solutions | Application Insights, Log Analytics, Azure Monitor | Basic, Standard and Premium tiered pay-as-you-go | Robust features for enterprises, can be complicated to setup |
| Amazon SQS | Fully managed message queuing for microservices, distributed systems, and serverless applications | Standard and FIFO Queues | Native AWS integrations and Third party | CloudWatch, AWS X-Ray | Standard or FIFO Queues Priced per million requests | Decoupled system and large scaling capabilities, more simple features |
| Pub/Sub | Pub/Sub is an asynchronous and scalable messaging service that decouples services producing messages from services processing those messages. | Stream analytics and connectors, In-order delivery at scale | Primarily handles native GCP integrations and other google services | Cloud Logging, Cloud Monitoring, Cloudtrace | First 10GB free, after $40 per TB | Single service handles Queue and Topic, coupled system |

| Service | Overview | Core Features | Integration Options | Monitoring and Observability | Pricing Model | Strengths/Weaknesses |
| --- | --- | --- | --- | --- | --- | --- |
| Azure Event Grid | Azure Event Grid is a highly scalable and fully managed publish-subscribe service for message distribution | Push/Pull over HTTP, MQTT messaging | Integrates best with Azure services | Application Insights, Log Analytics, Azure Monitor | Basic Tier or Standard Tier pay per million operations | Very low latency |
| Amazon EventBridge | Build event-driven applications at scale across AWS, existing systems, or SaaS applications | EventBridge pipes, EventBridge scheduler, Fully Managed and Scalable | 200+ build in events and targets, Easy third party SaaS Integration | CloudWatch, AWS X-Ray | Pay for ingestion and delivery per 1 million events | Best third party SaaS integration |
| Eventarc | Eventarc lets you build event-driven architectures without having to implement, customize, or maintain the underlying infrastructure | Standard or Advanced, CloudEvents, Multi-region | Integrates with GCP and third part SaaS | Cloud Logging, Cloud Monitoring, Cloudtrace | Standard or advanced pay-as-you-go | Simple native event system |

| Service | Overview | Core Features | Integration Options | Monitoring and Observability | Pricing Model | Strengths/Weaknesses |
| --- | --- | --- | --- | --- | --- | --- |
| Azure Event Hubs | Event Hubs is a fully managed, real-time data ingestion service that’s simple, trusted, and scalable | Connect with Kafka, ingest millions of events, real-time processing | Integrates with Kafka ecosystem and Azure services | Application Insights, Log Analytics, Azure Monitor | Basic, Standard, Premium, Dedicated Tier pay-as-you-go for throughput unit, processing unit or capacity unit | Kafka support, can't autoscale down |
| Amazon Kinesis Data Streams | Amazon Kinesis Data Streams can collect and process large streams of data records in real time. | Shard-based scaling, High availability, low latency | AWS service integration | Cloud Logging, Cloud Monitoring, Cloudtrace | Standard or Advantage pay as you go | Large AWS ecosystem and mature features, complex management |
| Pub/Sub | Ingest events for streaming into BigQuery, data lakes or operational databases | Stream analytics and connectors, Simplified streaming ingestion with native integrations | Primarily handles native GCP datastore integrations | Cloud Logging, Cloud Monitoring, Cloudtrace | First 10GB free, after $40 per TB | Cost-effective solution |

``
Overview – brief description of each service
Core Features – supported triggers, bindings, messaging/eventing capabilities
Integration Options – how it works with other cloud services or CI/CD pipelines
Monitoring & Observability – available tools/logging integrations
Pricing Model – high-level cost considerations
Strengths & Weaknesses – from a serverless architecture perspective
``
