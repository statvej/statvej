<p>
<a href="https://statvej.github.io">
<picture>
<source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/cluster-dark.png">
<source media="(prefers-reduced-motion: reduce)" srcset="assets/cluster-light.png">
<source media="(prefers-color-scheme: dark)" srcset="assets/cluster-dark.webp">
<img src="assets/cluster-light.webp" width="100%" alt="I build AI agents and run them in production. Fedir Staryk, backend and cloud engineer. Beside the text, a 3D Kubernetes cluster takes requests and replaces its pods.">
</picture>
</a>
</p>

I'm a backend and cloud engineer with over 3 years in production. I use LangGraph and FastAPI for the agent, Terraform and Kubernetes for everything it runs on, and monitoring so you know it works.

### [See my portfolio: statvej.github.io](https://statvej.github.io)

The cluster above is live there. You can turn it and tap a pod to see what it runs.

[Email me](mailto:fstaryk@gmail.com) or find me on [LinkedIn](https://www.linkedin.com/in/fedir-staryk-490139226).

## How I get a service to production

<p>
<a href="https://statvej.github.io/#how">
<picture>
<source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/pipeline-dark.png">
<source media="(prefers-reduced-motion: reduce)" srcset="assets/pipeline-light.png">
<source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.webp">
<img src="assets/pipeline-light.webp" width="100%" alt="Five steps: the code is tested, the pipeline builds it, Terraform applies the infrastructure, the service runs as pods, and monitoring watches it.">
</picture>
</a>
</p>

## Projects

**[Support-ticket triage agent](https://github.com/statvej/langgraph-production-demo)** (open source)<br>
Classifies tickets, drafts a reply and waits for a person to approve it. Every step is checkpointed in Postgres, so a restart loses nothing. It deploys to Azure from GitHub Actions without stored cloud secrets.<br>
<sub>LangGraph, FastAPI, Postgres, Next.js, Azure Container Apps, Terraform</sub>

**Kubernetes deployment platform** (my startup, working MVP)<br>
Lets development teams ship microservices from simple templates without knowing Kubernetes. An interrupted deploy resumes where it stopped, and a lease keeps two engines from running the same job.<br>
<sub>Kubernetes operator, custom resources, Terraform, Azure, Cloudflare, Prometheus</sub>

**LLM agent orchestration platform** (confidential client work)<br>
An orchestrator hands tasks to specialised subagents. I owned two subagents and most of the infrastructure, then led its rewrite from the JVM to Python.<br>
<sub>Python, LangGraph, FastAPI, Azure OpenAI</sub>

**Azure platform migration** (confidential client work)<br>
Moved 4 backend services onto a shared AKS platform in 5 weeks, with data reachable only through private endpoints and a network policy for every service.<br>
<sub>Terraform, AKS, VNets, private DNS, Cilium</sub>

## What I work with

<p>
<img src="assets/icons/python.svg" height="32" alt="Python">&nbsp;&nbsp;&nbsp;
<img src="assets/icons/fastapi-icon.svg" height="32" alt="FastAPI">&nbsp;&nbsp;&nbsp;
<img src="assets/icons/kubernetes.svg" height="32" alt="Kubernetes">&nbsp;&nbsp;&nbsp;
<img src="assets/icons/terraform-icon.svg" height="32" alt="Terraform">&nbsp;&nbsp;&nbsp;
<img src="assets/icons/microsoft-azure.svg" height="32" alt="Azure">&nbsp;&nbsp;&nbsp;
<img src="assets/icons/github-actions.svg" height="32" alt="GitHub Actions">&nbsp;&nbsp;&nbsp;
<img src="assets/icons/argo-icon.svg" height="32" alt="Argo CD">&nbsp;&nbsp;&nbsp;
<img src="assets/icons/docker-icon.svg" height="32" alt="Docker">&nbsp;&nbsp;&nbsp;
<img src="assets/icons/postgresql.svg" height="32" alt="PostgreSQL">&nbsp;&nbsp;&nbsp;
<img src="assets/icons/prometheus.svg" height="32" alt="Prometheus">&nbsp;&nbsp;&nbsp;
<img src="assets/icons/grafana.svg" height="32" alt="Grafana">
</p>

**AI agents**: LangGraph, LangChain4j, Spring AI, Azure OpenAI, Azure AI Foundry<br>
**Cloud and Kubernetes**: Azure, AKS, Kubernetes operators, Helm, Cilium, Cloudflare, AWS<br>
**Delivery**: Terraform, GitHub Actions, GitLab CI, Argo CD<br>
**Backend**: Python, FastAPI, Java, Spring Boot, TypeScript, NestJS, PostgreSQL, Redis, Kafka

iSAQB Certified Professional for Software Architecture, Foundation Level (2026)

## About these repositories

Most of the other public repos are from 42 Wolfsburg and UCode, where I learned systems programming: an [IRC server in C++](https://github.com/statvej/ft_irc_42), a [bash-like shell in C](https://github.com/statvej/minishell), a [multiplayer Pong web app](https://github.com/statvej/ft_transcendence). My client and startup work is in private repositories.
