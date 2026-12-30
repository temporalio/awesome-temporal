# Awesome Temporal [![Awesome list badge](https://awesome.re/badge.svg)](https://awesome.re)

[<img src="temporal.png" align="right" width="200">](https://temporal.io/)

> A curated list of awesome Temporal libraries and resources, from both Temporal Technologies and the community. Community links are not endorsed, affiliated, or maintained by Temporal Technologies Inc. Pull requests welcome!

Temporal is a [durable execution system](https://youtu.be/W0Ygep6iCJY?t=609). It makes code fault-tolerant and simple.

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Contents

- [Related awesome lists](#related-awesome-lists)
- [Communities](#communities)
- [Libraries](#libraries)
- [Tools](#tools)
  - [Terraform Providers](#terraform-providers)
- [Frameworks](#frameworks)
- [Samples](#samples)
- [Training Courses](#training-courses)
- [Videos](#videos)
  - [Why Temporal](#why-temporal)
  - [Using Temporal](#using-temporal)
- [Podcasts](#podcasts)
- [Blog posts](#blog-posts)
  - [Why Temporal](#why-temporal-1)
  - [Using Temporal](#using-temporal-1)
- [Go](#go)
  - [Samples](#samples-1)
  - [Libraries](#libraries-1)
  - [Tutorials](#tutorials)
  - [Blog posts](#blog-posts-1)
  - [Videos](#videos-1)
- [TypeScript](#typescript)
  - [Samples](#samples-2)
  - [Libraries](#libraries-2)
  - [Tutorials](#tutorials-1)
  - [Blog posts](#blog-posts-2)
  - [Videos](#videos-2)
- [Java](#java)
  - [Samples](#samples-3)
  - [Libraries](#libraries-3)
  - [Tutorials](#tutorials-2)
  - [Blog posts](#blog-posts-3)
  - [Videos](#videos-3)
- [Python](#python)
  - [Samples](#samples-4)
  - [Libraries](#libraries-4)
  - [Tutorials](#tutorials-3)
  - [Blog posts](#blog-posts-4)
  - [Videos](#videos-4)
- [.NET](#net)
  - [Samples](#samples-5)
  - [Libraries](#libraries-5)
  - [Tutorials](#tutorials-4)
  - [Blog posts](#blog-posts-5)
  - [Videos](#videos-5)
- [PHP](#php)
  - [Samples](#samples-6)
  - [Libraries](#libraries-6)
  - [Tutorials](#tutorials-5)
  - [Blog posts](#blog-posts-6)
  - [Videos](#videos-6)
- [Ruby](#ruby)
  - [Samples](#samples-7)
  - [Libraries](#libraries-7)
  - [Tutorials](#tutorials-6)
  - [Blog posts](#blog-posts-7)
- [Rust](#rust)
- [Clojure](#clojure)
- [Zig](#zig)
- [Blood](#blood)
- [Elixir](#elixir)
- [Erlang](#erlang)
- [Haskell](#haskell)
- [Built with Temporal](#built-with-temporal)
- [Credits](#credits)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Related awesome lists

- [All lists](https://github.com/sindresorhus/awesome)
- [Distributed systems](https://github.com/madd86/awesome-system-design)
- [Software architecture](https://github.com/simskij/awesome-software-architecture#readme)
- [Microservices](https://github.com/mfornos/awesome-microservices#readme)
- [Queues](https://github.com/tonyhb/awesome-queues-jobs-and-tasks/)
- Languages we have SDKs in:
  - [Go](https://github.com/avelino/awesome-go#readme)
  - [Java](https://github.com/akullpp/awesome-java#readme)
  - [JavaScript](https://github.com/sorrycc/awesome-javascript#readme)
  - [Node](https://github.com/sindresorhus/awesome-nodejs#readme)
  - [Python](https://github.com/vinta/awesome-python#readme)
  - [PHP](https://github.com/ziadoz/awesome-php#readme)
  - [.NET](https://github.com/quozd/awesome-dotnet#readme)
  - [Ruby](https://github.com/markets/awesome-ruby#readme)
  - [Rust](https://github.com/rust-unofficial/awesome-rust#readme)
- Databases we support:
  - [Cassandra](https://github.com/Anant/awesome-cassandra#readme)
  - [Postgres](https://github.com/dhamaniasad/awesome-postgres#readme)
  - [MySQL](https://github.com/shlomi-noach/awesome-mysql#readme)

## Communities

- [Slack](https://t.mp/slack)
- [Forum](https://community.temporal.io/)
- [r/Temporal](https://www.reddit.com/r/Temporal/)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/temporal-workflow+or+temporal-typescript)

## Libraries

- [`tsurdilo/swtemporal`](https://github.com/tsurdilo/swtemporal) - Use the [Serverless Workflow DSL](https://serverlessworkflow.io/).

## Tools
- [temporal-saga](https://github.com/tsanydzul/temporal-saga) - Deterministic Saga (compensating transaction) library for the Temporal Go SDK with ContinueAsNew Export/Restore, Pivot Commit, bounded parallel rollback, and Signal-based human intervention.
- [`alexandrevilain/temporal-operator`](https://github.com/alexandrevilain/temporal-operator) - Kubernetes operator to deploy and manage Temporal Clusters.
- [`rross/temporal-cloud-run`](https://github.com/rross/temporal-cloud-run) - Pulumi scripts for creating and configuring a Google Cloud Project and using Cloud Build to deploy a Temporal worker and the Open Telemetry Connector in Cloud Run
- [`northpowered/temporal-rest-executor`](https://github.com/northpowered/temporal-rest-executor) - Simple REST server (with Swagger UI) to execute any activity/workflow in Temporal namespace. Useful for development and I&T.
- [`tempo`](https://miketoscano.com/tempo/) - Tempo is an app available for iOS, Android, and Linux for monitoring, searching, debugging, and managing Temporal Workflows, schedules, and batch operations.
- [`Krishnachaitanyakc/temporal-postgres-visibility`](https://github.com/Krishnachaitanyakc/temporal-postgres-visibility) - Reduces PostgreSQL Visibility index bloat by converting unused Search Attribute indexes on `executions_visibility` to partial indexes, with a REINDEX and autovacuum runbook.
- [`metalbear-co/mirrord`](https://github.com/metalbear-co/mirrord) - Run a Temporal worker on your machine against a shared Kubernetes cluster. The mirrord Operator (paid) splits a task queue with a gRPC proxy and virtual task queues, so each developer's worker gets only the tasks that match its filter on Temporal headers or search attributes.
- [`keploy/keploy`](https://github.com/keploy/keploy) - Records real Temporal responses at the wire protocol and replays them as mocks, so CI tests run without a Temporal instance.
- [Agnost AI](https://docs.agnost.ai/temporal) - Evals and monitoring for AI agents. The guide exports OpenAI Agents SDK workflows on Temporal over OpenTelemetry with Temporal's replay-safe tracer provider, so each workflow's agent runs, model calls and tool calls appear once as a conversation, without duplicate spans on replay.

### Terraform Providers

- [`temporalio/terraform-provider-temporalcloud`](https://github.com/temporalio/terraform-provider-temporalcloud) - Terraform Provider for Temporal Cloud
- [`platacard/terraform-provider-temporal`](https://github.com/platacard/terraform-provider-temporal) - Terraform provider to manage Temporal Server resources.

## Frameworks

- [awaithumans](https://github.com/awaithumans/awaithumans) - HITL primitive for AI agents. One function call (`await_human` / `awaitHuman`) suspends the workflow until a real person reviews via Slack, email, or a built-in dashboard, then resumes with the typed response. The Temporal adapter uses signals to park the workflow while it waits — durable across worker restarts. Python + TypeScript SDKs, Apache 2.0.
- [iWF](https://github.com/indeedeng/iwf) - DSL workflow framework built on Temporal.
- [Output](https://github.com/growthxai/output) - AI Agents & Workflows with versioned prompts, evals, tracing, and credentials in one TypeScript framework built on Temporal.
- [Tenuo](https://github.com/tenuo-ai/tenuo) - Per-call authorization for Temporal activities. Each Activity is checked against that call's arguments, and authority is traced across delegation chains.
- [Zigflow](https://zigflow.dev) - Declarative workflow framework for Temporal, using YAML and the Open Workflow Specification.

## Samples

Multi-language or language-agnostic samples. (For samples in a specific lang, see the Samples subsection of the lang's section.)

- [`temporalio/temporal-pendulum`](https://github.com/temporalio/temporal-pendulum) - Switch between equivalent Workflows written in Go, Java, TS, and PHP.
- [`temporalio/temporal-polyglot`](https://github.com/temporalio/temporal-polyglot) - Workflows in one lang signaling Workflows or starting Activities written in other langs.

## Training Courses

- [Temporal 101: Introducing the Temporal Platform](https://learn.temporal.io/courses/temporal_101/)
- [Temporal 102: Exploring Durable Execution](https://learn.temporal.io/courses/temporal_102/)
- [Crafting an Error Handling Strategy](https://learn.temporal.io/courses/errstrat/)
- [Versioning Workflows](https://learn.temporal.io/courses/versioning/)
- [Interacting with Workflows](https://learn.temporal.io/courses/interacting_with_workflows/)
- [Introduction to Temporal Cloud](https://learn.temporal.io/courses/intro_to_temporal_cloud/)

## Videos

### Why Temporal

- [Replay Keynote](https://www.youtube.com/watch?v=W0Ygep6iCJY) - Durable execution, Nexus, and Cloud.
- [Glovo: Fault tolerant distributed microservices with Temporal](https://youtu.be/6lSuDRRFgyY)
- [TheDevConf: Fault Tolerant, Distributed Microservices Orchestration with Temporal](https://www.youtube.com/watch?v=6T6zVZHU7_Q) - The problem Temporal solves and how it works ([slides](https://temporal-intro-and-demo.netlify.app/)).
- [State of Affairs or Affairs of State](https://www.youtube.com/watch?v=2P_aXee2qh4) - Stateless vs stateful architecture and why Temporal.
- [Designing a Workflow Engine from First Principles](https://temporal.io/blog/workflow-engine-principles/) - The internal system design of Temporal Server and how it solves consistency and scaling issues with workflow engines.
- [Sidekiq, Outbox, SAGAs and Best Practices for Distributed Transactions!](https://www.youtube.com/watch?v=Rr4DnHmy6eE)

### Using Temporal

- [A Guided Tour of Temporal’s New Web UI](https://www.youtube.com/watch?v=iCT4mml8mdM)
- [Time Travel Tests! Testing Async Workflows, Signals, and Queries with Temporal](https://www.youtube.com/watch?v=-GKxFDQSlEU)
- [Temporal Service and Application Architecture](https://youtu.be/r5bnp5bQHI4)
- [How to get workflow failure info using Temporal SDKs](https://www.youtube.com/watch?v=0QuWgqwmr-s)
- [Keeping Workflow Developers Afloat](https://www.youtube.com/watch?v=yeoawVIn060)
- [Temporal @ Datadog](https://www.youtube.com/watch?v=LxgkAoTSI8Q)
- [Workflow versioning](https://www.youtube.com/watch?v=kkP899WxgzY)
- [Polyglot Microservices Orchestration](https://www.youtube.com/watch?v=LSXP_o6sTic)

## Podcasts

- [Flagsmith](https://flagsmith.com/podcast/temporal-w-co-founder-and-ceo-maxim-fateev-and-head-of-product-ryland-goldstein/) - Maxim & Ryland explain Temporal and answer questions (50 min, Jun 19, 2022).
- [Stack Overflow Podcast: Run your microservices in no-fail mode](https://twitter.com/StackOverflow/status/1536740460789739520) - Maxim & Dominik explain Temporal (22 min, Jun 14, 2022).
- [Serverless Chats Podcast: Self-Provisioning Runtimes](https://www.serverlesschats.com/124/) - swyx presents Temporal as a self-provisioning runtime (1h, Feb 14, 2022).
- [Break Things on Purpose (Gremlin): Origin story, Choreography vs Orchestration, and Tips](https://temporal.io/blog/gremlin-podcast) - Maxim & Samar share the Temporal origin story (21 min, Oct 5, 2021).
- [JS Party: Temporal is like React for the backend](https://changelog.com/jsparty/208)

## Blog posts

### Why Temporal

- [Temporal - the iPhone of System Design](https://www.swyx.io/why-temporal)
- [Stack Overflow Blog: The macro problem with microservices](https://stackoverflow.blog/2020/11/23/the-macro-problem-with-microservices/)
- [Snap Engineering: Build a Reliable System in a Microservices World](https://eng.snap.com/build_a_reliable_system_in_a_microservices_world_at_snap)
- [Dealing with failure](https://temporal.io/blog/dealing-with-failure) - RPCs vs queues vs workflows.
- [Inversion of Execution](https://temporal.io/blog/sergey-inversion-of-execution)

### Using Temporal

- [A Practical Approach to Temporal Architecture](https://mikhail.io/2020/10/practical-approach-to-temporal-architecture/)
- [Introduction to Temporal Workflows](https://temporal.io/blog/dominik-workflow-part-1)
- [Failure Handling in Practice](https://temporal.io/blog/failure-handling-in-practice)
- [The 4 Types of Activity Timeouts](https://temporal.io/blog/activity-timeouts)
- [What does "Long Running" really mean?](https://temporal.io/blog/long-running)
- [Productionizing Workers](https://temporal.io/blog/workers-in-production)
- [Defining Workflows](https://temporal.io/blog/defining-workflows) - Using DSLs vs code to define workflows.
- [Tips and Tricks for Temporal Developer Productivity](https://temporal.io/blog/temporal-tips-tricks-1)
- [Easily Manage Workflows at Scale with Temporal.io and Astra DB](https://www.datastax.com/blog/easily-manage-workflows-at-scale-with-temporal-io-and-astra-db)
- [Why Rust powers Temporal's new Core SDK](https://temporal.io/blog/why-rust-powers-core-sdk)

## Go

- [Go SDK](https://github.com/temporalio/sdk-go)
- [Go SDK docs](https://t.mp/go)
- [Go SDK API reference](https://t.mp/go-api)

### Samples

- [`temporalio/samples-go`](https://github.com/temporalio/samples-go)
- [Background Check app](https://learn.temporal.io/examples/go/background-checks/)
- [Benthos PoC](https://github.com/disintegrator/benthos-temporal-poc) - Start a workflow from a Benthos message.

### Libraries

- [agenticenv/agent-sdk-go](https://github.com/agenticenv/agent-sdk-go) - Temporal-first framework for building durable, production-grade AI agents in Go with native tools, MCP, human-in-the-loop approvals, and sub-agent delegation.
- [`Courtsite/temporal-go-helpers`](https://github.com/Courtsite/temporal-go-helpers) - Collection of helpers: saga, receive Signal with timeout, drain channel.
- [`zboralski/codecserver`](https://github.com/zboralski/codecserver) - Data Converter and Codec Server that uses Transit Secrets Engine from HashiCorp Vault.
- [`saga420/temporal-encryption-converter`](https://github.com/saga420/temporal-encryption-converter) - The Temporal Encryption Converter is a Go package that provides secure communication and context propagation for the Temporal workflow engine, employing AES256_GCM_PBKDF2_Curve25519 and XChaCha20_Poly1305_PBKDF2_Curve25519 encryption algorithms and ZLib compression.
- [`hatchet-dev/hatchet-workflows`](https://github.com/hatchet-dev/hatchet-workflows) - YAML DSL workflows.
- [`vikstrous/tempts`](https://github.com/vikstrous/tempts) - Opinionated and type-safe wrappers for the Go SDK.
- [`cito-oss/tempo`](https://github.com/cito-oss/tempo) - Run distributed Go-like tests using Temporal.

### Tutorials

- [Getting started](https://learn.temporal.io/getting_started/go/dev_environment/)
- [eCommerce app](https://learn.temporal.io/tutorials/go/ecommerce/)

### Blog posts

- [Media processing workflows](https://temporal.io/blog/media-processing-workflows)
- [Writing a Workflow, Simulating Failures, Retries, and Testing](https://www.jcheng.org/post/workflow-orchestration-1.2/)
- [Passing Context with Temporal​](https://spiralscout.com/blog/passing-context-with-temporal)

### Videos

- [Intro to Temporal with Go SDK](https://www.youtube.com/watch?v=-KWutSkFda8)
- [Intro Workshop with Go](https://www.youtube.com/watch?v=UwdGmdTO3Ts)

## TypeScript

- [TypeScript SDK](https://github.com/temporalio/sdk-typescript)
- [TypeScript SDK docs](https://t.mp/ts)
- [TypeScript SDK API reference](https://t.mp/ts-api)

### Samples

- [`temporalio/samples-typescript`](https://github.com/temporalio/samples-typescript)
- [Durable fulfillment with Stripe and Temporal](https://github.com/ms1ny-hue/stripe-temporal-durable-fulfillment) - TypeScript reference showing delayed payment signals, approval deadlines and an idempotent SQLite outbox for fulfillment intents with local tests.

### Libraries

- [`lorensr/temporal-time-utils`](https://github.com/lorensr/temporal-time-utils) - `sleepUntil` and `UpdatableTimer`.
- [Cognosis AI Platform](https://github.com/cognosisai/platform) - Template for large language model applications.

### Tutorials

- [Getting started](https://learn.temporal.io/getting_started/typescript/dev_environment/)
- [Next.js](https://learn.temporal.io/tutorials/typescript/nextjs/)
- [Subscriptions](https://learn.temporal.io/tutorials/typescript/subscriptions/) - Write a Workflow that models a user's subscription, periodically charging them for your service.
- [Create a Slack bot](https://learn.temporal.io/tutorials/typescript/chatbot/)

### Blog posts

- [Building Reliable Distributed Systems in Node](https://temporal.io/blog/building-reliable-distributed-systems-in-node)
- [How Durable Execution Works](https://temporal.io/blog/building-reliable-distributed-systems-in-node-js-part-2)
- [Temporal for VS Code](https://temporal.io/blog/temporal-for-vs-code)
- [How to Use Node.js Temporal Workflows to Batch Process Operations](https://www.bitovi.com/blog/how-to-use-node.js-temporal-workflows-for-batch-processing)
- [Using Temporal as a Node.js Task Queue](https://temporal.io/blog/using-temporal-as-a-node-task-queue)
- [Caching API Requests with Long-Lived Workflows](https://temporal.io/blog/caching-api-requests-with-long-lived-workflows)
- [Express middleware that creates a REST API for your Workflows](https://temporal.io/blog/temporal-rest)
- [1.0.0 release of the Temporal TypeScript SDK](https://temporal.io/blog/typescript-1-0-0)
- [How we use V8 isolates to enforce Workflow determinism](https://temporal.io/blog/intro-to-isolated-vm)

### Videos

- [Glovo: Fault tolerant distributed microservices with Temporal](https://youtu.be/6lSuDRRFgyY)
- [Building Reliable Distributed Systems](https://www.youtube.com/watch?v=fZHL1k5iEmA) ([slides](https://docs.google.com/presentation/d/1x0ETmVVJcbluTSnJGo8F2sNL1GKJPwOh-2s53x_UKLg/))
- [Complete Intro to Temporal Workshop](https://www.youtube.com/watch?v=CeHSmv8oF_4)
- [Slack Bot Tutorial](https://youtu.be/hGIhc6m2keQ)

## Java

- [Java SDK](https://github.com/temporalio/sdk-java)
- [Java SDK docs](https://t.mp/java)
- [Java SDK API reference](https://t.mp/java-api)

### Samples

- [`temporalio/samples-java`](https://github.com/temporalio/samples-java)
- [`tsurdilo/temporal-springboot-demo`](https://github.com/tsurdilo/temporal-springboot-demo) - Spring Boot integration.

### Libraries

### Tutorials

- [Getting started](https://learn.temporal.io/getting_started/java/dev_environment/)

### Blog posts

### Videos

- [Intro to Temporal with Java SDK](https://youtu.be/1RY2lWSuJaA)
- [Java SDK Workshop](https://youtu.be/VoSiIwkvuX0)

## Python

- [Python SDK](https://github.com/temporalio/sdk-python)
- [Python SDK docs](https://t.mp/py)
- [Python SDK API reference](https://t.mp/py-api)

### Samples

- [`temporalio/samples-python`](https://github.com/temporalio/samples-python)
- [`aybruhm/ai-video-generation-poc-with-temporal`](https://github.com/aybruhm/ai-video-generation-poc-with-temporal) - A proof-of-concept for orchestrating an AI video generation pipeline (AI Provider → S3 → token deduction → DB) using Temporal workflows and activities with FastAPI.

### Libraries

- [Batch Orchestra](https://github.com/drewhoskins/batch-orchestra) - An easy-to-adopt library for scalable, reliable batch processing.  It features pagination, parallelism, and extended retries.
- [`northpowered/temporal-boost`](https://github.com/northpowered/temporal-boost) - SDK-based framework for more comfortable development with Temporal. FastAPI-style workers, autogenerating documentation, logging and tracing and other.

### Tutorials

### Blog posts

### Videos

- [Python SDK First Look](https://www.youtube.com/watch?v=jZgtiGgEK6A)

## .NET

- [.NET SDK](https://github.com/temporalio/sdk-dotnet)
- [.NET SDK docs](https://dotnet.temporal.io/)

### Samples

- [`temporalio/samples-dotnet`](https://github.com/temporalio/samples-dotnet)

### Libraries

- [InfinityFlow.Aspire.Temporal](https://github.com/InfinityFlowApp/aspire-temporal) - A [.NET Aspire](https://learn.microsoft.com/en-us/dotnet/aspire) package to work with `temporal` and start a dev server.
- [Temporalio.Graphs](https://github.com/oleg-shilo/Temporalio.Graphs) - A NuGet package that can be used to generate a complete WF graph (DAG visualization) by running the WF in the mocked-run mode either during the build or at runtime.

### Tutorials

### Blog posts

### Videos

## PHP

- [PHP SDK](https://github.com/temporalio/sdk-php)
- [PHP SDK docs](https://t.mp/php)
- [PHP SDK API reference](https://php.temporal.io)

### Samples

- [`temporalio/samples-php`](https://github.com/temporalio/samples-php)

### Libraries

- [RoadRunner](https://github.com/roadrunner-server/roadrunner) - PHP application server and process manager.

### Tutorials

- [Getting started](https://learn.temporal.io/getting_started/php/dev_environment/)
- [Saga](https://learn.temporal.io/tutorials/php/booking_saga/) - Write a saga Workflow.
- [Subscriptions](https://learn.temporal.io/tutorials/php/subscriptions/) - Write a Workflow that models a user's subscription, periodically charging them for your service.

### Blog posts

### Videos

- [Create Your First Workflow](https://youtu.be/goulj2CRNOY)
- [PHPKonf 2021: Fault tolerant workflow orchestration on PHP](https://www.youtube.com/watch?v=pdxHkIqX62A)

## Ruby

- [Ruby SDK](https://github.com/temporalio/sdk-ruby)
- [Ruby SDK API reference](https://ruby.temporal.io)

### Samples

- [`temporalio/samples-ruby`](https://github.com/temporalio/samples-ruby)

### Libraries

### Tutorials

### Blog posts

## Rust

- [Rust SDK](https://github.com/temporalio/sdk-rust) - Currently in Public Preview.
- [`temporalio-sdk` crate](https://crates.io/crates/temporalio-sdk)
- [Rust SDK API reference](https://docs.rs/temporalio-sdk)

## Clojure

- [Clojure SDK](https://github.com/manetu/temporal-clojure-sdk)

## Zig

- [Zig SDK](https://github.com/mikeacjones/temporal-sdk-zig)

## Blood

- [Blood SDK](https://github.com/mikeacjones/temporal-sdk-blood)

## Elixir

- [SDK GitHub repository](https://github.com/andrzej-mag/temporal_sdk)
- [SDK hex.pm package](https://hex.pm/packages/temporal_sdk)
- [SDK hexdocs documentation](https://hexdocs.pm/temporal_sdk)
- [Samples GitHub repository](https://github.com/andrzej-mag/temporal_sdk_samples)
- [Samples hexdocs documentation](https://hexdocs.pm/temporal_sdk_samples)

## Erlang

- [SDK GitHub repository](https://github.com/andrzej-mag/temporal_sdk)
- [SDK hex.pm package](https://hex.pm/packages/temporal_sdk)
- [SDK hexdocs documentation](https://hexdocs.pm/temporal_sdk)
- [Samples GitHub repository](https://github.com/andrzej-mag/temporal_sdk_samples)
- [Samples hexdocs documentation](https://hexdocs.pm/temporal_sdk_samples)

## Haskell

- [Haskell SDK](https://github.com/MercuryTechnologies/hs-temporal-sdk)
- [Haskell SDK Cookbook](https://github.com/MercuryTechnologies/hs-temporal-cookbook)

## Built with Temporal

- [Automating Temporal: A Full View of the Netflix Temporal Platform](https://community.temporal.io/t/automating-temporal-a-full-view-of-the-netflix-temporal-platform/13624) by @robzienert
- [Building a better Mouse Trap – web crawling with Temporal](https://javapro.io/2024/10/03/building-a-better-mouse-trap-web-crawling-with-temporal/) by @spoole167
- [Cron Atlas](https://github.com/pmbanugo/cron-atlas) - Hit an HTTP endpoint on a schedule
- [PeerDB data synchronization](https://blog.peerdb.io/using-temporal-to-scale-data-synchronization-at-peerdb)
- [Julep: Modern, Scalable, Resilient AI workflows](https://github.com/julep-ai/julep)
- [Open Responses: Self-hosted alternative to OpenAI's Responses API that works with any model](https://github.com/julep-ai/open-responses)
- [Workflow Builder](https://github.com/synergycodes/workflowbuilder) - Embeddable, data-driven visual workflow editor SDK for React (Apache 2.0). The execution engine is swappable by design and proven with Temporal, giving you a working end-to-end reference for durable AI orchestration.
- [tenuo-temporal-agent](https://github.com/RajanChavada/tenuo-temporal-agent) - AEO agent that audits a site for AI search visibility, then edits its crawler files and HTML schema via PRs, with each Temporal activity scoped by a Tenuo warrant
- [Aixle Flow](https://github.com/AixleHQ/flow) - Self-hosted Kanban board for AI coding agents (Rails, Temporal Ruby SDK, Apache 2.0). Each card starts a Temporal workflow whose steps run Claude Code, Codex, Gemini CLI or other CLI agents in their own containers, with retries, parallel steps and human approval gates.
- [TulipFarm](https://github.com/TulipFarm/tulipfarm) - Self-hostable workspace where AI agents run business operations from shared data tables, files and knowledge (TypeScript, Temporal TypeScript SDK, AGPL-3.0). Agent task runs and automations execute as Temporal workflows that survive restarts, with approval steps that wait for a person before an action proceeds.

## Credits

We welcome contributions! See [`contributing.md`](contributing.md).

🙏 Thank you to:

- [All those who have contributed](https://github.com/temporalio/awesome-temporal/graphs/contributors)
- [`firdaus`](https://github.com/firdaus) for [`firdaus/awesome-cadence-temporal-workflow`](https://github.com/firdaus/awesome-cadence-temporal-workflow)
