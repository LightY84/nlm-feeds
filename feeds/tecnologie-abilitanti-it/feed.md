# Tecnologie Abilitanti IT — Feed Automatico NLM


## Aggiornamento 2027-01-01

### [Kubernetes v1.38: Reporting Node Drain Progress](https://kubernetes.io/blog/2026/12/31/kubernetes-v1-38-kubectl-drain-node-conditions/)
*Thu, 31 De*

When a Kubernetes administrator runs kubectl drain on a Node, the operation is
visible through the command's output. There are also signs that the Node is
cordoned and that Pods are being evicted, but there is no clear signal showing
when the command completes or whether a drain i...

---

## Aggiornamento 2026-12-30

### [Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations](https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/)
*Tue, 29 De*

Whenever a large Kubernetes cluster slows down, etcd usually takes the blame. This however has not been the case for many years as Kubernetes <a href="https://kubernetes.io/blog/2025/09/09/kubernetes-v1-34-snapsh...

---
### [6 Best Tools to Pair with Claude Code](https://www.docker.com/blog/best-tools-claude-code/)
*Wed, 30 De*

Six tools that make Claude Code safer and more effective, with install commands: Docker Sandboxes, Context7, LSP plugins, Playwright MCP, gh, and ccusage.

---

## Aggiornamento 2026-12-29

### [Running shared MCP memory for coding agents on Kubernetes: Stateless replicas, lease coordination, and guardrails](https://www.cncf.io/blog/2026/12/29/running-shared-mcp-memory-for-coding-agents-on-kubernetes-stateless-replicas-lease-coordination-and-guardrails/)
*Tue, 29 De*

Most teams start with AI coding agents the same way: a local markdown file in the repo, or a single-container Model Context Protocol (MCP) server on a laptop. For one engineer on one repo, that&#8217;s fine....

---

## Aggiornamento 2026-12-28

### [Policy as code for multi-tenant AI inference with Kyverno and the Gateway API](https://www.cncf.io/blog/2026/12/28/policy-as-code-for-multi-tenant-ai-inference-with-kyverno-and-the-gateway-api/)
*Mon, 28 De*

Platform teams run AI models on shared Kubernetes clusters. With the Gateway API Inference Extension, a team routes traffic to a model the same way it routes traffic to any other backend: an HTTPRoute points at...

---

## Aggiornamento 2026-12-24

### [Kubernetes v1.38: Per-Pod PID Limits in Alpha](https://kubernetes.io/blog/2026/12/23/kubernetes-v1-38-per-pod-pid-limits/)
*Wed, 23 De*

Kubernetes v1.38 introduces an Alpha feature that lets individual Pods set their
own process ID (PID) limits. This builds on the node-level PID limiting that
has been available since Kubernetes 1.14, filling a gap that cluster operators
and application developers have felt as workloads have gr...

---

## Aggiornamento 2026-12-23

### [Kubernetes v1.38: Seccomp profiles from OCI registries (alpha)](https://kubernetes.io/blog/2026/12/22/kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha/)
*Tue, 22 De*

A seccomp profile restricts which system
calls a container can make. Kubernetes v1.38 lets a Pod pull its seccomp profile
from an OCI registry, the same way it pulls its container images. With the
alpha SecurityProfileO...

---
### [Remediating CVEs across the stack](https://www.cncf.io/blog/2026/12/23/remediating-cves-across-the-stack/)
*Wed, 23 De*

Back-to-back CVE announcements bring a stack of work: identify affected components, test the fixes, track upstream releases, and get patches into production. When the vulnerabilities affect different layers of your Kubernetes environments, each update comes with...

---

## Aggiornamento 2026-12-22

### [KubeCon + CloudNativeCon North America 2026: Observability notes from a 13,000-Kilometer journey to Salt Lake City](https://www.cncf.io/blog/2026/12/22/kubecon-cloudnativecon-north-america-2026-observability-notes-from-a-13000-kilometer-journey-to-salt-lake-city/)
*Tue, 22 De*

Team tracks to Salt Lake City KubeCon + CloudNativeCon North America 2026 brought the community back to Salt Lake City. It was my first trip to North America, and after a 15-hour flight, I joined my...

---
### [CNCF Celebrates Successful Mentees from LFX Mentorship 2026 Term 3](https://www.cncf.io/blog/2026/12/21/cncf-celebrates-successful-mentees-from-lfx-mentorship-2026-term-3/)
*Mon, 21 De*

The Cloud Native Computing Foundation is thrilled to congratulate the 2026 Term 3 (September – November) CNCF LFX Mentorship Program mentees who have successfully completed the program! This term saw a fantastic cohort of 58 mentees...

---

## Aggiornamento 2026-12-21

### [Docker Sandboxes, Local vs. Cloud: Where Each Agent Task Should Run](https://www.docker.com/blog/docker-sandboxes-local-vs-cloud/)
*Mon, 21 De*

Docker Sandboxes runs the same microVM on your laptop and in the cloud. Learn which agent tasks belong where, and how to move a sandbox in one command.

---
### [Fluid-Sinapis: Intelligent cloud native cache management](https://www.cncf.io/blog/2026/12/21/fluid-sinapis-intelligent-cloud-native-cache-management/)
*Mon, 21 De*

Fluid is a cloud-native, distributed elastic cache acceleration framework. It caches data from remote storage into the local Kubernetes cluster and provides unified orchestration and management of cache resources, improving applications&#8217; data access performance. As Fluid...

---

## Aggiornamento 2026-12-21

### [Kubernetes v1.38: kubectl user preferences (kuberc) are now stable](https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/)
*Mon, 21 De*

Kubernetes has always been rather strict when it comes to backwards compatibility.
You can read about it in the version skew policy
or in the <a href="https://kubernetes.io/docs/reference/deprecation-policy/#deprecating-...

---
### [What's new in Git 2.98.0?](https://about.gitlab.com/blog/whats-new-in-git-2-98-0/)
*2026-12-21*

The Git project released Git 2.98.0 on December 21, 2026. Let's look at some of the highlights of the release, including contributions from the <a href="https://handbook.gitlab.com/handbook/engineering/infrastructure-...

---
### [Beyond one Pod per Agent: Inside Agent Substrate on Kubernetes](https://www.cncf.io/blog/2026/12/21/beyond-one-pod-per-agent-inside-agent-substrate-on-kubernetes/)
*Mon, 21 De*

Platform teams know how to run stateless microservices and long-lived stateful databases on Kubernetes. Autonomous AI agents behave like neither. An AI agent, whether a coding assistant, a research workflow, or a stateful Model Context Protocol...

---

## Aggiornamento 2026-12-19

### [Go beyond the diff to catch breaking changes before they merge](https://about.gitlab.com/blog/code-review-lite-and-standard/)
*2026-12-17*

As teams write more code with AI agents, more merge requests reach review every day, and AI code review gives each one a first pass. Most AI code reviews focus on the diff. That catches problems in the lines that changed, but not always in the code that depends on them. When a change breaks a ...

---
### [Find and remove risky agent skills with Skill Analyzer](https://about.gitlab.com/blog/agent-skill-scanning/)
*2026-12-17*

In agentic development, you decide what your coding agents can access, and agent skill files (SKILL.md) tell them what to do with it. If a skill has malicious instructions such as prompt injection, credential exfiltration, or unsafe commands, your agents follow them. That puts any code, secret...

---

## Aggiornamento 2026-12-19

### [Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files](https://kubernetes.io/blog/2026/12/18/kubernetes-v1-38-atomic-write-volume-user-fields-beta/)
*Fri, 18 De*

With the recent release Kubernetes v1.38, file user ownership (UID) fields for configMap, secret, downwardAPI
and projected volumes were promoted to beta.
This feature is enabled by default via the AtomicWriteVolumeUserFields</co...

---
### [Amazon Ergo is now on GitLab Duo Agent Platform](https://about.gitlab.com/blog/amazon-ergo-on-duo-agent-platform/)
*2026-12-18*

Amazon Ergo is now available as a GitLab-managed model on GitLab Duo Agent Platform. Ergo is a frontier open weight model, built for software engineering and agentic workflows.Open weight models have become an effective way to control the cost of agentic work while maintaining frontier ...

---
### [Cap daily AI spend so no one day or person maxes out your budget](https://about.gitlab.com/blog/gitlab-credits-cost-controls/)
*2026-12-17*

You pay for AI agents as they work, but agentic work is uneven. One developer refactoring a large codebase with an agent can spend more in an afternoon than a teammate does in a week. With a shared monthly budget, one person can burn through credits and leave the team without agents for the re...

---

## Aggiornamento 2026-12-18

### [What we shipped on Docker Hub in 2026](https://www.docker.com/blog/what-we-shipped-on-docker-hub-in-2026/)
*Fri, 18 De*

Docker Hub is the world's largest container registry, serving more than 20 billion pulls a month. It is the default upstream source for teams building with containers, including those running production environments from their own registries. In 2026, coding agents got really good at building sof...

---
### [The NSPM-19 clock is running on your agency's code](https://about.gitlab.com/blog/nspm-19-clock-running-agency-code/)
*2026-12-18*

On December 11, 2026, the White House signed National Security Presidential Memorandum 19 (NSPM-19). It gives federal civilian agencies 15 days to name an Action Offi...

---
### [GitLab Secret Scanning: Redesigned for speed, accuracy, and coverage](https://about.gitlab.com/blog/gitlab-secret-scanning/)
*2026-12-17*

More agentic development means more potential to leak secrets, which might be overlooked during manual review. In a recent study of 4,022 agent-generated pull requests, reviewers and bots missed four out of five hard-coded credentials.<...

---

## Aggiornamento 2026-12-18

### [Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta](https://kubernetes.io/blog/2026/12/17/kubernetes-v1-38-workload-aware-scheduling/)
*Thu, 17 De*

AI/ML training, batch processing and other distributed workloads need the scheduler
to treat a group of Pods as one unit:
place all of it or none of it, keep it close together on the network,
and preempt it as a whole rather than Pod by Pod.
Since Kubernetes v1.35, the Workload-Aware Schedulin...

---
### [How to Use Docker Sandboxes with Cline](https://www.docker.com/blog/docker-sandboxes-cline/)
*Thu, 17 De*

Run Cline in a sandbox with auto-approve on. Docker Sandboxes keeps its edits in a private Git clone so you can review each commit before it reaches your files.

---
### [What our EAB heard about scaling agents without losing trust](https://about.gitlab.com/blog/executive-advisory-board-scaling-agents-trust/)
*2026-12-18*

Your teams and their agents are producing more code than ever, and every change still has to be cloned, built, tested, and merged on the platform underneath. That load keeps climbing. Over the past year, GitLab.com customers created 40% more CI/CD pipelines and pushed 50% more code, and agents...

---

## Aggiornamento 2026-12-17

### [Docker Sandboxes Now Come with Built-in Inference](https://www.docker.com/blog/docker-sandboxes-built-in-inference/)
*Thu, 17 De*

Developers can now directly access leading open-weight models with no API keys to configure and no external inference accounts to manage.

---

## Aggiornamento 2026-12-17

### [Instrumenting Spring Boot 4 with the OpenTelemetry starter and Micrometer](https://www.cncf.io/blog/2026/12/17/instrumenting-spring-boot-4-with-the-opentelemetry-starter-and-micrometer/)
*Thu, 17 De*

Key takeaways Spring Boot&#8217;s spring-boot-starter-opentelemetry and the OpenTelemetry community&#8217;s opentelemetry-spring-boot-starter configure different instrumentation paths, so choose one before copying dependencies or properties. Use Micrometer Observation for application operations i...

---

## Aggiornamento 2026-12-16

### [Kubernetes v1.38: The Lotus of the Heart](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)
*Wed, 16 De*

Editors: Aaron Braundmeier, Arsh Sharma, Kirti Goyal, Omar Nasser, Sayan Chowdhury, Urvashi
Choubey
Similar to previous releases, the release of Kubernetes v1.38 introduces new
Stable, Beta, and Alpha features. The cons...

---
### [The neuroinclusive social contract: One year of neurodiversity in the cloud native ecosystem](https://www.cncf.io/blog/2026/12/16/the-neuroinclusive-social-contract-one-year-of-neurodiversity-in-the-cloud-native-ecosystem/)
*Wed, 16 De*

KubeCon + CloudNativeCon North America 2026 in Salt Lake City marked an important milestone for the CNCF Neurodiversity community: one year of building connections, raising awareness, sharing experiences, and working towards a more inclusive cloud native...

---

## Aggiornamento 2026-12-16

### [Joint Statement on sorona.xyz and Vulnerability Disclosures](https://kubernetes.io/blog/2026/12/15/sorona-statement/)
*Tue, 15 De*

What HappenedOn December 10, we learned that a website called sorona.xyz was presenting itself as a channel for the disclosure of Kubernetes and etcd vulnerabilities and providing a bug bounty for those vulne...

---
### [What’s on the agenda in Barcelona? The KubeCon + CloudNativeCon Europe 2027 schedule is live](https://www.cncf.io/blog/2026/12/15/whats-on-the-agenda-in-barcelona-the-kubecon-cloudnativecon-europe-2027-schedule-is-live/)
*Tue, 15 De*

What happens when AI agents become another workload that platform teams need to manage? How do we balance the growing demand for compute with the realities of infrastructure costs? And how do we maintain trust and...

---
### [The platform must account for what its agents do](https://www.cncf.io/blog/2026/12/15/the-platform-must-account-for-what-its-agents-do/)
*Tue, 15 De*

Implementing the Safe Operating Model with cloud native technologies In our previous article, The boundary problem in agentic AI is a platform problem, we established that bounded autonomy is a property of the platform an agent...

---

## Aggiornamento 2026-12-15

### [Who decides whether AI-generated code is safe to ship?](https://about.gitlab.com/blog/ai-generated-code-safe-to-ship/)
*2026-12-14*

As agents write more of your code, the bottleneck moves from writing changes to trusting them in production. An AI security review by your coding tools might look like the answer: the agent checks its own change for vulnerabilities, fixes what it finds, and reports it ready to ship. That revie...

---
### [What carries over from NGINX to Gateway API, and what comes next](https://www.cncf.io/blog/2026/12/14/what-carries-over-from-nginx-to-gateway-api-and-what-comes-next/)
*Mon, 14 De*

For many Kubernetes teams, NGINX has been the front door for years. Usually, it got there through an Ingress controller. Now Kubernetes teams are exploring transitioning from the Ingress API to Gateway API, per CNCF’s recommendation,...

---

## Aggiornamento 2026-12-11

### [More than fake nodes: Who uses KWOK and how](https://www.cncf.io/blog/2026/12/10/more-than-fake-nodes-who-uses-kwok-and-how/)
*Thu, 10 De*

It started with a poster At KubeCon + CloudNativeCon North America 2026 in Salt Lake City, Dibyo Mukherjee, Lead Software Engineer at Adobe, presented a poster on November 11: Snapshot, Replay, Verify: A KWOK CI Pattern...

---

## Aggiornamento 2026-12-10

### [Zero-Trust Telemetry: Stopping AI-powered poisoning attacks on observability pipelines](https://www.cncf.io/blog/2026/12/09/zero-trust-telemetry-stopping-ai-powered-poisoning-attacks-on-observability-pipelines/)
*Thu, 10 De*

At KubeCon + CloudNativeCon North America 2026 in Salt Lake City, we explored an often-overlooked aspect of cloud native security: the integrity of our observability pipelines. Photo 1: Chad M. Crowell and Diana Todea presenting at...

---

## Aggiornamento 2026-12-10

### [Kueue Now Works with Karpenter: Capacity-Aware Admission with CapacityBuffers](https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/)
*Tue, 08 De*

Many teams run batch and AI/ML workloads on clusters that grow and shrink with demand.
Kueue decides when those workloads can start,
and an autoscaler such as Karpenter adds the nodes they need.
Until now, Kueue could...

---
### [Ito.ai is Joining Docker](https://www.docker.com/blog/ito-ai-is-joining-docker/)
*Wed, 09 De*

Among the many reasons I was personally so excited to join Docker was it was clear to me that the company is determined to find and hire the best. Everywhere you look at Docker, you find innovative, fast-moving teams who know the developer space like the backs of their hands. They know what keeps...

---
### [CNCF Announces KubeCon + CloudNativeCon Europe 2027 Schedule](https://www.cncf.io/announcements/2026/12/09/cncf-announces-kubecon-cloudnativecon-europe-2027-schedule/)
*Wed, 09 De*

Flagship event returns 15–18 March in Barcelona with over a dozen tracks on autonomous agent operations, AI inference economics, sovereign cloud infrastructure, and security resilience Key Highlights KubeCon + CloudNativeCon Europe 2027 takes place 15–18 March...

---

## Aggiornamento 2026-12-08

### [How to Use Docker Sandboxes with Aider](https://www.docker.com/blog/docker-sandboxes-aider/)
*Tue, 08 De*

Run Aider in Docker Sandboxes with a credentials kit that keeps your API key on the host, and use clone mode so agent-written Git hooks never reach your repo.

---
### [Is your language runtime part of the app or part of the platform?](https://www.cncf.io/blog/2026/12/08/is-your-language-runtime-part-of-the-app-or-part-of-the-platform/)
*Tue, 08 De*

Most of us never question the first line of a Dockerfile. FROM python:3.13 or FROM eclipse-temurin:25 feels like part of the application. But that line quietly decides who owns the runtime, how fast it gets patched,...

---

## Aggiornamento 2026-12-07

### [How to use Docker Sandboxes with Zed and Claude Code](https://www.docker.com/blog/docker-sandboxes-claude-code-in-zed/)
*Mon, 07 De*

Run Claude Code in Zed inside Docker Sandboxes. Connect the sandbox over ACP so the agent builds and runs containers in a microVM, away from your host Docker.

---

## Aggiornamento 2026-12-04

### [GitLab named a Leader in The Forrester Wave: DevOps Platforms, Q4 2026](https://about.gitlab.com/blog/gitlab-forrester-devops-wave-2026/)
*2026-12-03*

GitLab has been named a Leader in The Forrester Wave™: DevOps Platforms, Q4 2026, receiving the highest possible scores in the criteria we believe critical to scaling AI-assisted software delivery, including security capabilities, policy and governance, deployment capabilities, and source cont...

---
### [CRI-O ended support for container-level restore](https://www.cncf.io/blog/2026/12/04/cri-o-ended-support-for-container-level-restore/)
*Fri, 04 De*

TL;DR Background: Checkpoint and restore in CRI-O CRI-O is a container runtime that Kubernetes uses to run containers on each node. Normally, starting a container launches its application from the beginning. With container-level restore enabled, CRI-O...

---

## Aggiornamento 2026-12-04

### [Docker and the move to post-quantum cryptography](https://www.docker.com/blog/docker-and-the-move-to-post-quantum-cryptography/)
*Fri, 04 De*

On December 2, the NSA advised organizations to speed up their move to post-quantum cryptography. A joint statement from ONCD, NSA and CISA said recent advances do not present an immediate and widespread threat. We agree with the direction, and we are speeding up our own work.

---
### [GitLab named a Leader in the 2026 Gartner Magic Quadrant for Application Security Testing](https://about.gitlab.com/blog/gitlab-gartner-mq-ast-2026/)
*2026-12-04*

For the first time, Gartner has named GitLab a Leader in the 2026 Gartner® Magic Quadrant™ for Application Security Testing. GitLab was evaluated for Ability to Execute and Completeness of Vision.<img alt="Gartner Magic Quadrant for Application Securit...

---
### [How to deploy AI Gateway for Duo Agent Platform with Amazon Bedrock](https://about.gitlab.com/blog/deploy-ai-gateway-duo-agent-platform/)
*2026-12-04*

Organizations choose to self-host GitLab Duo capabilities to give teams an AI adoption path without needing to send model requests or inference to infrastructure they do not control. Running models through Amazon Bedrock lets them use approved AWS-hosted models while maintaining control over t...

---

## Aggiornamento 2026-12-03

### [Rebuilding a 2,500-VM test lab on KubeVirt: Keeping IPMI provisioning with KubeVirtBMC](https://www.cncf.io/blog/2026/12/03/rebuilding-2500-vm-test-lab-on-kubevirt/)
*Thu, 03 De*

One of KubeVirtBMC&#8217;s adopters rebuilt its 2,500-VM test lab on CNCF projects: Kubernetes as the platform, KubeVirt to run the VMs, and Metal3 to provision and manage them over IPMI, with cert-manager and Helm handling certificates...

---

## Aggiornamento 2026-12-03

### [Lessons from production: Scaling OpenTelemetry and measuring eBPF overhead](https://www.cncf.io/blog/2026/12/02/lessons-from-production-scaling-opentelemetry-and-measuring-ebpf-overhead/)
*Wed, 02 De*

Why the data had to get better In December 2025 we shared how we built an observability platform with OpenTelemetry (OTel) and a central LGTM backend (Loki, Grafana, Tempo, Mimir). In our second post, we introduced...

---

## Aggiornamento 2026-12-02

### [Building secure AI agent infrastructure with OpenShell](https://www.cncf.io/blog/2026/12/01/building-secure-ai-agent-infrastructure-with-openshell/)
*Tue, 01 De*

A rich AI ecosystem needs more than powerful models and agents. It needs a shared foundation where developers can build the security, infrastructure, and operational tools that AI applications depend on. Kubernetes gave the cloud ecosystem...

---

## Aggiornamento 2026-12-02

### [Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention](https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/)
*Tue, 01 De*

I work on latency-sensitive AI inference services, where understanding why
requests slow down matters. CPU utilization is one of the first things I check
when investigating performance issues. But it doesn't tell me whether workloads
are waiting for CPU time.
That distinction made me in...

---
### [Announcing Docker VMM GA](https://www.docker.com/blog/announcing-docker-vmm-ga/)
*Tue, 01 De*

Docker VMM is now generally available in Docker Desktop 4.101 for macOS, Windows (x86), and Linux, with faster file access and memory returned after jobs.

---
### [Building the Agent Host Protocol for sessions that continue across devices](https://blog.github.com/engineering/engineering-principles/building-the-agent-host-protocol-for-sessions-that-continue-across-devices/)
*Tue, 17 No*

Discover how we built the open Agent Host Protocol to keep your agent sessions accessible across editors, apps, phones, and the cloud.
The post <a href="https://blog.github.com/engineering/engineering-principles/building-the-agent-host-protocol-for-sessions-that-continue-across-devices/...

---

## Aggiornamento 2026-11-30

### [How to verify your GitLab Duo Agent Platform sandbox rules](https://about.gitlab.com/blog/verify-duo-agent-platform-sandbox-rules/)
*2026-11-30*

AI agents that run code on your behalf raise an obvious question: What can they reach? An agent that can call any domain or write anywhere on the filesystem can leak source code, tokens, or data, or pull in a malicious package, putting your projects and credentials at risk.<a href="http...

---
### [From runtime alert to merge request: An AI agent that mitigates Kubernetes threats with Falco and Kyverno](https://www.cncf.io/blog/2026/11/30/from-runtime-alert-to-merge-request-an-ai-agent-that-mitigates-kubernetes-threats-with-falco-and-kyverno/)
*Mon, 30 No*

Kubernetes has become the standard platform for running business applications, from ecommerce services to cloud-native network functions. Workloads are created, scaled and replaced every few minutes, and every container is a potential entry point for an...

---
### [Leaving vSphere behind: Rebuilding a 2,500-VM test lab on KubeVirt with KubeVirtBMC](https://www.cncf.io/blog/2026/11/30/leaving-vsphere-behind-rebuilding-a-2500-vm-test-lab-on-kubevirt-with-kubevirtbmc/)
*Mon, 30 No*

One of KubeVirtBMC&#8217;s adopters rebuilt its 2,500-VM test lab on CNCF projects: Kubernetes as the platform, KubeVirt to run the VMs, and Metal3 to provision and manage them over IPMI, with cert-manager and Helm handling certificates...

---

## Aggiornamento 2026-11-25

### [Prove your AI agent guardrails work](https://www.docker.com/blog/prove-your-ai-agent-guardrails-work/)
*Wed, 25 No*

Coding agents can reach more than their task needs. See how Docker AI Governance controls network, filesystem, credential, and MCP access, then test it.

---
### [🚀 The story behind “Drone 2”: My KubeCon + CloudNativeCon North America 2026 keynote](https://www.cncf.io/blog/2026/11/25/%f0%9f%9a%80-the-story-behind-drone-2-my-kubecon-cloudnativecon-north-america-2026-keynote/)
*Wed, 25 No*

An open source adventure featuring Kubernetes, agent-substrate, kagent, AI agents, drones, and more! Just 30 seconds before going live for the KubeCon + CloudNativeCon NA 2026 closing keynote, “Cloud Native Without Limits: What Can AI Agents...

---

## Aggiornamento 2026-11-24

### [GitLab Dedicated: A go-live guide](https://about.gitlab.com/blog/gitlab-dedicated-a-go-live-guide/)
*2026-11-24*

GitLab Dedicated is a single-tenant SaaS solution that is fully isolated, deployed in your preferred AWS cloud region, and hosted and maintained by GitLab. GitLab Dedicated and compliance covers why regulated organ...

---

## Aggiornamento 2026-11-23

### [Kubernetes v1.38 Sneak Peek](https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/)
*Mon, 23 No*

As we get closer to the release date for Kubernetes v1.38, the project develops and matures,
features may be deprecated, removed, or replaced with better ones for the project's overall health.
This blog post outlines some of the planned changes for the Kubernetes v1.38 release that the
release...

---

## Aggiornamento 2026-11-21

### [Java4Shell: GitLab helps find and remediate a critical Java flaw](https://about.gitlab.com/blog/java4shell-critical-java-flaw-how-gitlab-helps/)
*2026-11-20*

GitLab has internally assessed the impact of Java4Shell, and concluded it is not exploitable in GitLab-managed infrastructure. Exploitation requires a specific combination of conditions, which we confirmed are not present in our production environment. A single component was found ...

---
### [How to support your app on Kubernetes environments you don’t control](https://www.cncf.io/blog/2026/11/19/how-to-support-your-app-on-kubernetes-environments-you-dont-control/)
*Thu, 19 No*

Running an application in Kubernetes is one thing, but supporting that application in Kubernetes environments your customers run is something else entirely. You don’t control the cluster configuration, its upgrade schedule, the surrounding tooling, or the...

---
### [Your runtime security tool is not your baseline: Silos dressed as autonomy in cloud native teams](https://www.cncf.io/blog/2026/11/16/your-runtime-security-tool-is-not-your-baseline-silos-dressed-as-autonomy-in-cloud-native-teams/)
*Tue, 17 No*

A deadline creates pressure, and a team decides to solve its part of the problem directly. I once saw this play out in a Kubernetes security initiative. The team had capable engineers, a clear objective and...

---

## Aggiornamento 2026-11-20

### [Agentic engineering with GitLab and your local agent: A walkthrough](https://about.gitlab.com/blog/agentic-engineering-walkthrough/)
*2026-11-18*

You can build an agentic engineering environment to drive greater automation throughout your workflow. How? Start in the harness you already use and connect to GitLab Duo Agent Platform once with a skill. Longer, rep...

---

## Aggiornamento 2026-11-20

### [Cut your vulnerability backlog with agentic remediation](https://about.gitlab.com/blog/gitlab-agentic-remediation/)
*2026-11-19*

Vulnerability backlogs are growing faster than teams can clear them. AI writes more code and finds more flaws, while fixes still move at human speed. NIST’s National Vulnerability Database has already published twice as many CVEs in 2026 as in all of 2025, and ceased enriching most CVEs this p...

---
### [Duo Agent Platform now does up to 2x more per GitLab Credit](https://about.gitlab.com/blog/duo-agent-platform-does-more-per-gitlab-credit/)
*2026-11-19*

GitLab Duo Agent Platform has become more efficient in how it uses the underlying models offered through GitLab. That includes all the latest models from Anthropic, OpenAI, Google, and GitLab-hosted open-weight models.And, we’re passing the savings to you.Each task you give to ag...

---
### [The best way to use your coding agents with GitLab](https://about.gitlab.com/blog/coding-agents-with-gitlab/)
*2026-11-19*

Say you and your team already use Claude Code, Codex, Cursor, Devin, or OpenCode to write code. Maybe even more than one of them.What happens next depends on everyone’s personal setup.Some have their agent review changes, watch CI pipelines and security checks, with a different a...

---

## Aggiornamento 2026-11-19

### [Rotate a leaked GitLab token and let GitLab Duo fix the code](https://about.gitlab.com/blog/secret-detection-token-rotate-and-fix/)
*2026-11-19*

Secret detection alerts you when an active personal access token (PAT) is exposed in your default branch. Acting on that finding is harder: revoking the token breaks dependent pipelines, and replacing it safely takes several manual steps. While the finding waits in your vulnerability report, t...

---
### [Turn Slack conversations into trusted software, faster](https://about.gitlab.com/blog/gitlab-slack-integration-for-software-factory/)
*2026-11-19*

Most software starts as a conversation: a customer requests a new capability, a product manager weighs it against the roadmap, an engineer checks feasibility, and a security lead asks what it touches.Then someone has to turn it into work. They reread the thread, retype the decisions int...

---
### [Keep recurring work moving with scheduled automations](https://about.gitlab.com/blog/gitlab-scheduled-automations/)
*2026-11-19*

Every engineering team has work that needs regular attention, like triaging new issues or investigating incidents. Among DevSecOps professionals using AI tools, 43% say automating repetitive tasks has created the most efficiency, according to GitLab’s <a href="https://about.gitlab.com/resource...

---

## Aggiornamento 2026-11-19

### [Docker patches Java4Shell and the NGINX HTTP/2 with Docker Hardened Images](https://www.docker.com/blog/docker-patches-java4shell-and-the-nginx-http-2-with-docker-hardened-images/)
*Thu, 19 No*

Docker publishes fixed images for both Java4Shell and the NGINX HTTP/2 in the Docker Hardened Images (DHI) catalog.

---
### [Meet the New Docker: Built to Run on Trust](https://www.docker.com/blog/meet-the-new-docker-built-to-run-on-trust/)
*Thu, 19 No*

Docker launches a new brand built on trust. Learn why Docker is evolving for AI agents, what stays the same, and how to run agents securely with Docker.

---
### [The recommended GitLab configuration for agentic engineering](https://about.gitlab.com/blog/recommended-config-for-agentic-engineering/)
*2026-11-18*

Agents keep getting better at more than drafting code. Teams already use them to move work through review, repair pipelines, and push changes toward merge. That speed only helps if every change is based on the software lifecycle context that lives in a unified platform and still passes the sam...

---

## Aggiornamento 2026-11-18

### [The Trust Layer: Securing Agentic AI with Docker AI Governance](https://www.docker.com/blog/agentic-ai-security-docker-governance/)
*Wed, 18 No*

Learn how Docker AI Governance secures agentic AI with sandbox policies, MCP tool governance, and audit visibility to support controlled AI agent workflows.

---
### [GitLab Transcend Hackathon: Meet the 'Life After Code' winners](https://about.gitlab.com/blog/gitlab-transcend-hackathon-life-after-code/)
*2026-11-18*

Code generation is the easy part now. The hard part is everything that comes after it: getting software from a working change to running in production. That’s the problem we put to the community in the Transcend Hackathon: “Life after code, the path to production at the speed of imagination”.<...

---
### [Optimizing Kubernetes admission control: Where Kyverno’s CEL admission cost actually goes](https://www.cncf.io/blog/2026/11/18/optimizing-kubernetes-admission-control-where-kyvernos-cel-admission-cost-actually-goes/)
*Wed, 18 No*

Kyverno&#8217;s CEL (Common Expression Language)-based engines exist to evaluate policy expressions. So when we profiled the admission path, we expected to find the bulk of the cost in CEL evaluation. It was not there. About 86%...

---

## Aggiornamento 2026-11-17

### [Is your OpenTelemetry pipeline becoming a performance bottleneck?](https://www.cncf.io/blog/2026/11/17/is-your-opentelemetry-pipeline-becoming-a-performance-bottleneck/)
*Tue, 17 No*

At Cloud Native Days Austria 2026, I presented a talk called How to Defeat OTel’s Silent Killer: The Performance Overhead, exploring a problem that is easy to overlook when building observability pipelines: the cost of collecting...

---

## Aggiornamento 2026-11-17

### [Scheduling the removal of the kube-proxy IPVS backend](https://kubernetes.io/blog/2026/11/16/ipvs-removal/)
*Mon, 16 No*

The ipvs backend for kube-proxy was an experiment in providing a
service proxy implementation with better performance than the
iptables backend. While it succeeded in that goal, the kernel IPVS
API has turned out to be a bad match for the Kubernetes Services API,
and ...

---
### [Building the Agent Host Protocol for sessions that continue across devices](https://github.blog/engineering/engineering-principles/building-the-agent-host-protocol-for-sessions-that-continue-across-devices/)
*Tue, 17 No*

Discover how we built the open Agent Host Protocol to keep your agent sessions accessible across editors, apps, phones, and the cloud.
The post Bu...

---
### [What CISA’s new cyber strategy means for how you ship software](https://about.gitlab.com/blog/cisa-2030-cyber-strategy/)
*2026-11-17*

On October 26, 2026, the Cybersecurity and Infrastructure Security Agency released CISA 2030: Defend, Harden, Prevail, three pillars of a four-year strategy for securing the nation’s critical infrastructure. The focus is on operational t...

---

## Aggiornamento 2026-11-16

### [Give sandboxed agents live web access with the Firecrawl kit for Docker Sandboxes](https://www.docker.com/blog/docker-sandboxes-firecrawl-web-access/)
*Mon, 16 No*

Give AI coding agents live web access with the Firecrawl kit for Docker Sandboxes. Learn to search, scrape, and crawl websites with network controls.

---

## Aggiornamento 2026-11-12

### [Donating KubeRay to CNCF](https://www.cncf.io/blog/2026/11/10/donating-kuberay-to-cncf/)
*Tue, 10 No*

The PARK stack (PyTorch, AI models, Ray, and Kubernetes) is emerging as the de facto open source standard for production AI. Within that stack, KubeRay has become the bridge connecting scalable AI applications built on Ray...

---
### [CNCF Hits Major Milestones with Global Community Growth, Record Industry Investment and a New Generation of Projects to Build AI Systems in Production](https://www.cncf.io/announcements/2026/11/10/cncf-hits-major-milestones-with-global-community-growth-record-industry-investment-and-a-new-generation-of-projects-to-build-ai-systems-in-production/)
*Tue, 10 No*

New Sandbox projects, including Agent Substrate and OpenShell, expand CNCF’s portfolio to 231 projects as the community adds over 5.5 million cloud native developers in 12 months, welcomes eight Platinum memberships and brings together 82,000 attendees...

---

## Aggiornamento 2026-11-12

### [Turn Jira tickets into GitLab merge requests with Duo Agent Platform](https://about.gitlab.com/blog/jira-ticket-to-gitlab-mr-with-duo-agent-platform/)
*2026-11-12*

Many teams plan in Jira and ship in GitLab. Even if you already use GitLab Duo Agent Platform, you still open Jira to read each ticket, copy it into an agent for implementation, and report the merge request back.This tutorial shows you how to remove that handoff. You add a Jira agent to...

---
### [CNCF Recognizes Cloud Native Champions in 2026 Community Awards](https://www.cncf.io/announcements/2026/11/12/cncf-recognizes-cloud-native-champions-in-2026-community-awards/)
*Thu, 12 No*

Annual awards honor leaders, maintainers, and documentarians building open source infrastructure Key Highlights KUBECON + CLOUDNATIVECON NORTH AMERICA, SALT LAKE CITY – November 12, 2026 – The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems...

---
### [Gang scheduling and topology-aware placement for AI training in Kubernetes](https://www.cncf.io/blog/2026/11/12/gang-scheduling-and-topology-aware-placement-for-ai-training-in-kubernetes/)
*Thu, 12 No*

Distributed AI training workloads impose complex scheduling requirements that Kubernetes&#8217;s built-in scheduler can&#8217;t meet. Kubernetes schedules pods individually and independently, but distributed training introduces two requirements that break this model: Pods must land on hardware wi...

---

## Aggiornamento 2026-11-11

### [How to prevent leaks from Claude Code's 'Don't ask again' file](https://about.gitlab.com/blog/prevent-leaks-from-claude-code-dont-ask-again-file/)
*2026-11-11*

This guide details how to find and remove secrets that were inadvertently committed to projects and repositories hosted on GitLab. We’ve confirmed that GitLab’s own infrastructure secrets are protected.In Claude Code, Anthropic’s coding agent, a...

---
### [OpenShell on Kubernetes: A guide for platform engineers](https://www.cncf.io/blog/2026/11/11/openshell-on-kubernetes-a-guide-for-platform-engineers/)
*Wed, 11 No*

What OpenShell is AI agents do more than call APIs. They run shells, install packages, read files, and open network connections. Often they act on text they pulled from the internet a minute earlier. So every...

---
### [CNCF and SlashData Report Finds Platform Engineering Strategies Are Shaping AI Infrastructure Adoption](https://www.cncf.io/announcements/2026/11/10/cncf-and-slashdata-report-finds-platform-engineering-strategies-are-shaping-ai-infrastructure-adoption/)
*Tue, 10 No*

Latest research finds 54% of developers with independently managed tooling use hybrid approaches for AI workflows, compared to just 5% at organizations building custom internal platforms Key Highlights: SALT LAKE CITY – KubeCon + CloudNativeCon North...

---

## Aggiornamento 2026-11-11

### [Introducing CNCF User Groups: Long-lived homes for End User collaboration](https://www.cncf.io/blog/2026/11/11/introducing-cncf-user-groups-long-lived-homes-for-end-user-collaboration/)
*Wed, 11 No*

The CNCF End User Community is launching its User Group Program at KubeCon + CloudNativeCon North America. These are long-lived groups, each built around an industry vertical or problem domain, that serves the common need of...

---
### [Meta Wins CNCF End User Case Study Contest for Accelerating AI Infrastructure Deployments From Hours to Minutes](https://www.cncf.io/announcements/2026/11/11/meta-wins-cncf-end-user-case-study-contest-for-accelerating-ai-infrastructure-deployments-from-hours-to-minutes/)
*Wed, 11 No*

Using Argo CD and Kargo, Meta is building a GitOps platform to streamline application delivery across 100 Kubernetes clusters supporting AI research and inference Key Highlights SALT LAKE CITY – KubeCon + CloudNativeCon North America 2026...

---
### [CNCF Welcomes Adyen as Platinum End User Member to Advance Open Source Financial Infrastructure](https://www.cncf.io/announcements/2026/11/11/cncf-welcomes-adyen-as-platinum-end-user-member-to-advance-open-source-financial-infrastructure/)
*Wed, 11 No*

Operating over 100 Kubernetes clusters across €1.39T in volume, Adyen brings production-scale fintech expertise to CNCF governance and open source projects Key Highlights KUBECON + CLOUDNATIVECON NORTH AMERICA, SALT LAKE CITY – November 11, 2026 –...

---

## Aggiornamento 2026-11-10

### [CNCF Welcomes Vultr as a Platinum Member to Advance Open and Sovereign Cloud Infrastructure for AI](https://www.cncf.io/announcements/2026/11/10/cncf-welcomes-vultr-as-a-platinum-member-to-advance-open-and-sovereign-cloud-infrastructure-for-ai/)
*Tue, 10 No*

Upgrade extends Vultr’s 5-year history with CNCF and expands its voice in shaping open interoperability for AI factory infrastructure at global scale Key Highlights KUBECON + CLOUDNATIVECON NORTH AMERICA, SALT LAKE CITY – November 10, 2026–...

---
### [CNCF and SlashData Report Finds Cloud Native Developers Are More AI-Ready, Global Population Surpasses 21 Million](https://www.cncf.io/announcements/2026/11/10/cncf-and-slashdata-report-finds-cloud-native-developers-are-more-ai-ready-global-population-surpasses-21-million/)
*Tue, 10 No*

New research released finds 75% of cloud native developers use AI coding tools, compared to 55% of non-cloud native developer peers Key Highlights: SALT LAKE CITY – KubeCon + CloudNativeCon North America – Nov. 10, 2026...

---
### [CNCF Welcomes Qualcomm Upgrade to Gold Membership to Advance AI Infrastructure Across the Edge-to-Cloud Continuum](https://www.cncf.io/announcements/2026/11/10/cncf-welcomes-qualcomm-upgrade-to-gold-membership-to-advance-ai-infrastructure-across-the-edge-to-cloud-continuum/)
*Tue, 10 No*

Key Highlights KubeCon + CloudNativeCon North America, SALT LAKE CITY, UT – November 10, 2026 – The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems for cloud native software, today announced that Qualcomm Technologies has...

---

## Aggiornamento 2026-11-10

### [CNCF Welcomes Twelve New Members as Organizations Look to Run AI Agents on Open, Sovereign Infrastructure](https://www.cncf.io/announcements/2026/11/10/cncf-welcomes-twelve-new-members-as-organizations-look-to-run-ai-agents-on-open-sovereign-infrastructure/)
*Tue, 10 No*

Organizations join the cloud native community to strengthen security, visibility, and control for production AI Key Highlights KUBECON + CLOUDNATIVECON NORTH AMERICA, SALT LAKE CITY – November 10, 2026 – The Cloud Native Computing Foundation® (CNCF®),...

---
### [CNCF Welcomes CoreWeave as a Platinum Member to Further Open Source AI Infrastructure](https://www.cncf.io/announcements/2026/11/10/cncf-welcomes-coreweave-as-a-platinum-member-to-further-open-source-ai-infrastructure/)
*Tue, 10 No*

Investment underscores CoreWeave&#8217;s continued push to build open, cloud native infrastructure for production AI at scale Key Highlights SAN FRANCISCO — November 10, 2026 — The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems for...

---
### [Open Cluster Management (OCM) becomes a CNCF Incubating Project](https://www.cncf.io/blog/2026/11/10/open-cluster-management-ocm-becomes-a-cncf-incubating-project/)
*Tue, 10 No*

The CNCF Technical Oversight Committee (TOC) voted to accept Open Cluster Management as a CNCF incubating project. Open Cluster Management is an open source project that simplifies the management of Kubernetes clusters across cloud, on-premises, and...

---

## Aggiornamento 2026-11-09

### [How to design a decision-grade pilot for agentic AI](https://about.gitlab.com/blog/how-to-develop-a-decision-grade-ai-pilot/)
*2026-11-09*

Agentic AI changes the nature of a technology evaluation. When an AI system only generates an answer, a person reviews the output and decides whether to use it. An agent goes further: It gathers context, selects tools, makes decisions, and executes a sequence of actions across the software dev...

---
### [New research: Virtual machines remain central to cloud native infrastructure as AI workloads evolve](https://www.cncf.io/blog/2026/11/09/new-research-virtual-machines-remain-central-to-cloud-native-infrastructure-as-ai-workloads-evolve/)
*Mon, 09 No*

A Linux Foundation Research study, sponsored by CNCF and Broadcom, explores how organizations are using virtual machines alongside containers, and the growing importance of workload isolation for AI. Cloud native infrastructure continues to evolve as organizations...

---
### [Run Linux applications in hypervisor-isolated micro-VMs with Hyperlight](https://www.cncf.io/blog/2026/11/09/run-linux-applications-in-hypervisor-isolated-micro-vms-with-hyperlight/)
*Mon, 09 No*

More and more cloud native systems run code nobody on the team wrote: the Python an AI agent generated a second ago, or a plugin a customer just uploaded. Each of them needs a boundary between...

---

## Aggiornamento 2026-11-07

### [We organized Sustainability Month. Here’s what we learned. 🌱](https://www.cncf.io/blog/2026/11/07/we-organized-sustainability-month-heres-what-we-learned-%f0%9f%8c%b1/)
*Sat, 07 No*

What do Kubernetes resource allocation, eBPF, carbon observability, and GPUs have in common? Quite a lot, actually. Especially when you start looking at them through the lens of environmental sustainability. This October, we brought these conversations...

---

## Aggiornamento 2026-11-06

### [Docker Sandboxes vs. Containers: Choosing the Right Isolation for AI Agents](https://www.docker.com/blog/docker-sandboxes-vs-containers/)
*Fri, 06 No*

A container shares the host kernel. Docker Sandboxes are microVMs with their own kernel and private Docker Engine. See how they differ and when to use each.

---
### [The Pentagon wants to know who checks code when AI writes it](https://about.gitlab.com/blog/department-of-war-instruction-for-ai-generated-code/)
*2026-11-06*

The Department of War now treats AI-generated code as unverified until it’s proven otherwise. DoW Instruction 8430.01, “Accelerated Mission Software,” took effect September 8, 2026, and is the depar...

---

## Aggiornamento 2026-11-05

### [Docker + ActiveState Extending Secure Defaults to the Packages Developers Install](https://www.docker.com/blog/docker-activestate-trusted-content/)
*Thu, 05 No*

Docker partners with ActiveState to continue to provide one standard for trusted content across everything you and your teams build on.

---
### [CNCF Score project improved its security posture by joining the Docker-Sponsored Open Source Program](https://www.docker.com/blog/cncf-score-project-improved-its-security-posture-by-joining-the-docker-sponsored-open-source-program/)
*Thu, 05 No*

See how CNCF Score improved container security with Docker Scout, Hardened Images, and the Docker-Sponsored Open Source Program.

---

## Aggiornamento 2026-11-04

### [OpenShell on Kubernetes: A guide for platform engineers](https://www.cncf.io/blog/2026/11/04/openshell-on-kubernetes-a-guide-for-platform-engineers/)
*Wed, 04 No*

What OpenShell is AI agents do more than call APIs. They run shells, install packages, read files, and open network connections. Often they act on text they pulled from the internet a minute earlier. So every...

---

## Aggiornamento 2026-11-03

### [OpenKruise Agents v0.6.0: Leaping ahead in agent Sandbox security and automation](https://www.cncf.io/blog/2026/11/03/openkruise-agents-v0-6-0-leaping-ahead-in-agent-sandbox-security-and-automation/)
*Tue, 03 No*

About OpenKruise Agents OpenKruise Agents is a sub-project of OpenKruise, the CNCF open-source application automation and workload orchestration project. It provides full lifecycle management for Agent Sandboxes running at scale on Kubernetes, together with a complete...

---

## Aggiornamento 2026-11-02

### [The Linkerd Story: The people Behind The Service Mesh — A new documentary premieres at KubeCon + CloudNativeCon North America 2026](https://www.cncf.io/blog/2026/11/02/the-linkerd-story-the-people-behind-the-service-mesh-a-new-documentary-premieres-at-kubecon-cloudnativecon-north-america-2026/)
*Mon, 02 No*

Join CNCF and Buoyant on November 9 in Salt Lake City for the premiere of a new documentary celebrating a decade of Linkerd, the evolution of service mesh technology, and the people who helped make it...

---

## Aggiornamento 2026-11-02

### [The Ecosystem is the Answer: Docker, the Blueprint Alliance, and the Importance of Collaboration in the Agentic Era](https://www.docker.com/blog/docker-blueprint-alliance-agent-baseline/)
*Mon, 02 No*

Docker is a founding member of the Blueprint Alliance, a 12-company reference architecture for securing AI agents, built around four governance questions.

---
### [Where should your code live in a Docker Sandbox?](https://www.docker.com/blog/docker-sandbox-code-checkout-workflows/)
*Mon, 02 No*

Docker Sandboxes support three ways to organize an agent’s code: shared mounts, Git worktrees, and clone mode. Here’s how to choose between them.

---
### [10 questions to ask any software vendor about sovereignty](https://about.gitlab.com/blog/10-questions-to-ask-any-software-vendor-about-sovereignty/)
*2026-11-02*

Sovereignty is moving from buzzword to buying criterion. The European Commission’s proposed Cloud and AI Development Act ...

---

## Aggiornamento 2026-10-31

### [OpenTelemetry-powered distributed tracing and Kubernetes events in OpenChoreo](https://www.cncf.io/blog/2026/10/27/opentelemetry-powered-distributed-tracing-and-kubernetes-events-in-openchoreo/)
*Tue, 27 Oc*

Getting code from a developer’s editor into production means building it, testing it, deploying it, and then understanding how it behaves once it’s running. Internal Developer Platforms (IDPs) promise a “golden path” through all of that,...

---
### [Distributed tracing for CI pipelines without touching a single workflow file](https://www.cncf.io/blog/2026/10/21/distributed-tracing-for-ci-pipelines-without-touching-a-single-workflow-file-2/)
*Wed, 21 Oc*

You&#8217;ve probably felt this one: GitHub Actions usage creeps up across your org, and your actual visibility into it doesn&#8217;t keep pace. Which workflows are slow? Which are flaky? How long are jobs sitting queued for...

---

## Aggiornamento 2026-10-30

### [KubeCon + CloudNativeCon NA 2026: End User TAB recommendations and tips](https://www.cncf.io/blog/2026/10/29/kubecon-cloudnativecon-na-2026-end-user-tab-recommendations-and-tips/)
*Fri, 30 Oc*

KubeCon + CloudNativeCon NA 2026 in Salt Lake City will bring the cloud native community together with projects, vendors and end users in what is one of the largest open source events. In this post, we...

---

## Aggiornamento 2026-10-29

### [GitLab Orbit: Find vulnerability blast radius without the manual hunt](https://about.gitlab.com/blog/find-vulnerability-blast-radius-with-gitlab-orbit/)
*2026-10-29*

A critical vulnerability needs a fix and a map. The fix is usually fast. Finding where the vulnerable component lives, who owns it, and whether it's exposed to the Internet is what costs you time. Most security teams piece that answer together from scanner reports, spreadsheets, and a Slack th...

---
### [What happens when vulnerabilities are discovered faster than you can fix them?](https://about.gitlab.com/blog/security-at-machine-speed/)
*2026-10-28*

We're entering a new era of application security. Frontier AI models are uncovering complex flaws that traditional tools overlooked, and attackers are using the same models to exploit them faster. Remediation isn't keeping pace: Verizon's 2026 Data Breach Investigations Report (DBIR) measures ...

---

## Aggiornamento 2026-10-29

### [From Working Group to SIG Architecture: spotlight on AI Conformance](https://kubernetes.io/blog/2026/10/29/sig-arch-ai-conformance-2026/)
*Thu, 29 Oc*

In this SIG Architecture spotlight we talked with Janet Kuo (Google)
and Yuan Tang (Red Hat) about the journey of AI Conformance in
Kubernetes, from the initial <a href="https://github.com/kubernetes/commu...

---
### [Coding Agent Horror Stories: The CVE That Did Not Exist](https://www.docker.com/blog/coding-agent-horror-stories-the-cve-that-did-not-exist/)
*Thu, 29 Oc*

An AI code review agent invented a CVE and recommended dangerous fixes. Learn how Docker Sandboxes contain agents and why their output needs verification.

---
### [GitLab Orbit is GA: Higher agent accuracy, lower token cost](https://about.gitlab.com/blog/gitlab-orbit-ga/)
*2026-10-29*

An agent’s true cost isn’t only the tokens it burns. It’s the review that calls your code “safe to merge” after seeing the diff, but without any context on the pipeline. We call that artificial confidence, not artificial intelligence. Agents guess because code is all they can see; they can’t s...

---

## Aggiornamento 2026-10-28

### [Win the Agentic Era, Together: Introducing the Docker Navigator Partner Program](https://www.docker.com/blog/docker-navigator-partner-program/)
*Wed, 28 Oc*

Docker is launching the Navigator Partner Program, with three tiers, co-selling benefits, and a new incentive for every registered AI governance deal.

---

## Aggiornamento 2026-10-27

### [Over 500 Golden Kubestronauts: The evolving standard for cloud native mastery](https://www.cncf.io/blog/2026/10/27/over-500-golden-kubestronauts-the-evolving-standard-for-cloud-native-mastery/)
*Tue, 27 Oc*

Since launching the Kubestronaut program at KubeCon Paris in 2024, the community has grown faster than expected. Today, more than 570 professionals have reached an even higher bar: Golden Kubestronaut status. Becoming a standard Kubestronaut is...

---

## Aggiornamento 2026-10-27

### [Announcing the Workload Conformance Working Group](https://kubernetes.io/blog/2026/10/27/announcing-workload-conformance-wg/)
*Tue, 27 Oc*

We are excited to announce that the Kubernetes community now has a Workload Conformance Working Group.
The working group is writing a shared standard for how <a href="https://kubernetes.io/docs/concept...

---
### [Extend GitLab Duo Agent Platform into your business systems](https://about.gitlab.com/blog/extend-gitlab-duo-agent-platform-into-your-business-systems/)
*2026-10-27*

Developers mostly use GitLab Duo Agent Platform where they already work: the IDE, merge requests, and issues. But DevSecOps teams also support the business systems the rest of the company runs on, and those systems break too.In Salesforce, for example, when a validation fails, a callout...

---
### [Pillow CVE-2026-112900: How to find and fix it with GitLab](https://about.gitlab.com/blog/pillow-cve-find-and-fix-with-gitlab/)
*2026-10-26*

GitLab is not affected by CVE-2026-112900 or the other vulnerabilities fixed in Pillow 13.0.0. GitLab products do not include the Pillow library, and our Security team has found no evidence of impact to GitLab-managed infrastructure. GitLab.com, GitLab Self-Managed, and Git...

---

## Aggiornamento 2026-10-26

### [PHP2Shell and eMudhra Patched](https://www.docker.com/blog/php2shell-and-emudhra-patched/)
*Fri, 23 Oc*

PHP2Shell and the eMudhra certificate compromise landed in the same week. Docker published a fixed PHP image within 24 hours and rebuilt the trust store across the catalog.

---

## Aggiornamento 2026-10-23

### [Security Update on PHP2Shell: Impact for Docker Customers](https://www.docker.com/blog/security-update-on-php2shell-impact-for-docker-customers/)
*Thu, 22 Oc*

On Tuesday, October 20, 2026, Docker began tracking two critical vulnerabilities in PHP, CVE-2026-109618 and CVE-2026-109619, commonly known as PHP2Shell.

---
### [PHP2Shell: GitLab helps find and remediate critical PHP flaws](https://about.gitlab.com/blog/gitlab-helps-remediate-critical-php-flaws/)
*2026-10-22*

GitLab is not affected by PHP2Shell (CVE-2026-109618 and CVE-2026-109619). The GitLab application is not written in PHP and does not run it to serve web requests, and our Security team has found no evidence of impact to GitLab-managed infrastructure. GitLab.com, GitLab Self-Managed...

---
### [Multi-tenant GPU Kubernetes on simulated hardware with Kamaji and HAMi](https://www.cncf.io/blog/2026/10/23/multi-tenant-gpu-kubernetes-on-simulated-hardware-with-kamaji-and-hami/)
*Fri, 23 Oc*

GPU teams usually face a bad trade-off. Give every team its own Kubernetes cluster and you pay for a control plane per team. Put everyone in one shared cluster and you get weak isolation. Either way,...

---

## Aggiornamento 2026-10-22

### [ActiveState Partners with Docker to Secure the Open Source in Enterprise Containers](https://www.docker.com/blog/docker-activestate-partnership/)
*Thu, 22 Oc*

Container security spans the image, build, and runtime. See the practical steps that shrink your attack surface and keep vulnerabilities out of production.

---

## Aggiornamento 2026-10-21

### [Your Agent Runs in a Docker Sandbox. Now It Can Join a Team.](https://www.docker.com/blog/band-ai-agents-docker-sandboxes/)
*Wed, 21 Oc*

Run AI agents in Docker Sandboxes with BAND AI. Learn how to connect isolated agents, collaborate across environments, and manage access securely.

---
### [From baseline to Secure Software Factory: securing the systems that build your software](https://www.docker.com/blog/from-baseline-to-secure-software-factory-securing-the-systems-that-build-your-software/)
*Wed, 21 Oc*

In July, Docker, Snyk and Keycard published Agent Baseline, an open, vendor-neutral reference architecture that defines security outcomes for running AI agents in the enterprise. It grew out of conversations with industry leaders who want to adopt agents more broadly but need answers to three que...

---
### [The bridge to agent-scale Git infrastructure](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/)
*Wed, 21 Oc*

We moved a copy of 99.99999% of GitHub's repositories to Azure. Here's how per-reference quorums will bring over the rest, and how object storage lets reads scale independently.
The post <a href="https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-inf...

---

## Aggiornamento 2026-10-21

### [Uncover the business logic vulnerabilities SAST scanners miss](https://about.gitlab.com/blog/gitlab-business-logic-security-analyzer/)
*2026-10-20*

Broken object-level authorization ranks first on the OWASP API Security Top 10, and OWASP says that traditional static application secu...

---
### [Before you evaluate an AI SRE, give your existing agent context](https://www.cncf.io/blog/2026/10/21/before-you-evaluate-an-ai-sre-give-your-existing-agent-context/)
*Wed, 21 Oc*

If you&#8217;re evaluating AI SRE products, you probably own most of one already. The coding agent your engineers use, whether that&#8217;s Claude Code, Codex or Cursor, can already investigate a Kubernetes cluster. What it usually lacks...

---

## Aggiornamento 2026-10-20

### [Redesign how your team ships software with AI agents](https://about.gitlab.com/blog/redesign-how-your-team-ships-software-with-ai-agents/)
*2026-10-20*

AI agents are sending more and more code into review queues built for human-paced work. A coding assistant can speed up code writing, but it can’t show you whether review, security checks, and release approvals can keep pace with all that extra code. AI-native engineering — the practi...

---
### [AI Governance: One view of agent activity](https://about.gitlab.com/blog/ai-governance-dashboard/)
*2026-10-20*

AI coding agents are writing and changing code, from GitLab Duo Agent Platform agents to externally connected agents like Claude Code, Cursor, and Codex. You are accountable for what those agents do, yet most of their activity stays invisible: which agents ran, who used them, and what they tou...

---

## Aggiornamento 2026-10-19

### [Three developer tasks worth handing to an agent](https://about.gitlab.com/blog/three-developer-tasks-worth-handing-to-an-agent/)
*2026-10-19*

You already have an AI assistant. It completes your code, explains code you didn’t write, and maybe even drafts a whole feature while you sip your coffee. An agent on GitLab picks up where your editor stops.The AI in your editor only knows what's open in your editor. It doesn't know tha...

---
### [Building AI security in the open](https://about.gitlab.com/blog/gitlab-joins-open-secure-ai-alliance/)
*2026-10-19*

When code becomes abundant trust becomes scarce.That is the argument GitLab CEO Bill Staples made in his recent essay: AI is collapsing the cost of producing software, and everything around production, including c...

---
### [How AI workloads are reshaping Kubernetes autoscaling](https://www.cncf.io/blog/2026/10/19/how-ai-workloads-are-reshaping-kubernetes-autoscaling/)
*Mon, 19 Oc*

Kubernetes has quietly run much of the world’s containerized software on a division of labor between two control loops that rarely had to talk to each other. The scheduler places each pod on a node that...

---

## Aggiornamento 2026-10-17

### [Carbon as a first-class signal: Bringing software carbon intensity to OpenTelemetry](https://www.cncf.io/blog/2026/10/15/carbon-as-a-first-class-signal-bringing-software-carbon-intensity-to-opentelemetry/)
*Thu, 15 Oc*

At Observability Summit Europe 2026 in Prague, I presented a keynote titled Carbon as a First-Class Signal: Designing a Standard for OpenTelemetry. The talk explored how Software Carbon Intensity (SCI) could become part of cloud-native observability...

---
### [Extending Kubernetes policy enforcement to runtime security for AI workloads](https://www.cncf.io/blog/2026/10/15/extending-kubernetes-policy-enforcement-to-runtime-security-for-ai-workloads/)
*Thu, 15 Oc*

Nirmata created Kyverno and donated it to the CNCF in 2020. Kyverno is now a graduated CNCF project and is widely used for enforcing and automating configuration security and best practices.&#160; However, admission control answers one...

---

## Aggiornamento 2026-10-16

### [From Containers to Sandboxes: Developer Trust in the Agentic Era](https://www.docker.com/blog/stack-overflow-survey-2026-ai-agent-trust/)
*Fri, 16 Oc*

The 2026 Stack Overflow Developer Survey shows only 7% of developers trust AI output for important decisions. Here’s what that means for running agents safely.

---
### [Unblock agentic software delivery with governed code review](https://about.gitlab.com/blog/gitlab-code-review/)
*2026-10-15*

AI agents have changed how much code a team can produce in a day. Review queues haven’t kept up, and delivery stalls while changes wait for a closer look. The usual workarounds (reminders, reviewer rotations, assigning a team) buy a little time and then burn people out.Client-side revie...

---
### [Deploying, maintaining, and migrating production n8n on EKS](https://www.cncf.io/blog/2026/10/16/deploying-maintaining-and-migrating-production-n8n-on-eks/)
*Fri, 16 Oc*

n8n is easy to try and harder to run under production traffic. A single container with SQLite works great for a quick demo. Production is a different story entirely. You need workers, webhook processors, PostgreSQL, Redis,...

---

## Aggiornamento 2026-10-16

### [GitLab Secrets Manager: Govern secrets like your code](https://about.gitlab.com/blog/secrets-manager-ga/)
*2026-10-15*

Credentials often start in an engineer's local dev environments, then get copied into unscoped CI/CD variables to keep pipelines running. Stored there as a raw value rather than a reference to a scoped secret, a signing key reaches every job in the pipeline — compromised or not.Standing...

---
### [Get every merge request in front of the right reviewer, faster](https://about.gitlab.com/blog/recommend-reviewers-flow/)
*2026-10-15*

The code is written. Now who reviews it?The volume of code has never been greater, but delivery hasn’t kept pace. At Meta, code changes on internal platforms grew 220% year over year, while changes that reached users as new features grew only 36% (<a href="https://www.r...

---
### [Connect your agents to your software lifecycle with the GitLab MCP server](https://about.gitlab.com/blog/mcp-server-ga/)
*2026-10-15*

Agents are working across your team's software development lifecycle, but most still operate as separate tools, leaving the context, handoffs, and permissions for your team to stitch together. When your agents use APIs for these disparate tools, they often guess at endpoints and use up their c...

---

## Aggiornamento 2026-10-15

### [Why Is My Kubernetes Job Still Pending? Tracing Kueue Admission with Headlamp](https://kubernetes.io/blog/2026/10/14/tracing-kueue-admission-with-headlamp/)
*Wed, 14 Oc*

You submit a Kubernetes Job and
wait for its Pods to appear. A minute passes. Then another. The Job is still suspended, there are no
application logs, and there may not even be a Pod to inspect.
In a cluster ma...

---
### [Harbor + Docker Sandboxes: Run Safe, Reproducible Agent Evals](https://www.docker.com/blog/harbor-docker-sandboxes-run-safe-reproducible-agent-evals/)
*Wed, 14 Oc*

Harbor can now run every eval task in Docker Sandboxes Docker Sandboxes are MicroVM environments to run agents like Claude Code, Codex, Cursor, and more safely With Sandboxes, define custom network policies for fair, reproducible evals Run your evals locally or in the cloud: starting for free on ...

---
### [Gemini 4 Argon on GitLab: Built for long-running agentic work](https://about.gitlab.com/blog/gitlab-google-gemini-argon/)
*2026-10-14*

As AI models take on longer, multi-step work, the challenge is putting that power to use across the software lifecycle without adding risk or cost. Teams need to be able to move faster, within enterprise controls and guardrails.Google's Gemini 4 Argon, now available on <a href="https://...

---

## Aggiornamento 2026-10-14

### [Scaling Git for the agentic software factory](https://about.gitlab.com/blog/scaling-git-for-the-agentic-software-factory/)
*2026-10-13*

AI agents are fundamentally changing the economics of software development. As the cost of producing code falls, the volume of changes moving through the software factory is accelerating beyond what infrastructure designed for human developers was built to handle.GitLab anticipated this...

---

## Aggiornamento 2026-10-13

### [Make every AI credit count: See, cap, and reduce agent spend](https://about.gitlab.com/blog/make-every-ai-credit-count/)
*2026-10-13*

Costs multiply with every task you hand to an agent. Each task consumes tokens and credits, and as agents spread across your teams and automations, consumption can grow faster than usage. If you run the platform, you own that growth, including which teams and workflows drive it and whether the...

---
### [GitLab's agent orchestration eliminates the wait between development stages](https://about.gitlab.com/blog/gitlab-agent-orchestration/)
*2026-10-13*

AI coding tools have changed how fast software gets written, but not how fast it ships. As code generation accelerates, the bottleneck moves downstream into verify, review, and ship. Those stages still run on human time. While agents write fixes in minutes, delivery slows on constant wait time...

---

## Aggiornamento 2026-10-12

### [Docker Hub security advisory: personal access tokens transferred during account-to-organization conversions](https://www.docker.com/blog/docker-hub-security-advisory-cve-2026-105445/)
*Mon, 12 Oc*

CVE-2026-105445: Docker Hub account conversion could re-assign personal access tokens to a new owner. Read what happened, who was affected, and the fix.

---

## Aggiornamento 2026-10-09

### [Join Platform Engineering Day at KubeCon + CloudNativeCon North America 2026](https://www.cncf.io/blog/2026/10/09/join-platform-engineering-day-at-kubecon-cloudnativecon-north-america-2026/)
*Fri, 09 Oc*

As organizations accelerate their adoption of AI and cloud native technologies, platform teams are being asked to solve a growing set of challenges. How can developers access new capabilities such as AI safely and efficiently? How...

---
### [Who owns NIS2 and DORA on a Kubernetes platform team](https://www.cncf.io/blog/2026/10/09/who-owns-nis2-and-dora-on-a-kubernetes-platform-team/)
*Fri, 09 Oc*

There is a meeting that repeats across a lot of European engineering organizations right now. Someone from legal or risk brings a NIS2 control, a DORA article, or a “can we evidence this” request into the...

---

## Aggiornamento 2026-10-08

### [Kubernetes on Edge Day returns to KubeCon + CloudNativeCon North America 2026](https://www.cncf.io/blog/2026/10/07/kubernetes-on-edge-day-returns-to-kubecon-cloudnativecon-north-america-2026/)
*Wed, 07 Oc*

Kubernetes on Edge Day returns to KubeCon + CloudNativeCon North America 2026 on November 9 in Salt Lake City, Utah, bringing together developers and adopters from across the cloud native ecosystem to share experiences and insights...

---

## Aggiornamento 2026-10-08

### [Track organization-wide security risk in one dashboard](https://about.gitlab.com/blog/security-risk-in-one-dashboard/)
*2026-10-08*

If you run application security across more than one top-level group, getting a single organization-wide view of your risk has meant manually pulling together data. That is operational work rebuilt in spreadsheets and one-off scripts every time someone asks. This manual work is easy to get wro...

---
### [CiliumCon is back at KubeCon + CloudNativeCon North America 2026](https://www.cncf.io/blog/2026/10/07/ciliumcon-is-back-at-kubecon-cloudnativecon-north-america-2026/)
*Wed, 07 Oc*

Mark your calendars. On Monday, November 9, CilliumCon kicks off at KubeCon + CloudNativeCon North America in Salt Lake City. It&#8217;s the eighth time the event has run, and this year&#8217;s agenda goes straight at the...

---
### [BackstageCon comes to KubeCon + CloudNativeCon North America 2026 in Salt Lake City](https://www.cncf.io/blog/2026/10/07/backstagecon-comes-to-kubecon-cloudnativecon-north-america-2026-in-salt-lake-city/)
*Wed, 07 Oc*

BackstageCon takes place all day on Monday, November 9, 2026, the day before KubeCon + CloudNativeCon North America opens in Salt Lake City. We&#8217;re excited to bring together Backstage adopters, contributors, and maintainers to share how...

---

## Aggiornamento 2026-10-07

### [CNCF Welcomes OVHcloud, One of Europe’s Largest Independent Cloud Providers, as a Platinum Member](https://www.cncf.io/announcements/2026/10/07/cncf-welcomes-ovhcloud-a-leading-european-cloud-provider-and-global-cloud-and-ai-player-as-a-platinum-member/)
*Wed, 07 Oc*

Upgrade builds on OVHcloud’s decade-plus commitment to open infrastructure, interoperability and cloud portability&#160; Key Highlights PRAGUE – Open Source Summit Europe – October 7, 2026 – The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems...

---

## Aggiornamento 2026-10-07

### [The Shift to cgroup v2 in Kubernetes: What You Need to Know](https://kubernetes.io/blog/2026/10/06/kubernetes-cgroups-v2-shift/)
*Tue, 06 Oc*

In Linux, cgroups (control groups) are a kernel feature used for managing system resources.
Kubernetes uses cgroups to allocate resources like CPU and memory to containers,
ensuring that applications run smoothly without interfering with each other.
With the release of Kubernetes v1.3...

---
### [Building Git infrastructure for agent-scale development](https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/)
*Tue, 06 Oc*

We're rebuilding GitHub's Git infrastructure while GitHub keeps running, creating a foundation for agent-scale software development.
The post Building Git infrast...

---
### [Meshery becomes a CNCF Incubating project](https://www.cncf.io/blog/2026/10/07/meshery-becomes-a-cncf-incubating-project/)
*Wed, 07 Oc*

The CNCF Technical Oversight Committee (TOC) voted to accept Meshery as a CNCF incubating project. Meshery is used by organizations spanning aerospace, telecommunications, networking, and enterprise software as a single cloud native management plane that gives...

---

## Aggiornamento 2026-10-06

### [Every artifact your teams ship, assembled right the first time](https://about.gitlab.com/blog/transcend-artifact-central/)
*2026-10-06*

Every software build is assembled from open source packages, base images, and libraries, with your code on top. When one of those components is missing or has drifted, the build fails. At agent speed, those failures multiply, and no team can clear them as manual exceptions.Project-by-pr...

---

## Aggiornamento 2026-10-06

### [Scaling Kubernetes Workloads with Node Swap](https://kubernetes.io/blog/2026/10/05/scaling-kubernetes-workloads-with-node-swap/)
*Mon, 05 Oc*

Memory is often the first hard limit a Kubernetes cluster hits.
Nodes run out of RAM long before they run out of CPU, and the new wave of agentic AI workloads makes this worse.
These workloads demand large memory footprints to start up and run untrusted code, then sit idle waiting for the next...

---
### [GitLab Transcend: Speed you can trust, all the way to production](https://about.gitlab.com/blog/transcend-india-announcements/)
*2026-10-06*

At Transcend, we made over a dozen announcements across all four layers of our architecture for agentic software engineering: agent orchestration, data and context, DevOps workflows, and governance and security. Watch ...

---
### [Dependency Firewall: Block risky packages before the build](https://about.gitlab.com/blog/transcend-dependency-firewall/)
*2026-10-06*

Malicious packages could turn up in the public registries your builds depend on. Increasingly, the developer is not the one choosing what gets pulled in because AI coding agents now add open...

---

## Aggiornamento 2026-10-05

### [Two front doors: Module-level access in a Django GRC app](https://about.gitlab.com/blog/module-level-access-in-a-django-grc-app/)
*2026-10-05*

GitLab's engineering team builds a lot of our own internal tooling, but one platform in particular forced us to rethink how we handle authorization: our internal GRC tool that serves two very different customer bases under one roof — our Security Compliance team and our Internal Audit team.</p...

---

## Aggiornamento 2026-10-02

### [KubeCon + CloudNativeCon North America 2026: Build your infrastructure engineer journey](https://www.cncf.io/blog/2026/10/01/kubecon-cloudnativecon-north-america-2026-build-your-infrastructure-engineer-journey/)
*Fri, 02 Oc*

Infrastructure engineers sit at one of the busiest intersections in cloud native. Kubernetes clusters need to scale. Networks need to connect them. Storage needs to follow workloads. Platforms need to make infrastructure usable. Security needs to...

---
### [KubeCon + CloudNativeCon North America 2026: Build your application developer journey](https://www.cncf.io/blog/2026/10/01/kubecon-cloudnativecon-north-america-2026-build-your-application-developer-journey/)
*Thu, 01 Oc*

Cloud native development increasingly means thinking beyond the application itself. How will it be built? How will it be deployed? How much infrastructure should developers need to understand? Where should platforms remove complexity? And what changes...

---
### [KubeCon + CloudNativeCon North America 2026: Build your SRE journey](https://www.cncf.io/blog/2026/10/01/kubecon-cloudnativecon-north-america-2026-build-your-sre-journey/)
*Thu, 01 Oc*

If your day starts with questions about reliability, performance, observability, incidents, scaling, or what is going to break next, there is no shortage of places to spend your time at KubeCon + CloudNativeCon North America 2026....

---

## Aggiornamento 2026-10-02

### [DeepSeek-Reasonix: How a poisoned config can hijack an AI coding agent](https://about.gitlab.com/blog/deepseek-reasonix-vulnerability-discovered/)
*2026-10-02*

GitLab's Threat Research Group discovered a command execution vulnerability (GHSA-grg2-7gc6-36m6, <a href="https://gitlab.com/gitlab-org/cves/-/blob/master/2026/CVE-2026-102437.json" rel=...

---
### [KubeCon + CloudNativeCon North America 2026: Join the cloud native community at OpenTofu Day](https://www.cncf.io/blog/2026/10/02/kubecon-cloudnativecon-north-america-2026-join-the-cloud-native-community-at-opentofu-day/)
*Fri, 02 Oc*

Most of KubeCon + CloudNativeCon assumes the cluster already exists. OpenTofu Day covers everything that has to be provisioned before and around it: cloud accounts, networking, managed services, and the clusters themselves. On November 9, OpenTofu...

---
### [KubeCon + CloudNativeCon North America 2026: From user to contributor to maintainer](https://www.cncf.io/blog/2026/10/01/kubecon-cloudnativecon-north-america-2026-from-user-to-contributor-to-maintainer/)
*Fri, 02 Oc*

You do not need “maintainer” in your job title to start following the maintainer journey at KubeCon + CloudNativeCon North America 2026. You might be an SRE who has spent years operating a CNCF project in...

---

## Aggiornamento 2026-10-01

### [Trust Docker for the agents you don’t](https://www.docker.com/blog/docker-cloud-sandboxes-wearedevelopers-recap/)
*Thu, 01 Oc*

At WeAreDevelopers, Docker introduced Cloud Sandboxes, the open Sandbox Kit specification, and a commitment to bring Kits to the CNCF for neutral governance.

---

## Aggiornamento 2026-10-01

### [Guardrails, not gates: rethinking policy in platform teams](https://www.cncf.io/blog/2026/10/01/guardrails-not-gates-rethinking-policy-in-platform-teams/)
*Thu, 01 Oc*

The most popular OPA-based policy tool for Kubernetes is literally called Gatekeeper. Admission controllers block. Policies deny. Kyverno&#8217;s enforcement setting is validationFailureAction: Enforce, which at least sounds neutral, but the failure mode it describes is still...

---

## Aggiornamento 2026-09-30

### [GitLab and Claude Code: Fast, compliant AI](https://about.gitlab.com/blog/gitlab-and-claude-code-fast-compliant-ai/)
*2026-09-29*

Government agencies are feeling twin pressures: While the U.S. Office of Management and Budget (OMB) is urging you to deploy AI faster, the U.S. Government Accountability Office (GAO) wants guardrails in place before that happens.To accelerate AI coding, many agencies are turning to AI ...

---
### [From 40 seconds to under 10: rebuilding incident detection on OpenTelemetry, Apache Kafka, and Apache Flink on Kubernetes](https://www.cncf.io/blog/2026/09/30/from-40-seconds-to-under-10-rebuilding-incident-detection-on-opentelemetry-apache-kafka-and-apache-flink-on-kubernetes/)
*Wed, 30 Se*

Every SaaS company has the same uncomfortable question after a major incident: who noticed first, the monitoring or the customers? For a long time our honest answer was &#8220;it depends&#8221;. This post describes how a small...

---

## Aggiornamento 2026-09-28

### [What's new in Git 2.56.0?](https://about.gitlab.com/blog/whats-new-in-git-2-56-0/)
*2026-09-28*

The Git project recently released Git 2.56.0. Let's look at some of the highlights of the release, including contributions from the <a href="https://handbook.gitlab.com/handbook/engineering/infrastructure-platform...

---

## Aggiornamento 2026-09-28

### [The case for a cloud native agent harness](https://www.cncf.io/blog/2026/09/28/the-case-for-a-cloud-native-agent-harness/)
*Mon, 28 Se*

Coding agents became useful when they stopped being a chat box. Four things changed the shape of the problem: capable tools, a shared repository and filesystem, subagents, and skills that capture what the system learned from...

---

## Aggiornamento 2026-09-25

### [Introducing Cloud Sandboxes: Start on Your Laptop, Finish in the Cloud](https://www.docker.com/blog/introducing-cloud-sandboxes-start-on-your-laptop-finish-in-the-cloud/)
*Thu, 24 Se*

Run agents on your laptop, in the cloud, and move between them with one command, all safely. Earlier this year we launched Docker Sandboxes: microVM environments where coding agents can work autonomously in a safe way.

---
### [Security Slam 2026 – Fall edition](https://www.cncf.io/blog/2026/09/25/security-slam-2026-fall-edition/)
*Fri, 25 Se*

Security Slam 2026 – Fall Edition is a 30-day virtual event from October 5 through November 6, 2026. What Is the Security Slam? The Open Source Security Foundation (OpenSSF) is partnering with the Cloud Native Computing...

---

## Aggiornamento 2026-09-24

### [Manufacturing Trust for AI Agents | Docker’s WeAreDevelopers Keynote](https://www.docker.com/blog/manufacturing-trust-for-ai-agents-keynote/)
*Thu, 24 Se*

Docker's WeAreDevelopers keynote shows how Sandboxes, Kits, and Cloud Sandboxes give AI agents strong isolation and reproducible authority.

---
### [From Dockerfile to Kit: the Docker Sandboxes Kit Specification](https://www.docker.com/blog/docker-sandbox-kit-spec/)
*Thu, 24 Se*

Docker's Sandbox Kit Specification v3 packages an AI agent's network rules, credentials, and volumes as an ordinary, pinnable OCI image.

---
### [Docker and CNCF partner on an open spec for agent permissions](https://www.docker.com/blog/docker-sandbox-kit-spec-cncf/)
*Thu, 24 Se*

Docker is bringing the open source Sandbox Kit Spec to the CNCF, so AI agent permissions become a neutral, vendor independent standard built on OCI.

---

## Aggiornamento 2026-09-24

### [Observability Day: Where the community comes together at KubeCon + CloudNativeCon North America 2026](https://www.cncf.io/blog/2026/09/24/observability-day-where-the-community-comes-together-at-kubecon-cloudnativecon-north-america-2026/)
*Thu, 24 Se*

Observability Day returns to KubeCon + CloudNativeCon North America on November 9, 2026, in Salt Lake City, Utah, bringing together maintainers, operators, and end users from across the CNCF observability community. Observability has reached an important...

---

## Aggiornamento 2026-09-23

### [Spotlight on SIG Apps](https://kubernetes.io/blog/2026/09/22/sig-apps-spotlight/)
*Tue, 22 Se*

As Kubernetes adoption has grown, the conversation has shifted beyond running containers to managing increasingly complex application lifecycles. Modern platforms support stateless web services, stateful databases, batch processing, AI workloads, and platform services. At the same time, they m...

---

## Aggiornamento 2026-09-22

### [Meet the Ecosystem: Partners and Customers at WeAreDevelopers with Docker](https://www.docker.com/blog/wearedevelopers-partner-customer-sessions-2026/)
*Tue, 22 Se*

Meet the partners and customers bringing practical AI, security, and development sessions to the Docker Pavilion at WeAreDevelopers. The post explains why a strong ecosystem matters to developers, announces the sessions and speakers, and invites attendees to connect with the teams building and us...

---
### [How to design GitLab for enterprise scale](https://about.gitlab.com/blog/how-to-design-gitlab-for-enterprise-scale/)
*2026-09-22*

At enterprise scale, even small architecture choices can have outsized consequences. A deployment that works for a handful of teams can become a constraint once thousands of developers, repositories, and pipelines depend on it.That makes each decision made before rollout especially cons...

---
### [How GitLab reduced code-per-agentic-flow ratio by 45%](https://about.gitlab.com/blog/how-gitlab-reduced-code-per-agentic-flow-ratio/)
*2026-09-22*

GitLab Duo Agent Platform orchestrates and automates complex tasks through agentic flows. A key part of the platform is the Flow Registry, a declarative configuration framework, built from reus...

---

## Aggiornamento 2026-09-22

### [Kubernetes v1.37: Tracking When a PersistentVolumeClaim Was Last Used (Beta)](https://kubernetes.io/blog/2026/09/21/kubernetes-v1-37-pvc-last-used-time/)
*Mon, 21 Se*

Kubernetes v1.37 promotes the PersistentVolumeClaimUnusedSinceTime feature gate to Beta (enabled by
default). With this feature, the PersistentVolumeClaim (PVC) protection controller adds an Unused
condition to each PVC, telling you whether any running pod currently r...

---
### [From attendee badge to speaker badge: My first KubeCon at KubeCon + CloudNativeCon India 2026](https://www.cncf.io/blog/2026/09/22/from-attendee-badge-to-speaker-badge-my-first-kubecon-at-kubecon-cloudnativecon-india-2026/)
*Tue, 22 Se*

There is something surreal about your first KubeCon being one where you walk onto the stage as a speaker. Most people ease into this community by attending a few conferences, lurking in hallway tracks, and working...

---

## Aggiornamento 2026-09-19

### [Securing the software factory at machine speed](https://about.gitlab.com/blog/securing-the-software-factory-at-machine-speed/)
*2026-09-18*

I joined GitLab at a moment when the way teams build and secure software has been changing rapidly. GitLab CEO Bill Staples recently framed that shift in When Code Is Abundant. When code is no longer the bottlen...

---
### [KubeCon + CloudNativeCon North America 2026: Your Week in Salt Lake City](https://www.cncf.io/blog/2026/09/11/kubecon-cloudnativecon-north-america-2026-your-week-in-salt-lake-city/)
*Fri, 11 Se*

This November, the cloud native community is heading to Salt Lake City. From November 9–12, 2026, KubeCon + CloudNativeCon North America will bring together adopters and technologists from across open source and cloud native communities for...

---

## Aggiornamento 2026-09-18

### [GitLab Duo CLI takes a task from goal to done](https://about.gitlab.com/blog/gitlab-duo-cli-drives-automation/)
*2026-09-17*

Complex tasks hit a wall at the end of every chat turn. Developers already know what they're trying to accomplish. What stalls the work is the handoff back and forth between each step. Without a pre-defined definition of success, the agent stops and waits for direction or clarification, so you...

---

## Aggiornamento 2026-09-18

### [Optimize your team's price-performance with hosted open weight models](https://about.gitlab.com/blog/optimize-with-open-weight-models/)
*2026-09-17*

There’s no single best model for every software development task. Implementing a new feature, diagnosing a failed pipeline, and resolving security vulnerabilities all place different demands on the model handling them. GitLab Duo Agent Platform is expanding GitLab-managed model choice with thr...

---
### [See who spent your AI credits and set fair caps per team](https://about.gitlab.com/blog/new-usage-caps-2026/)
*2026-09-17*

Scaling AI across your organization depends on knowing where the budget is going and who’s using it. While a subscription cap keeps your total spend within budget, it can’t tell you how much AI was used by individual teams. And predicting future budget needs ahead of business needs gets more c...

---
### [New MCP tools help platform teams scale automation safely](https://about.gitlab.com/blog/new-mcp-tools-for-automation/)
*2026-09-17*

Agentic tools are moving fast past code completion into running pipelines, opening merge requests, and triaging work on a team's behalf. The Model Context Protocol (MCP) has become the common way these agents reach...

---

## Aggiornamento 2026-09-17

### [Kubernetes v1.37: Hardening Container Storage with Bind Mount Options and EmptyDir Permissions](https://kubernetes.io/blog/2026/09/16/kubernetes-v1-37-hardening-container-storage/)
*Wed, 16 Se*

Kubernetes v1.37 brings important storage security features: emptyDir permission modes and bind mount options. They help application programmers and security professionals implement rigorous security policies, for example, prohibiting deletion of files across containers or executi...

---
### [Rate limits on GitLab.com are changing](https://about.gitlab.com/blog/rate-limit-change-2026/)
*2026-09-17*

GitLab.com hosts millions of projects for teams of every size that need a platform they can rely on. Demand is climbing quickly, and we expect platform load to grow several times over this year. Predictable limits are what keep GitLab.com fast for everyone on it, including the automation and a...

---
### [OpenTelemetry everywhere: Migrating a metrics platform at scale](https://www.cncf.io/blog/2026/09/17/opentelemetry-everywhere-migrating-a-metrics-platform-at-scale/)
*Thu, 17 Se*

Why we did this at all For most of the last decade our metrics pipeline ran on gostatsd, the open-source StatsD implementation we maintain. It primarily did two jobs: as sidecar on every host and the...

---

## Aggiornamento 2026-09-16

### [When to use SAST versus an LLM security scanner](https://about.gitlab.com/blog/sast-vs-llm-security-scanner/)
*2026-09-16*

You're probably running some version of this experiment already: Point a frontier model at a merge request and ask it to double as a vulnerability scanner. On a single merge request, it often works well. The model reads the code, reasons about what it's supposed to do, and catches real issues,...

---

## Aggiornamento 2026-09-16

### [Kubernetes v1.37: Pod-Level Resource Managers graduated to Beta](https://kubernetes.io/blog/2026/09/15/kubernetes-v1-37-pod-level-resource-managers-beta/)
*Tue, 15 Se*

With the release of Kubernetes v1.37, the Pod-Level Resource Managers
feature has graduated to Beta status (disabled by default)!
First introduced as an Alpha feature in
<a href="https://kubernetes.io/blog/2026/05/01/kubernetes-v1-36-feature-pod-level-r...

---
### [Running OpenBao on Kubernetes with a CloudNativePG PostgreSQL backend](https://www.cncf.io/blog/2026/09/16/running-openbao-on-kubernetes-with-a-cloudnativepg-postgresql-backend/)
*Wed, 16 Se*

Managing infrastructure secrets on Kubernetes needs a backend that is self-healing and free of vendor lock-in, and that is exactly what OpenBao (the Linux Foundation&#8217;s open-source fork of HashiCorp Vault) and CloudNativePG give you: an entirely...

---

## Aggiornamento 2026-09-15

### [What I learned organizing KCD Lima 2026](https://www.cncf.io/blog/2026/09/15/what-i-learned-organizing-kcd-lima-2026/)
*Tue, 15 Se*

On July 18, 2026, we held the third edition of Kubernetes Community Days Lima at UTEC in Barranco. By now, we have already sent the Transparency Report to the CNCF, thanked our sponsors, and processed the...

---

## Aggiornamento 2026-09-15

### [Kubernetes Changed Block Tracking API - Beta Differences](https://kubernetes.io/blog/2026/09/14/csi-changed-block-tracking-beta/)
*Mon, 14 Se*

Changed Block Tracking (CBT) support for CSI drivers
shipped as Alpha in
September 2025. With the March 2026 v1.0.0 release of the
<a href="https://github.com/kubernetes-csi/external-snapshot-metadata"...

---
### [Kubernetes v1.37: Memory QoS Graduates to Beta](https://kubernetes.io/blog/2026/09/14/kubernetes-v1-37-memory-qos-graduates-to-beta/)
*Mon, 14 Se*

Memory QoS has graduated to Beta in Kubernetes v1.37 and is now enabled by
default. On Linux nodes running cgroup v2, the feature uses the memory controller
to give the kernel better guidance on how to treat container memory. It was first introduced as
Alpha in v1.22, and expanded in v1.36 wit...

---

## Aggiornamento 2026-09-14

### [GitLab Dedicated: Compliance for a new regulatory era](https://about.gitlab.com/blog/gitlab-dedicated-compliance/)
*2026-09-14*

Enforcements such as NIS2 are no longer a future planning consideration. The European Union Agency for Cybersecurity's (ENISA) NIS360 report confirms that supervisory authorities are actively assessing cybersecurity maturity ac...

---

## Aggiornamento 2026-09-12

### [Kubernetes v1.37: Native Histograms Graduates to Beta](https://kubernetes.io/blog/2026/09/11/kubernetes-v1-37-native-histograms-beta/)
*Fri, 11 Se*

I'm excited to announce that native histogram support for Kubernetes metrics is graduating to Beta and is enabled by default in Kubernetes v1.37!
Native histograms (previously introduced as Alpha in Kubernetes v1.36 under <a href="https://www.kubernetes.dev/resources/keps/5808/...

---

## Aggiornamento 2026-09-11

### [Building a reliable cloud native foundation for distributed AI training](https://www.cncf.io/blog/2026/09/11/building-a-reliable-cloud-native-foundation-for-distributed-ai-training/)
*Fri, 11 Se*

AI workloads are changing what platform teams need from infrastructure. Provisioning GPUs and standing up a cluster no longer makes a platform “AI-ready.” Once training spans more than one node, the bottlenecks show up in places...

---

## Aggiornamento 2026-09-11

### [Kubernetes v1.37: Scheduler Preemption for In-Place Pod Resize (Alpha)](https://kubernetes.io/blog/2026/09/10/kubernetes-v1-37-scheduler-preemption-for-in-place-pod-resize-alpha/)
*Thu, 10 Se*

In Kubernetes, resource allocation has historically been a static decision made during a Pod's initial scheduling and placement. With the graduation of the core in-Place Pod resize feature to General A...

---
### [How to calculate DevOps platform total cost of ownership](https://about.gitlab.com/blog/how-to-calculate-devops-platform-total-cost-of-ownership/)
*2026-09-11*

There’s nothing like budget pressure to put your DevOps platform under a microscope. But subscription fees and license costs only tell one part of the story. The total cost of ownership (TCO) for a DevOps platform also includes variable costs like CI/CD compute and AI usage, along with the inf...

---
### [Prepare for the Cyber Resilience Act's 24-hour reporting deadline](https://about.gitlab.com/blog/cyber-resilience-act-reporting-deadline/)
*2026-09-10*

Starting on September 11, 2026, many businesses that place software on the European Union (EU) market will have 24 hours to file a report once they learn that a vulnerability in one of their products is being actively exploited. This is a new requirement under the Cyber Resilience Act (<a href...

---

## Aggiornamento 2026-09-10

### [Co-Create: Building GitLab with our users](https://about.gitlab.com/blog/co-create-h1-2026/)
*2026-09-10*

GitLab users bring firsthand experience of the workflows they want to improve. Through our Co-Create program, they collaborate directly with us to design, build, and deliver product improvements that benefit more teams.In the first half of 2026, our users helped us extend APIs, add <a h...

---

## Aggiornamento 2026-09-10

### [Kubernetes v1.37: Introducing Node Lifecycle Conditions](https://kubernetes.io/blog/2026/09/09/kubernetes-v1-37-node-lifecycle-conditions/)
*Wed, 09 Se*

Kubernetes has many ways to describe what is happening on a Node. Readiness,
taints, Pod state, labels, annotations, and provider-specific APIs each expose
part of the picture. What has been missing is a shared, Kubernetes-owned way to
say that a Node is <a href="https://kubernetes.io/docs/tas...

---
### [Kubernetes disaster recovery: Guidance from three reproducible failure scenarios](https://www.cncf.io/blog/2026/09/10/kubernetes-disaster-recovery-guidance-from-three-reproducible-failure-scenarios/)
*Thu, 10 Se*

Scope This document describes three failure scenarios that separate having backups from being able to recover, and the guidance that follows from each. Every scenario is reproducible on a laptop from the lab repository above, and...

---

## Aggiornamento 2026-09-09

### [How cloud native goes AI native](https://www.cncf.io/blog/2026/09/09/how-cloud-native-goes-ai-native/)
*Wed, 09 Se*

&#8220;A sales guy writing code&#8221; used to be the lead-up to a joke. But now no one&#8217;s laughing. Designers used to sit meekly waiting for the high priests of code to make their designs real. Now...

---
### [CNCF and SlashData Report Highlights China’s Cloud Native Momentum as AI Moves to Inference](https://www.cncf.io/announcements/2026/09/07/cncf-and-slashdata-report-highlights-chinas-cloud-native-momentum-as-ai-moves-to-inference/)
*Tue, 08 Se*

New research finds China’s IIoT developers (48%) outpace the global average (42%) in cloud native adoption as AI infrastructure matures Key Highlights: SHANGHAI – KubeCon + CloudNativeCon + OpenInfra Summit + PyTorch Conference China —Sept. 8,...

---

## Aggiornamento 2026-09-09

### [Kubernetes v1.37: Advancing Workload-Aware Scheduling](https://kubernetes.io/blog/2026/09/08/kubernetes-v1-37-advancing-workload-aware-scheduling/)
*Tue, 08 Se*

AI/ML and complex batch workloads continue to push the boundaries of Kubernetes scheduling. Following the foundational workload-centric enhancements introduced in previous releases, Kubernetes v1.37 delivers the next major milestone in the Workload-Aware Scheduling (WAS) journey. In this relea...

---
### [6 Benefits of Sandbox Environments (and How Docker Sandboxes Delivers Them)](https://www.docker.com/blog/benefits-of-sandbox-environments/)
*Tue, 08 Se*

Learn about the key benefits of sandbox environments with Docker including isolation, definable controls, secrets credential handling, and more.

---
### [Whose GPUs are these, anyway? Secure, self-service metrics for multi-tenant Kubernetes](https://www.cncf.io/blog/2026/09/09/whose-gpus-are-these-anyway-secure-self-service-metrics-for-multi-tenant-kubernetes/)
*Wed, 09 Se*

The question that stopped the meeting It was a routine cost review. The slide showed the month’s GPU spend, the biggest line on the whole infrastructure bill, and someone asked a five-word question: “Are we using...

---

## Aggiornamento 2026-09-08

### [Cloud Native Computing Foundation Announces Karmada Graduation](https://www.cncf.io/announcements/2026/09/07/cloud-native-computing-foundation-announces-karmada-graduation/)
*Tue, 08 Se*

Multi-cluster, multi-cloud Kubernetes orchestration project reaches production maturity as global enterprises scale AI training and inference across hybrid infrastructure Key Highlights SHANGHAI, China – KubeCon + CloudNativeCon + OpenInfra Summit + PyTorch Conference China 2026 –...

---
### [CNCF Welcomes New Silver Members as Enterprises Scale AI From Training to Inference](https://www.cncf.io/announcements/2026/09/07/cncf-welcomes-new-silver-members-as-enterprises-scale-ai-from-training-to-inference/)
*Tue, 08 Se*

New members including SoftBank Corp. and Crusoe join the cloud native community to help build cost-efficient, sovereign infrastructure SHANGHAI, China – KubeCon + CloudNativeCon + OpenInfra Summit + PyTorch Conference China 2026 – September 8, 2026...

---
### [China Merchants Bank Wins CNCF End User Case Study Contest for Unifying AI Training and Inference on Kubernetes](https://www.cncf.io/announcements/2026/09/07/china-merchants-bank-wins-cncf-end-user-case-study-contest-for-unifying-ai-training-and-inference-on-kubernetes/)
*Tue, 08 Se*

New cloud native platform lifted average accelerator compute utilization from 35% to more than 60% and cut inference cost per 1 million tokens by more than 60% Key Highlights SHANGHAI, China – KubeCon + CloudNativeCon +...

---

## Aggiornamento 2026-09-08

### [Bring your own model to GitLab Duo Self-Hosted with Microsoft Foundry](https://about.gitlab.com/blog/gitlab-duo-self-hosted-models-on-microsoft-foundry/)
*2026-09-08*

For many organizations, the question about AI coding tools isn't whether they help, but where the code goes. Teams under data sovereignty, residency, or regulatory constraints need to know which network handles their source code before they can adopt anything. <a href="https://docs.gitlab.com/...

---
### [Kubernetes access via an identity provider: Public client, not confidential](https://www.cncf.io/blog/2026/09/08/kubernetes-access-via-an-identity-provider-public-client-not-confidential/)
*Tue, 08 Se*

Access control belongs on the same day-zero checklist as networking and storage. On most on-prem clusters, it never makes the list. The Identity Gap Managed cloud Kubernetes ships IAM or SSO integration out of the box....

---
### [Distributed tracing for CI pipelines without touching a single workflow file](https://www.cncf.io/blog/2026/09/08/distributed-tracing-for-ci-pipelines-without-touching-a-single-workflow-file/)
*Tue, 08 Se*

You&#8217;ve probably felt this one: GitHub Actions usage creeps up across your org, and your actual visibility into it doesn&#8217;t keep pace. Which workflows are slow? Which are flaky? How long are jobs sitting queued for...

---

## Aggiornamento 2026-09-05

### [Kubernetes v1.37: KubeletInUserNamespace (aka Rootless mode) Graduates to Beta](https://kubernetes.io/blog/2026/09/04/kubernetes-v1-37-rootless-beta/)
*Fri, 04 Se*

Kubernetes v1.37 promotes the KubeletInUserNamespace feature gate to beta.
With this feature enabled, all of the node components (kubelet, CRI and OCI runtimes,
CNI plugins, and kube-proxy) can run as a non-root user on the host, using a
<a href="https://man7.org/linux/man-pages/m...

---

## Aggiornamento 2026-09-04

### [Kubernetes v1.37: DRA Updates](https://kubernetes.io/blog/2026/09/03/kubernetes-v1-37-dra-updates/)
*Thu, 03 Se*

Kubernetes 1.37 is here and Dynamic Resource Allocation (DRA) keeps pushing past where it started! This release brings DRA Extended Resource support to GA, a milestone the team has been building ...

---
### [CPU + GPU: Why AI platform engineering is a heterogeneous infrastructure problem](https://www.cncf.io/blog/2026/09/04/cpu-gpu-why-ai-platform-engineering-is-a-heterogeneous-infrastructure-problem/)
*Fri, 04 Se*

AI infrastructure conversations often start with GPUs. Accelerators provide much of the compute behind model training and inference, so the focus is understandable. But a production AI workload rarely starts and ends on a GPU. Data...

---
### [Kubernetes isn’t new, but AI makes It scary again](https://www.cncf.io/blog/2026/09/04/kubernetes-isnt-new-but-ai-makes-it-scary-again/)
*Fri, 04 Se*

Kubernetes isn&#8217;t brand new anymore. Yet, for many teams, adopting it still feels intimidating. Even if you’ve watched Kubernetes become the default foundation for production software and AI workloads, it can still feel like a big...

---

## Aggiornamento 2026-09-03

### [Migrating a critical Kubernetes deployment from the default namespace without any downtime](https://www.cncf.io/blog/2026/09/03/migrating-a-critical-kubernetes-deployment-from-the-default-namespace-without-any-downtime/)
*Thu, 03 Se*

Somewhere in your cluster there&#8217;s probably a deployment sitting in the default namespace that everyone knows shouldn&#8217;t be there. Nobody put it there maliciously, it just happened, early on, before anyone had opinions about namespace hygiene,...

---

## Aggiornamento 2026-09-03

### [Kubernetes v1.37: Scale Workloads to Zero with HorizontalPodAutoscaler](https://kubernetes.io/blog/2026/09/02/kubernetes-v1-37-hpa-scale-to-zero-beta/)
*Wed, 02 Se*

Kubernetes v1.37 includes API support for horizontal autoscaling of workloads down
to zero replicas. This feature is now Beta and enabled by default. A
HorizontalPodAutoscaler
(HPA) that uses a su...

---
### [Critical remote code execution in vm2, a widely used Node.js sandbox library](https://about.gitlab.com/blog/critical-remote-code-execution-in-vm2/)
*2026-09-02*

GitLab's Threat Research Group found a critical sandbox escape vulnerability in vm2, one of the most widely adopted Node.js sandboxing libraries. The vulnerability uses a configuration copied straight from vm2's own README. We found the flaw, rated CVSS 3.1: 10.0, critical, using our own AI au...

---
### [Join OSPOlogy + OSPO Summit China 2026 in Shanghai](https://www.cncf.io/blog/2026/09/03/join-ospology-ospo-summit-china-2026-in-shanghai/)
*Thu, 03 Se*

There’s still time to join OSPOlogy + OSPO Summit China 2026, taking place on September 7, 2026, in Shanghai, China as part of KubeCon + CloudNativeCon + OpenInfra Summit + PyTorch Conference China. This event will...

---

## Aggiornamento 2026-09-02

### [Kubernetes v1.37: etcd RangeStream Cuts Memory Use on Large List Reads](https://kubernetes.io/blog/2026/09/01/kubernetes-v1-37-etcd-range-stream/)
*Tue, 01 Se*

I am excited to announce that etcd RangeStream is graduating to beta in
Kubernetes v1.37. Paired with etcd v3.7, it reduces the memory the API server and
etcd need to read a large collection, and makes peak usage more predictable.
The cost of large reads<a ...

---
### [Building Reproducible AI Evaluation Workflows with Docker Sandboxes](https://www.docker.com/blog/building-reproducible-ai-evaluation-workflows-with-docker-sandboxes/)
*Wed, 02 Se*

Learn how Docker Sandboxes can make AI evaluation workflows more reproducible with consistent execution, structured artifacts, and runtime evidence.

---
### [GitLab’s internal playbook to foster AI-fluent technical teams](https://about.gitlab.com/blog/how-gitlab-fosters-ai-fluent-teams/)
*2026-09-02*

Give two engineering teams the same AI tool and you can end up with two very different outcomes. One team ships faster with fewer bugs, while the other gets burned by an agent that confidently generates the wrong output.At GitLab, our team had AI tools at their fingertips and some found...

---

## Aggiornamento 2026-09-01

### [Kubernetes v1.37: Storage Version Migration Enabled by Default](https://kubernetes.io/blog/2026/08/31/kubernetes-v1-37-storage-version-migration-ga/)
*Mon, 31 Au*

I am excited that storage version migration (SVM) has graduated to General Availability (GA) in Kubernetes v1.37!
After a number of releases of work and testing, the built-in StorageVersionMigration API (storagemigration.k8s.io/v1)
and control plane controller are ...

---
### [Observability in Kubernetes: From metrics to meaning](https://www.cncf.io/blog/2026/08/31/observability-in-kubernetes-from-metrics-to-meaning/)
*Mon, 31 Au*

Kubernetes made infrastructure more programmable, scalable, and resilient. It also made production systems harder to reason about. Workloads move, replicas churn, dependencies multiply, and a single user request can cross ingress, services, queues, storage, and background...

---

## Aggiornamento 2026-08-31

### [OpenTelemetry has graduated… now what?](https://www.cncf.io/blog/2026/08/31/opentelemetry-has-graduated-now-what-2/)
*Mon, 31 Au*

In case you missed it: OpenTelemetry (OTel) has officially achieved CNCF graduated status! It now stands proudly alongside amazing open source projects such as Kubernetes and Prometheus, to name just a few. It’s been a long...

---

## Aggiornamento 2026-08-29

### [Kubernetes v1.37: Pod Certificates and Cluster Trust Bundles](https://kubernetes.io/blog/2026/08/28/kubernetes-v1-37-pod-certificates-and-cluster-trust-bundles/)
*Fri, 28 Au*

Pod Certificate / Cluster Trust Bundles Blog PostKubernetes brings a wealth of features that make it easy to run your production
workloads s...

---

## Aggiornamento 2026-08-28

### [Kubernetes v1.37: Metrics API graduates to stable](https://kubernetes.io/blog/2026/08/27/kubernetes-v1-37-metrics-api-ga/)
*Thu, 27 Au*

Kubernetes v1.37 promotes the metrics.k8s.io API to stable (v1). This
API provides CPU and memory usage for nodes and Pods, and is the API behind
commands such as kubectl top and resource-metrics-based autoscaling.
For cluster operators and applica...

---
### [Scale before the spike: Predictive autoscaling for GPU workloads on Kubernetes](https://www.cncf.io/blog/2026/08/28/scale-before-the-spike-predictive-autoscaling-for-gpu-workloads-on-kubernetes/)
*Fri, 28 Au*

The 3 AM Call We got paged one Tuesday morning. A critical production service had crashed under traffic—not gradually degraded, but crashed. Hundreds of pending pods. Users were seeing 15–20% error rates. The incident postmortem was...

---
### [Your Kubernetes platform is ready for containers. Is it ready for AI?](https://www.cncf.io/blog/2026/08/28/your-kubernetes-platform-is-ready-for-containers-is-it-ready-for-ai/)
*Fri, 28 Au*

Kubernetes has given platform teams a consistent way to deploy, scale, and operate containerized applications. Now, many of those same teams are being asked to support AI. The transition is already underway. According to the CNCF...

---

## Aggiornamento 2026-08-27

### [How to recognize your team with GitLab Achievements](https://about.gitlab.com/blog/how-to-recognize-your-team-with-gitlab-achievements/)
*2026-08-27*

Every team runs on people who go above and beyond. The engineer who fixes the flaky test nobody else will touch. The reviewer who turns your merge request around in an hour. The teammate who finishes their certification. Or the community member who shows up release after release. Whether your ...

---
### [Building an AI factory on Kubernetes](https://www.cncf.io/blog/2026/08/27/building-an-ai-factory-on-kubernetes/)
*Thu, 27 Au*

An AI factory is not just a model or a cluster. It is a pool of GPUs that many teams draw from at once: one team fine-tuning, another serving inference, a third running evaluations, all on...

---

## Aggiornamento 2026-08-27

### [Kubernetes v1.37: Garhwal](https://kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release/)
*Wed, 26 Au*

Editors: Arsh Sharma, Christopher Tineo, Kirti Goyal, Sophia Ugochukwu, Swathi Rao, Troy Connor
Similar to previous releases, the release of Kubernetes v1.37 introduces new Stable, Beta, and Alpha features. The consiste...

---
### [GitLab compliance frameworks: Adhere to SOC 2 in minutes](https://about.gitlab.com/blog/quick-compliance-with-compliance-framework-templates/)
*2026-08-27*

Compliance is the part of software delivery that everyone agrees is important, yet nobody enjoys. It
often lives in spreadsheets, screenshots, and the quiet dread of an upcoming audit. GitLab's custom
compliance frameworks work differently. Instead of documenting what should be true a...

---
### [Git was built for humans — agents need an upgrade](https://about.gitlab.com/blog/gitlab-next-gen-scm/)
*2026-08-26*

The industry is now racing to rebuild source code management for agents. We showed our answer at GitLab Transcend, but let’s reiterate why rebuilding the Git backend is only half the problem.Three things br...

---

## Aggiornamento 2026-08-26

### [Making room for what's next in the GitLab UI](https://about.gitlab.com/blog/making-room-for-whats-next-in-the-gitlab-ui/)
*2026-08-26*

Throughout this year, the product interface has been in a season of reduction. On the heels of dark mode, the tide has been moving out with a quieter application chrome, overall color reduction, and neut...

---

## Aggiornamento 2026-08-26

### [Moving from Minimus to Docker Hardened Images](https://www.docker.com/blog/moving-from-minimus-to-docker-hardened-images/)
*Tue, 25 Au*

The Minimus registry goes offline on October 22. Here is the migration path, the free help Docker is offering, and where to start.

---

## Aggiornamento 2026-08-25

### [Scale software delivery pipelines in isolation without owning the runner fleet](https://about.gitlab.com/blog/hosted-runners-for-gitlab-dedicated/)
*2026-08-25*

Many enterprises choose GitLab Dedicated for a clear reason: a secure and compliant, single-tenant GitLab instance, managed by GitLab. As agentic workflows drive more pipeline volume, full data isolation and runner infrastructure operati...

---
### [The lazy developer’s guide to observing your own code](https://www.cncf.io/blog/2026/08/25/the-lazy-developers-guide-to-observing-your-own-code/)
*Tue, 25 Au*

It’s no secret that developers are increasingly being asked to shift left. It seems there’s always something new to shift left on. And now developers are being asked to shift left on observability. This means that...

---
### [Stop trying to learn all of Kubernetes at once](https://www.cncf.io/blog/2026/08/25/stop-trying-to-learn-all-of-kubernetes-at-once/)
*Tue, 25 Au*

As a recovering VMware architect, it took me a little while to grasp Kubernetes. And I noticed I’m not alone in this.. From developers on our own team who need to get fluent in Kubernetes fast...

---

## Aggiornamento 2026-08-25

### [When code is abundant](https://about.gitlab.com/blog/when-code-is-abundant/)
*2026-08-24*

I returned from the holiday break in January convinced that something fundamental had changed.Large language models had reached the point where they could produce useful code reliably enough, and cheaply enough, to change the economics of software development. Engineers everywhere seeme...

---

## Aggiornamento 2026-08-24

### [MinIO End of Life: How to Stay Patched and Audit-Ready with Docker ELS](https://www.docker.com/blog/minio-end-of-life-how-to-stay-patched-and-audit-ready-with-docker-els/)
*Mon, 24 Au*

Supply-chain attacks have kept escalating while AI writes more of the code you ship. Docker's latest updates bring more software built from source into your images, keep security coverage running past end of life, carry every guarantee through your customized images, and move policy enforcement o...

---
### [Automating root cause analysis at scale: Multi-signal correlation for cloud native incident response](https://www.cncf.io/blog/2026/08/24/automating-root-cause-analysis-at-scale-multi-signal-correlation-for-cloud-native-incident-response/)
*Mon, 24 Au*

The problem: Humans shouldn&#8217;t be correlation engines At Atlassian&#8217;s scale, hundreds of interconnected microservices distributed across multiple regions mean a production incident generates an overwhelming volume of telemetry. The problem is that finding the causal factor...

---

## Aggiornamento 2026-08-21

### [Running AI agents in GitHub Actions with Docker Sandboxes](https://www.docker.com/blog/running-ai-agents-in-github-actions-with-docker-sandboxes/)
*Fri, 21 Au*

Run AI agents in GitHub Actions with Docker Sandboxes. See how isolated agents can run Testcontainers tests, fix code, and open draft pull requests.

---
### [Announcing H1 2027 KCDs](https://www.cncf.io/blog/2026/08/20/announcing-h1-2027-kcds/)
*Thu, 20 Au*

Get ready to connect, learn, and innovate right in your backyard. Kubernetes Community Days (KCDs) are officially kicking off for H1! Supported by the Cloud Native Computing Foundation (CNCF), these community-organized events bring open source adopters...

---

## Aggiornamento 2026-08-21

### [Docker Verified Publisher Applications Are Now Self-Serve](https://www.docker.com/blog/docker-verified-publisher-applications-are-now-self-serve/)
*Thu, 20 Au*

Apply to become a Docker Verified Publisher (DVP) now directly through Docker Hub. Get your verified content seen first by devs looking for trusted options.

---
### [When your backlog outgrows your team, GitLab scales remediation](https://about.gitlab.com/blog/gitlab-scales-remediation/)
*2026-08-20*

Security teams have historically struggled to keep up with triage and remediation when development was happening at human speed. Today, that challenge is exacerbated by developers writing and shipping code at machine speed with AI.At the same time, AI is helping attackers find and explo...

---
### [Run agentic software delivery inside the boundaries you already trust](https://about.gitlab.com/blog/gitlab-dedicated-ai-gateway/)
*2026-08-20*

Many enterprises choose GitLab Dedicated for a clear reason: a single-tenant instance, managed by GitLab, in a cloud region they select. That isolation already covers source code, project data, and the software development lifecycle they...

---

## Aggiornamento 2026-08-20

### [German ciphers, telegrams, and cloud native data sovereignty](https://www.cncf.io/blog/2026/08/20/german-ciphers-telegrams-and-cloud-native-data-sovereignty/)
*Thu, 20 Au*

A lesson from 1917 In January 1917, Germany sent a secret telegram. It went to Mexico. The offer: join the war against the United States, and you can have Texas, Arizona and New Mexico back. The...

---

## Aggiornamento 2026-08-20

### [From chaos to context: Building an AI dev workflow](https://about.gitlab.com/blog/building-an-ai-dev-workflow/)
*2026-08-19*

There's a particular kind of frustration that happens when prompting an AI assistant with the same correction multiple times in a single session. The marvels of modern large language models (LLMs) make it so you're working with the most enthusiastic apprentice you'll ever have. However, that a...

---

## Aggiornamento 2026-08-19

### [From OpenTofu to Argo CD: GitLab as your AWS control plane](https://about.gitlab.com/blog/gitlab-as-your-aws-control-plane/)
*2026-08-18*

Configuring cloud-based environments is complex, as it requires considering networking, subscriptions, services, and all the components that make up the underlying infrastructure. Manual setup is error-prone, inconsistent, and difficult to reproduce.This tutorial shows how to set up a f...

---
### [Avoid the massive end-to-end tax of default full history clones](https://about.gitlab.com/blog/git-clone-override-policy/)
*2026-08-18*

It's easy to think of git clone as a client-side operation, but the settings of this operation impact the server side and all networks in between. When you run a default full history clone, the server has to walk the entire history, build a pack file for it (that's what &quot;coun...

---

## Aggiornamento 2026-08-18

### [Coding Agent Horror Stories: The Command You Already Approved](https://www.docker.com/blog/coding-agent-horror-stories-the-command-you-already-approved/)
*Tue, 18 Au*

Learn how AI coding agents can run attacker code through commands you already approved and how Docker Sandboxes limit what an attack can reach.

---
### [Cloud Native platform sovereignty through multi-plane architecture](https://www.cncf.io/blog/2026/08/18/cloud-native-platform-sovereignty-through-multi-plane-architecture/)
*Tue, 18 Au*

When people talk about cloud sovereignty, the conversation often starts with regions: where a workload runs and where its data is stored. But choosing a region is only part of the story. The architecture of the...

---

## Aggiornamento 2026-08-18

### [Critical remote code execution in Serena, a popular MCP coding agent](https://about.gitlab.com/blog/critical-rce-in-serena/)
*2026-08-17*

Serena, one of the most widely used AI coding agents, ran attacker-supplied code the moment a developer opened a project. GitLab's Threat Research Group found a critical server-side template injection (GH...

---
### [Welcome Falkey the Falco and Ky the Kyverno Pyrenees](https://www.cncf.io/blog/2026/08/17/welcome-falkey-the-falco-and-ky-the-kyverno-pyrenees/)
*Mon, 17 Au*

If you have yet to meet Phippy, she’s a friendly PHP app exploring the cloud native world with her pals. Over the last decade, Phippy’s circle has grown to include eighteen friends, with the newest members...

---
### [CNCF Announces Kubeflow’s Graduation, Solidifying a Standard for Cloud Native AI Operations](https://www.cncf.io/announcements/2026/08/17/cncf-announces-kubeflows-graduation-solidifying-the-standard-for-cloud-native-ai-operations/)
*Mon, 17 Au*

Milestone marks widespread enterprise adoption for automating end-to-end AI and machine learning lifecycles on Kubernetes Key Highlights SAN FRANCISCO — August 17, 2026 — The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems for cloud...

---

## Aggiornamento 2026-08-17

### [Make zero CVEs your new default](https://www.docker.com/blog/make-zero-cves-your-new-default/)
*Mon, 17 Au*

Now in Docker AI Governance: a single searchable record of every policy decision your agents trigger, streamed to the SIEM your security team already runs, so you can show what your agents did and what your policy stopped. Today, Docker AI Governance now streams every policy decision in your orga...

---

## Aggiornamento 2026-08-14

### [Reproducible ESP32 Firmware Development with Docker and Docker Sandboxes](https://www.docker.com/blog/reproducible-esp32-firmware-development-with-docker-and-docker-sandboxes/)
*Fri, 14 Au*

Build ESP32 firmware with reproducible Docker environments and use Docker Sandboxes for isolated AI-assisted development and hardware testing.

---
### [Eleven minutes, zero humans: Building a self-healing Kubernetes upgrade pipeline on Kairos](https://www.cncf.io/blog/2026/08/14/eleven-minutes-zero-humans-building-a-self-healing-kubernetes-upgrade-pipeline-on-kairos/)
*Fri, 14 Au*

Once upon a time, upgrading a Kubernetes control plane meant staying awake for it. SSH into every node. Run the upgrade by hand. Watch etcd health the whole time, hoping quorum holds through every reboot. This...

---

## Aggiornamento 2026-08-14

### [How I built a demo generator with GitLab Duo Agent Platform](https://about.gitlab.com/blog/agentic-click-through-demo/)
*2026-08-13*

A demo used to take me days to build — screenshots, narration, stitching it together in an external tool, chasing feedback — and every time the feature changed I'd have to start over. A few months ago, I handed most of that to an agent in GitLab Duo Agent Platform.<a href="https://about...

---

## Aggiornamento 2026-08-13

### [Lightweight Dragonfly Deployment: P2P Distribution Without the Database Stack](https://www.cncf.io/blog/2026/08/13/lightweight-dragonfly-deployment-p2p-distribution-without-the-database-stack/)
*Thu, 13 Au*

Dragonfly speeds up file and container image distribution using peer-to-peer (P2P) technology, but a standard installation deploys several components and dependencies. Beyond the Scheduler, Seed Client, and Client that move data, a traditional setup requires a...

---
### [LLMOps and platform engineering: Who should own the AI pipeline?](https://www.cncf.io/blog/2026/08/13/llmops-and-platform-engineering-who-should-own-the-ai-pipeline/)
*Thu, 13 Au*

A few years ago, getting a model into production meant a data scientist, a DevOps engineer, and a narrow set of tools: train it, test it, ship it, watch the dashboards. Large language models broke that...

---

## Aggiornamento 2026-08-13

### [Docker VMM Public Beta: A Complete Overhaul, Built for Performance](https://www.docker.com/blog/docker-vmm-public-beta/)
*Wed, 12 Au*

Docker VMM is now available in public beta for Mac and Windows. Learn what this means for performance, stability, and governance and how to try it yourself.

---
### [A sandbox is only as closed as what an AI agent can reach](https://about.gitlab.com/blog/ai-agent-sandbox/)
*2026-08-12*

In July, OpenAI and Hugging Face responsibly disclosed an OpenAI model under internal evaluation escaped its sandbox, reached the open internet, and accessed Hugging Face’s internal production infrastructure. The agent took datasets, cluster details, and cloud keys during the intrusion....

---

## Aggiornamento 2026-08-12

### [How GitLab tracks vulnerabilities through refactors and reformatting](https://about.gitlab.com/blog/improved-scope-offset-fingerprinting/)
*2026-08-12*

Every day, security scans face the same problem: an agent or a developer adds a comment, reformats a file, or moves a function, and a naive vulnerability tracker suddenly reports the same finding twice. Security teams end up re-triaging issues they already dismissed, which causes futile auditi...

---
### [Advancing AI model interoperability with Docker and ModelPack](https://www.cncf.io/blog/2026/08/12/advancing-ai-model-interoperability-with-docker-and-modelpack/)
*Wed, 12 Au*

The rise in the number of tools available for creating and running AI content has lowered the barrier of entry and offered the flexibility of choice when choosing the appropriate solution for a given use case....

---

## Aggiornamento 2026-08-12

### [How to Pretty-Print Your Kubernetes YAML as KYAML and Why You'd Want To](https://kubernetes.io/blog/2026/08/11/how-to-pretty-print-kubernetes-yaml-as-kyaml/)
*Tue, 11 Au*

YAML has been the standard way to write Kubernetes manifests for years. Every example, tutorial, and configuration file you come across is written in it. The problem isn't that YAML is a bad format. It's that YAML gives you a lot of choices, and not all of them are equally good for writing Kub...

---
### [CNCF Announces Graduation of Cloud Native Buildpacks, Advancing the Standard for Container Builds](https://www.cncf.io/announcements/2026/08/11/cncf-announces-graduation-of-cloud-native-buildpacks-advancing-the-standard-for-container-builds/)
*Tue, 11 Au*

Project reaches broad production adoption for transforming application source code into OCI-compliant container images across cloud environments Key Highlights: SAN FRANCISCO — Aug. 11, 2026 — The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems...

---

## Aggiornamento 2026-08-11

### [A practical guide to solving when zero+zero=two in mesh observability](https://www.cncf.io/blog/2026/08/11/a-practical-guide-to-solving-when-zerozerotwo-in-mesh-observability/)
*Tue, 11 Au*

A Service Mesh like Istio, together with Kiali gives you a lot on day one. You install the mesh, point Prometheus at it, and suddenly you have request rate, latency, error rate, and a fairly good...

---

## Aggiornamento 2026-08-11

### [Learning Cloud-Native Engineering Beyond Tutorials Through LFX](https://www.cncf.io/blog/2026/08/10/learning-cloud-native-engineering-beyond-tutorials-through-lfx/)
*Mon, 10 Au*

I joined the LFX mentorship expecting to spend three months writing documentation. A few weeks later, I was deploying OpenTelemetry Collectors across AWS EC2 instances, debugging networking problems between machines, and trying to understand why a...

---
### [CNCF Reveals KubeCon + CloudNativeCon North America 2026 Schedule, Adds New AI Inference + Agentic Track](https://www.cncf.io/announcements/2026/08/10/cncf-reveals-kubecon-cloudnativecon-north-america-2026-schedule-adds-new-ai-inference-agentic-track/)
*Mon, 10 Au*

Flagship event returns November 9–12 with sessions on production AI, platform engineering and cloud native security Key Highlights SAN FRANCISCO, Aug. 7, 2026 – The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems for cloud...

---

## Aggiornamento 2026-08-07

### [Does Kubernetes DRA Replace HAMi?](https://www.cncf.io/blog/2026/08/07/does-kubernetes-dra-replace-hami/)
*Fri, 07 Au*

Projects that want to share a GPU on Kubernetes have to work around an API instead of with it. The device plugin interface could count devices, and that was the whole vocabulary:&#160;nvidia.com/gpu: 1. It meant one...

---
### [Shadow AI in CI/CD: Threat-modeling the path from developer laptop to Kubernetes](https://www.cncf.io/blog/2026/08/07/shadow-ai-in-ci-cd-threat-modeling-the-path-from-developer-laptop-to-kubernetes/)
*Fri, 07 Au*

Artificial intelligence is becoming part of daily software delivery, often before it becomes part of the security architecture. That gap has a name: Shadow AI. It is any AI tool, model, agent, extension, or integration used...

---

## Aggiornamento 2026-08-07

### [How we took malware advisories beyond npm](https://github.blog/security/supply-chain-security/how-we-took-malware-advisories-beyond-npm/)
*Thu, 06 Au*

GitHub malware advisories no longer stop at npm. Here's how we wired OpenSSF's malicious-packages data into the Advisory Database, and why we built the pipeline paranoid.
The post How...

---
### [GitLab Secrets Manager adds ESO, Terraform, API support](https://about.gitlab.com/blog/gitlab-secrets-manager-add-eso-terraform-api-support/)
*2026-08-06*

Today, you might maintain separate secret stores for CI/CD, Kubernetes, and Terraform. However, that leaves multiple tools to manage, access models to keep in sync, and audit trails to correlate when something goes wrong.GitLab Secrets Manager now supports External Secrets Operator (ESO...

---
### [Confidential AI for GitLab Self-Hosted](https://about.gitlab.com/blog/confidential-ai-for-gitlab-self-hosted/)
*2026-08-06*

Your developers want AI coding agents. Your source code is regulated IP that can't be sent to a third-party AI service, and your compliance team has said so in writing. The usual escape hatch, standing up your own GPU cluster and running the models yourself, means buying scarce hardware, hirin...

---

## Aggiornamento 2026-08-06

### [LitmusChaos Q1-Q2 2026 update: community, contributions, and project progress](https://www.cncf.io/blog/2026/08/06/litmuschaos-q1-q2-2026-update-community-contributions-and-project-progress/)
*Thu, 06 Au*

About LitmusChaos LitmusChaos is an open source chaos engineering platform that helps teams identify weaknesses and potential outages in their infrastructure by running controlled chaos experiments. Built on cloud native principles, LitmusChaos enables teams to validate...

---
### [K8gb becomes a CNCF incubating project](https://www.cncf.io/announcements/2026/08/05/k8gb-becomes-a-cncf-incubating-project/)
*Wed, 05 Au*

The CNCF Technical Oversight Committee (TOC) has voted to accept Kubernetes Global Balancer (K8gb) as a CNCF incubating project.&#160; About K8gb K8gb is an open source, cloud native Global Server Load Balancing (GSLB) solution designed specifically...

---

## Aggiornamento 2026-08-05

### [OpenCost 1.121.0: First-of-a-kind Kubernetes inference cost tracking](https://www.cncf.io/blog/2026/08/05/opencost-1-121-0-first-of-a-kind-kubernetes-inference-cost-tracking/)
*Wed, 05 Au*

Your GPU bill is rising. Your models are serving billions of tokens. Yet one question remains unanswered: what does each token actually cost? This is not a hypothetical problem. Platform teams today operate in a fog...

---

## Aggiornamento 2026-08-04

### [Gateway API v1.6: TCPRoute and UDPRoute Graduate to Standard](https://kubernetes.io/blog/2026/08/03/gateway-api-v1-6-release/)
*Mon, 03 Au*

The Kubernetes SIG Network community is thrilled to share the release of Gateway API v1.6.0, which was released on June 30th of this year!
Gat...

---
### [You can’t debug what you can’t see — Observability for AI Agents](https://www.cncf.io/blog/2026/08/04/you-cant-debug-what-you-cant-see-observability-for-ai-agents/)
*Tue, 04 Au*

Traditional APM can’t tell you why your agent spent far more than usual asking the same question three times. We’ve been running AI agents in production for months. The hardest part isn’t building them, it’s understanding...

---

## Aggiornamento 2026-08-03

### [Empty sandboxes break developer experience](https://www.docker.com/blog/empty-sandboxes-break-developer-experience/)
*Mon, 03 Au*

Learn how Docker Sandbox kits turn empty sandboxes into productive development environments with repeatable tooling, credentials, and configuration.

---
### [Docker AI Governance: Audit Logs, Now Where Your Security Team Already Works](https://www.docker.com/blog/docker-ai-governance-audit-logs-now-where-your-security-team-already-works/)
*Mon, 03 Au*

Now in Docker AI Governance: a single searchable record of every policy decision your agents trigger, streamed to the SIEM your security team already runs, so you can show what your agents did and what your policy stopped. Today, Docker AI Governance now streams every policy decision in your orga...

---
### [Secure every commit to production with Claude and GitLab](https://about.gitlab.com/blog/claude-security-and-gitlab/)
*2026-08-03*

Agentic coding is moving faster than many enterprise governance programs can keep up with. Coding assistants, like the Claude security guidance plugin and Cla...

---

## Aggiornamento 2026-08-01

### [Kubernetes v1.37 Sneak Peek](https://kubernetes.io/blog/2026/07/31/kubernetes-v1-37-sneak-peek/)
*Fri, 31 Ju*

As we get closer to the release date for Kubernetes v1.37, the project develops and matures,
features may be deprecated, removed, or replaced with better ones for the project's overall
health. This blog outlines some of the planned changes for the Kubernetes v1.37 release that the
release team...

---
### [Docker OIDC connections for GitHub Actions available for Docker Orgs](https://www.docker.com/blog/docker-oidc-connections-for-github-actions-available-for-docker-orgs/)
*Fri, 31 Ju*

Eliminate Stored Credentials in Your CI/CD Pipelines TL;DR: Docker now supports OpenID Connect (OIDC) for GitHub Actions. Your workflows can authenticate with short-lived, per-run tokens instead of stored PATs or OATs. No secrets to rotate, no credentials to leak.  GitHub OIDC connections are ava...

---

## Aggiornamento 2026-07-31

### [How to govern agentic AI, MCPs, and AI code assistants](https://about.gitlab.com/blog/govern-agentic-ai-mcps-code-assistants/)
*2026-07-31*

AI code completion built human review into the process by design. A developer types, a suggestion appears, and a human decides whether to accept it. A person looked at every line before it shipped.Agentic AI breaks that review loop. An agent can open a merge request, call a tool, modify...

---

## Aggiornamento 2026-07-31

### [The Future of Agentic AI Depends on Openness and Trust. That’s Why Docker Is Joining Nvidia’s Open Secure AI Alliance.](https://www.docker.com/blog/docker-joins-nvidia-open-secure-ai-alliance/)
*Thu, 30 Ju*

Docker joins NVIDIA's Open Secure AI Alliance to help build the security, governance, and trust frameworks that agentic AI systems demand.

---
### [Scaling Kubernetes pods with KEDA based on Amazon SQS queue depth](https://www.cncf.io/blog/2026/07/31/scaling-kubernetes-pods-with-keda-based-on-amazon-sqs-queue-depth/)
*Fri, 31 Ju*

In event-driven Kubernetes architectures, CPU and memory utilization often fail to reflect real system pressure. A worker pod may sit idle from a CPU perspective while thousands of messages pile up in an Amazon SQS queue....

---
### [Runtime Supply Chain Verification using the Node Resource Interface (NRI)](https://www.cncf.io/blog/2026/07/30/runtime-supply-chain-verification-using-the-node-resource-interface-nri/)
*Thu, 30 Ju*

The widely used container supply chain verification tools today operate at the Kubernetes API layer as admission webhooks (such as Kyverno, OPA Gatekeeper, and Sigstore Policy Controller). They intercept pod creation, check signatures and attestations, and...

---

## Aggiornamento 2026-07-30

### [How the controller-runtime Cache Actually Works, and Why Your Controller Does Not Crash the API Server](https://kubernetes.io/blog/2026/07/29/controller-runtime-cache-explained/)
*Wed, 29 Ju*

Kubernetes has long been the default platform for distributed workloads, and writing your own
controller for it is now a matter of a few hours. The common path — Golang, using kubebuilder on top of
controller-runtime — gives you a project scaffold, types, and a reconc...

---
### [Why GitLab signed the Open Weights and American AI Leadership letter](https://about.gitlab.com/blog/open-weight-model-letter/)
*2026-07-29*

This week GitLab signed the Open Weights and American AI Leadership letter, joining a long list of other technology companies that support a strong, open AI ecosystem.The letter argues that...

---
### [CNCF Announces Schedule for Debut Observability Summit Europe](https://www.cncf.io/announcements/2026/07/28/cncf-announces-schedule-for-debut-observability-summit-europe/)
*Tue, 28 Ju*

Summit gathers practitioners, contributors and engineers to advance open observability standards and practices Key Highlights SAN FRANCISCO, July 28, 2026—The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems for cloud native software, today announced the...

---

## Aggiornamento 2026-07-29

### [Welcome CoHDI to the CNCF: Evolving Kubernetes into composable disaggregated infrastructures](https://www.cncf.io/blog/2026/07/28/welcome-cohdi-to-the-cncf-evolving-kubernetes-into-composable-disaggregated-infrastructures/)
*Wed, 29 Ju*

We are thrilled to announce that CoHDI has officially been accepted as a Cloud Native Computing Foundation (CNCF) Sandbox project! This acceptance into the CNCF Sandbox marks an important milestone in CoHDI’s journey. We would like...

---
### [How Japan’s 250% Training Surge is Shaping Global AI Talent](https://www.cncf.io/blog/2026/07/28/how-japans-250-training-surge-is-shaping-global-ai-talent/)
*Tue, 28 Ju*

The first KubeCon + CloudNativeCon Japan took place in Tokyo in June 2025 and kicked off a cloud native skills boom in the region. In the twelve months since the conference, Kubernetes exams taken in Japan...

---
### [Kubeflow unveils new cloud native innovations to supercharge AI](https://www.cncf.io/blog/2026/07/28/kubeflow-unveils-new-cloud-native-innovations-to-supercharge-ai/)
*Tue, 28 Ju*

The Kubeflow news coming out of Kubecon + CloudNativeCon Japan 2026 highlights several significant advancements and community initiatives.&#160; The Kubeflow project is rapidly advancing toward CNCF Graduation, emphasizing its evolution into a mature, production-ready ML ecosystem....

---

## Aggiornamento 2026-07-29

### [Your Kubernetes health checks are accidentally waking your services. Here’s the fix.](https://www.cncf.io/blog/2026/07/29/your-kubernetes-health-checks-are-accidentally-waking-your-services-heres-the-fix/)
*Wed, 29 Ju*

Scale-to-zero breaks when health checks scale you back up. Learn how KubeElasti&#8217;s ProbeResponse lets Kubernetes services stay genuinely idle — while keeping load balancers and uptime monitors happy. Scale-to-zero sounds perfect on paper. Idle service. No...

---
### [CNCF and SlashData Report Finds Japan’s Cloud Native Community Reaches Nearly 1 Million Developers](https://www.cncf.io/announcements/2026/07/28/cncf-and-slashdata-report-finds-japans-cloud-native-community-reaches-nearly-1-million-developers/)
*Wed, 29 Ju*

New research finds 100,000 of Japan’s AI developers now leverage cloud native technologies Key Highlights: YOKOHAMA – KubeCon + CloudNativeCon Japan —July 29, 2026— The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems for cloud...

---
### [Subaru Wins CNCF End User Case Study Contest for Accelerating AI Development with Cloud Native Infrastructure](https://www.cncf.io/announcements/2026/07/28/subaru-wins-cncf-end-user-case-study-contest-for-accelerating-ai-development-with-cloud-native-infrastructure/)
*Wed, 29 Ju*

New architecture reduced AI container image pull times by 60x while automating workflows for next-generation driver assistance systems Key Highlights YOKOHAMA – KUBECON + CLOUDNATIVECON JAPAN — July 29, 2026 — The Cloud Native Computing Foundation®...

---

## Aggiornamento 2026-07-28

### [Coding Agent Horror Stories: The 29 Million Secret Problem](https://www.docker.com/blog/coding-agent-horror-stories-the-29-million-secret-problem/)
*Tue, 28 Ju*

Learn how AI coding agents can expose credentials in supply chain attacks and how Docker Sandboxes keep secrets out of an agent's reach.

---

## Aggiornamento 2026-07-28

### [Claude Opus 5 on GitLab: Reasoning built for the hard tasks](https://about.gitlab.com/blog/claude-opus-5-on-gitlab-duo-agent-platform/)
*2026-07-27*

A mistake on a routine task can cost you a minute. A mistake on a large refactor or a debugging trail spanning months of commit history can cost far more, as it compounds silently over hundreds of exchanges. By the time you catch it, every step built on top of it needs unwinding, too. That's t...

---

## Aggiornamento 2026-07-27

### [Federating clusters for zero-downtime Kubernetes](https://www.cncf.io/blog/2026/07/27/federating-clusters-for-zero-downtime-kubernetes/)
*Mon, 27 Ju*

Every multi-region setup eventually meets the same awkward moment: a whole cluster goes away, and the identical copy of your service running two regions over might as well not exist, because nothing is wired to treat...

---

## Aggiornamento 2026-07-25

### [Agentic AI Needs Guardrails, Not Guesswork](https://www.docker.com/blog/agentic-ai-needs-guardrails-not-guesswork/)
*Fri, 24 Ju*

Docker brought together enterprise security leaders to tackle agentic AI's biggest challenge: how to govern AI agents without slowing developers down. Here's what they said.

---

## Aggiornamento 2026-07-24

### [My LFX mentorship journey with kgateway](https://www.cncf.io/blog/2026/07/24/my-lfx-mentorship-journey-with-kgateway/)
*Fri, 24 Ju*

Open source has been a defining part of my career for many years. As an engineer working in the cloud native ecosystem, I have spent the last five years building and contributing to technologies around Kubernetes,...

---
### [OpenTelemetry has graduated… Now what?](https://www.cncf.io/blog/2026/07/24/opentelemetry-has-graduated-now-what/)
*Fri, 24 Ju*

In case you missed it:&#160;OpenTelemetry (OTel) has officially achieved CNCF graduated status! It now stands proudly alongside amazing open source projects such as&#160;Kubernetes&#160;and&#160;Prometheus, to name just a few. It’s been a long journey, and we’re very...

---
### [Launch of the AI Infra SIG under the CNCF Japan chapter: First meetup and call for speakers](https://www.cncf.io/blog/2026/07/23/launch-of-the-ai-infra-sig-under-the-cncf-japan-chapter-first-meetup-and-call-for-speakers/)
*Fri, 24 Ju*

Japanese article follows English one. As we all know, AI is advancing from generative AI to agents, driving growing demand for scalable, efficient infrastructure. Kubernetes and the broader Cloud Native ecosystem are becoming increasingly critical foundations...

---

## Aggiornamento 2026-07-23

### [Sustaining OpenTelemetry: What a 10-week contributor cohort actually looks like](https://www.cncf.io/blog/2026/07/23/sustaining-opentelemetry-what-a-10-week-contributor-cohort-actually-looks-like/)
*Thu, 23 Ju*

A follow-up to our earlier post: &#8220;Sustaining OpenTelemetry: Moving from Dependency Management to Stewardship&#8221; *** In April 2026, the Cloud Native Computing Foundation (CNCF), the OpenTelemetry (OTel) project, and Bloomberg&#8217;s Open Source Program Office came together...

---
### [When Kubeflow meets Cilium: Debugging 60% idle GPUs in Kubernetes](https://www.cncf.io/blog/2026/07/23/when-kubeflow-meets-cilium-debugging-60-idle-gpus-in-kubernetes/)
*Thu, 23 Ju*

The symptom that made no sense The first time we saw it, we didn&#8217;t trust the dashboard. A distributed training job was scheduled and healthy — every pod was running, no crashes, no OOMKills, nothing in...

---

## Aggiornamento 2026-07-23

### [Modernize Java with Cursor and GitLab](https://about.gitlab.com/blog/modernize-java-with-cursor-and-gitlab/)
*2026-07-22*

&quot;Modernize Java 8 to Java 21&quot; sounds like one task. It is not. It touches the build, the runtime, dependencies, APIs, concurrency, tests, containers, and production behavior, often all at once. Ask an agent to do all of that in one prompt, and you get one enormous merge request that ...

---
### [The future of AI is community driven and open](https://www.cncf.io/blog/2026/07/23/the-future-of-ai-is-community-driven-and-open/)
*Thu, 23 Ju*

Kubernetes has become the de facto operating system for AI. In CNCF&#8217;s 2025 Annual Cloud Native Survey, 82% of container users now run Kubernetes in production, and 66% of organizations hosting generative AI use it to...

---
### [Confidential Containers becomes a CNCF incubating project](https://www.cncf.io/blog/2026/07/22/confidential-containers-becomes-a-cncf-incubating-project/)
*Wed, 22 Ju*

The CNCF Technical Oversight Committee (TOC) has voted to accept Confidential Containers as a CNCF incubating project. About Confidential Containers Confidential Containers addresses the need to protect data in use within cloud native environments. While data...

---

## Aggiornamento 2026-07-22

### [Agentic AI Needs Guardrails, Not Guesswork](https://www.docker.com/blog/agentic-ai-security-ciso-panel/)
*Wed, 22 Ju*

Docker brought together enterprise security leaders to tackle agentic AI's biggest challenge: how to govern AI agents without slowing developers down. Here's what they said.

---
### [Multi-Cluster databases on Kubernetes: Architecture and deployment](https://www.cncf.io/blog/2026/07/22/multi-cluster-databases-on-kubernetes-architecture-and-deployment/)
*Wed, 22 Ju*

Introduction Running a database on Kubernetes is well understood. Running one that survives a complete regional failure, a corrupted control plane, or a severed network requires a fault-resistant architecture. This post walks through how to build...

---

## Aggiornamento 2026-07-22

### [I made a policy engine think it was in production](https://www.cncf.io/blog/2026/07/22/i-made-a-policy-engine-think-it-was-in-production/)
*Wed, 22 Ju*

Kyverno is a Kubernetes-native policy engine that validates, mutates, and generates resources before workloads reach your cluster, enforcing security and compliance rules as code, without requiring a separate policy language. Enterprise teams running Kyverno policies in...

---

## Aggiornamento 2026-07-21

### [Automate work item assignment with a "Work item created" trigger](https://about.gitlab.com/blog/how-to-use-a-work-item-created-trigger/)
*2026-07-20*

A new, event-driven trigger in GitLab Duo Agent Platform lets flows fire the moment a work item is created, turning triage and assignment from a manual, all-day chore into automation that runs in seconds. This comprehensi...

---
### [Platform engineering for the agentic enterprise: Managing applications, resources, and AI agents](https://www.cncf.io/blog/2026/07/21/platform-engineering-for-the-agentic-enterprise-managing-applications-resources-and-ai-agents/)
*Tue, 21 Ju*

Platform engineering is evolving Platform engineering has become one of the defining disciplines of the cloud native era. As organizations embraced Kubernetes, microservices, GitOps, and distributed architectures, the complexity of building and operating software grew beyond...

---
### [Why your agent needs access to your documentation](https://www.cncf.io/blog/2026/07/21/why-your-agent-needs-access-to-your-documentation/)
*Tue, 21 Ju*

What 1,192 agent conversations taught us about knowledge base search A few months ago we shipped an agent inside our own product. It lives in our web app and lets users ask questions about their deployment,...

---

## Aggiornamento 2026-07-20

### [Coding Agent Horror Stories: The Agent That Deleted Production](https://www.docker.com/blog/coding-agent-horror-stories-the-agent-that-deleted-production/)
*Mon, 20 Ju*

Learn how an AI coding agent caused a 13-hour outage and how Docker Sandboxes help reduce risk with scoped identities and isolated execution.

---
### [GitLab Transcend Hackathon: What developers built on GitLab Orbit](https://about.gitlab.com/blog/gitlab-transcend-hackathon-orbit/)
*2026-07-20*

We gave a few thousand developers GitLab Orbit. Then we got out of the way. The community responded with creative solutions to real production problems slowing down their teams. The same problems you hit every week: What does this change break, which tests actually matter, and what wil...

---
### [ArgoCon Japan 2026: Meeting the Maintainers, enterprise insights, and the road to Argo CD 3.5](https://www.cncf.io/blog/2026/07/20/argocon-japan-2026-meeting-the-maintainers-enterprise-insights-and-the-road-to-argo-cd-3-5/)
*Mon, 20 Ju*

A special half-day ArgoCon Japan (1:30pm &#8211; 6:30pm) will be held July 28, 2026 in Yokohama, Japan as a colocated event with KubeCon + CloudNativeCon. This is a chance to hear from and meet both end...

---

## Aggiornamento 2026-07-17

### [Flipkart and LitmusChaos at KubeCon + CloudNativeCon India 2026: A recap](https://www.cncf.io/blog/2026/07/17/flipkart-and-litmuschaos-at-kubecon-cloudnativecon-india-2026-a-recap/)
*Fri, 17 Ju*

KubeCon + CloudNativeCon India 2026 brought the cloud native community to Mumbai on June 18-19. For LitmusChaos, this was not just another conference. It was one of our most significant events to date. We walked away...

---
### [CNCF Strengthens Partnership with Broadcom as a Platinum Member to Advance AI-Ready Cloud Native Infrastructure](https://www.cncf.io/announcements/2026/07/16/cncf-strengthens-partnership-with-broadcom-as-a-platinum-member-to-to-advance-ai-ready-cloud-native-infrastructure/)
*Thu, 16 Ju*

Collaboration with CNCF reflects Broadcom’s continued investment in open source innovation, cloud native resilience and the technologies powering the next generation of AI workloads Key Highlights SAN FRANCISCO, California&#160; — July 16, 2026 — The Cloud...

---

## Aggiornamento 2026-07-17

### [Turn multi-step software delivery into agentic flows you can trust](https://about.gitlab.com/blog/multi-step-software-delivery-with-agentic-flows/)
*2026-07-16*

Knowing what to do next in software development is rarely the hard part. Doing it again in the exact same steps — implement an issue, fix a pipeline, review a merge request — is. Chat that only provides answers still leaves every handoff to you. Homegrown scripts don’t inherit changes in acces...

---
### [Bring GitLab Duo Agent Platform to your terminal](https://about.gitlab.com/blog/gitlab-duo-cli-generally-available/)
*2026-07-16*

Most of the work for software delivery doesn’t happen only in the editor. Pipelines fail. Tests break. Vulnerabilities show up. And a lot of that work starts and ends at the command line.Agentic AI in the terminal that only understands code can’t help with any of that. A standalone assi...

---
### [When a version bump breaks your build, GitLab fixes it](https://about.gitlab.com/blog/dependency-scanning-auto-remediation/)
*2026-07-16*

AI is writing more code and pulling in more dependencies, increasing application risk. Most of that exposure isn't from code your team actively chose. A 2025 study of the Maven ecosystem found vulnerabilities reaching roughly 63% of latest ...

---

## Aggiornamento 2026-07-16

### [The Developer Has Changed. So Should Developer Conferences](https://www.docker.com/blog/docker-wearedevelopers-world-congress-north-america-2026/)
*Thu, 16 Ju*

Discover why Docker is co-hosting WeAreDevelopers World Congress North America and how AI agents are transforming software development and developer communities.

---
### [Forrester Consulting: GitLab Duo Agent Platform delivers 400% ROI](https://about.gitlab.com/blog/gitlab-duo-agent-platform-delivers-400-percent-roi/)
*2026-07-16*

A new Forrester Consulting Total Economic Impact™ study found that organizations using GitLab Duo Agent Platform achieve a 400% return on investment and $7.5 million in net present value over three years — wi...

---

## Aggiornamento 2026-07-16

### [Running a self-hosted LLM in Kubernetes with vLLM](https://www.cncf.io/blog/2026/07/16/running-a-self-hosted-llm-in-kubernetes-with-vllm/)
*Thu, 16 Ju*

Running large language model (LLM) workloads in-house is one of several patterns teams adopt alongside managed API services. Managed API services are convenient and well suited to many workloads. Self-hosting is a complementary option that some...

---
### [HAMi becomes a CNCF incubating project](https://www.cncf.io/blog/2026/07/15/hami-becomes-a-cncf-incubating-project/)
*Wed, 15 Ju*

The CNCF Technical Oversight Committee (TOC) has voted to accept HAMi as a CNCF incubating project.&#160; About HAMi Modern AI infrastructure teams run into the same problem over and over: expensive GPUs often sit fragmented and...

---

## Aggiornamento 2026-07-15

### [Building a Custom Metrics Exporter for Kubernetes](https://kubernetes.io/blog/2026/07/14/custom-metrics-exporter-kubernetes/)
*Tue, 14 Ju*

Kubernetes ships with built-in awareness of CPU and memory, but most
real-world scaling decisions depend on signals that live entirely outside
that narrow window: how many messages are waiting in a queue, how long
the last batch job took, how many active WebSocket connections a pod is
holding....

---
### [KeycloakCon Japan 2026: Navigating cloud native identity and the AI frontier](https://www.cncf.io/blog/2026/07/14/keycloakcon-japan-2026-navigating-cloud-native-identity-and-the-ai-frontier/)
*Tue, 14 Ju*

The countdown is officially on. In just a few weeks, the cloud-native ecosystem meets in Yokohama for KubeCon + CloudNativeCon Japan 2026. Taking place on Tuesday, July 28 from 09:00 – 12:30, KeycloakCon Japan brings together...

---

## Aggiornamento 2026-07-14

### [Is a Pod the right deployment unit for an AI agent?](https://www.cncf.io/blog/2026/07/14/is-a-pod-the-right-deployment-unit-for-an-ai-agent/)
*Tue, 14 Ju*

When we first started building kagent, we didn&#8217;t run every agent in its own Kubernetes Pod, Service, and ServiceAccount. Instead, agents were simply executed inside the kagent runtime. It was the simplest architecture possible: one runtime...

---

## Aggiornamento 2026-07-14

### [Operating AI/ML Workloads on Kubernetes: A Headlamp Plugin for Kubeflow](https://kubernetes.io/blog/2026/07/13/introducing-headlamp-plugin-for-kubeflow/)
*Mon, 13 Ju*

Kubernetes has quietly become the default platform for AI and machine learning. Whether you run notebook servers for data scientists, schedule distributed training jobs, tune hyperparameters, or orchestrate multi-step ML pipelines, those workloads increasingly land on a Kubernetes cluster. <a ...

---
### [Kubernetes Dashboard to Headlamp: A Step-by-Step Guide](https://kubernetes.io/blog/2026/07/13/kubernetes-dashboard-to-headlamp/)
*Mon, 13 Ju*

1. Before you start: know what is changingKubernetes Dashboard and Headlamp both show what is running in a cluster, but they work differently. When Headla...

---

## Aggiornamento 2026-07-10

### [Navigating the ingress-NGINX retirement](https://www.cncf.io/blog/2026/07/09/navigating-the-ingress-nginx-retirement/)
*Thu, 09 Ju*

1. The Post-March 2026 landscape ⚠ The CatalystAcknowledge the March 2026 retirement of the Kubernetes SIG Network ingress-nginx controller. Staying on this controller introduces severe operational risks, including unpatched CVEs and a complete halt of feature...

---

## Aggiornamento 2026-07-09

### [Green DevOps: Why carbon measurement belongs in your CI/CD pipeline](https://about.gitlab.com/blog/green-devops-carbon-measurement-cicd-pipeline/)
*2026-07-09*

A typical software team runs hundreds of CI/CD jobs a day. Each one runs on compute and burns energy that doesn't show up in your pipeline logs, including its carbon impact.
That invisibility is exactly the problem.You can't reduce what you don't measure.Eco CI a...

---

## Aggiornamento 2026-07-09

### [Announcing etcd v3.7.0](https://kubernetes.io/blog/2026/07/08/announcing-etcd-3.7/)
*Wed, 08 Ju*

This article is a mirror of the original announcement
Today, SIG etcd is releasing etcd v3.7.0, the latest minor release of the popular distributed key...

---
### [How we used AI agents to migrate GitLab rate limiting](https://about.gitlab.com/blog/ai-agents-for-migrating-rate-limiting-system/)
*2026-07-08*

A small team at GitLab spent the past few weeks running an experiment: Could we use AI agents to migrate part of our legacy rate-limiting system without dropping the safety bar?Short answer: yes. AI agents do work. They can also expose weaknesses in how you usually work. The pod, the lo...

---
### [The CNCF Data Storage in Cloud Native AI White Paper](https://www.cncf.io/report-whitepaper/2026/07/08/the-cncf-data-storage-in-cloud-native-ai-white-paper/)
*Wed, 08 Ju*

Deploying Artificial Intelligence (AI) and Machine Learning (ML) workloads at scale has become a primary objective for modern enterprises. However, moving these data-heavy, stateful workloads into cloud native infrastructure introduces massive data bottlenecks. To help organizations...

---

## Aggiornamento 2026-07-06

### [Evolving platform engineering for AI-native workloads](https://www.cncf.io/blog/2026/07/06/evolving-platform-engineering-for-ai-native-workloads/)
*Mon, 06 Ju*

Platform Engineering 1.0 delivered real value.&#160;Golden paths accelerated deployment. Internal Developer Platforms (IDPs) reduced cognitive load for developers. Self-service infrastructure gave developers back hours they had been spending filing tickets. Pipelines provided a standard vehicle t...

---

## Aggiornamento 2026-07-03

### [How data sovereignty is changing cloud native infrastructure design](https://www.cncf.io/blog/2026/07/03/how-data-sovereignty-is-changing-cloud-native-infrastructure-design/)
*Fri, 03 Ju*

The core issue isn&#8217;t where your server sits. It&#8217;s who can be compelled to hand over what&#8217;s on it. For years, cloud providers treated sovereignty as a geography problem. Pick a region. Choose a country. Keep...

---
### [(re)introducing kpt: Your toolchain for infrastructure automation](https://www.cncf.io/blog/2026/07/02/reintroducing-kpt-your-toolchain-for-infrastructure-automation/)
*Thu, 02 Ju*

What is kpt? The opening tagline of the kpt documentation describes it as &#8220;&#8230; a package-centric toolchain that enables a WYSIWYG configuration authoring, automation, and delivery experience, which simplifies managing Kubernetes platforms and KRM-driven infrastructure at...

---

## Aggiornamento 2026-07-01

### [Why AI Agents Need Isolation](https://www.docker.com/blog/why-ai-agents-need-isolation/)
*Wed, 01 Ju*

Learn why AI agent isolation matters, how Docker SBX enables safer AI workflows, and how Sandbox Kits help. Written by Docker Captain Karan Verma.

---

## Aggiornamento 2026-07-01

### [Claude Sonnet 5 on GitLab: More reliable, more efficient](https://about.gitlab.com/blog/claude-sonnet-5-on-gitlab/)
*2026-06-30*

Anthropic’s Claude Sonnet 5 is now available on GitLab Duo Agent Platform across all tiers and deployment models through GitLab's AI Gateway. Claude Sonnet 5 is built for work that agents assist software teams with every day...

---
### [Understanding dynamic resource allocation in Kubernetes](https://www.cncf.io/blog/2026/07/01/understanding-dynamic-resource-allocation-in-kubernetes/)
*Wed, 01 Ju*

Dynamic Resource Allocation (DRA) recently reached GA in Kubernetes v1.35, and I believe many of us are eager to give it a try. Adding to the momentum, NVIDIA has moved dra-driver-nvidia-gpu into Kubernetes SIGs, with the...

---

## Aggiornamento 2026-06-29

### [OTel and mesh-derived metrics: A 2026 reference](https://www.cncf.io/blog/2026/06/29/otel-and-mesh-derived-metrics-a-2026-reference/)
*Mon, 29 Ju*

If you already run an OpenTelemetry pipeline, you have good visibility into what your applications are doing. This blog post is about what you don’t see yet: the east-west traffic between your services, measured at the...

---
### [etcd-operator joins Cozystack with a new v1alpha2 API](https://www.cncf.io/blog/2026/06/29/etcd-operator-joins-cozystack-with-a-new-v1alpha2-api/)
*Mon, 29 Ju*

The etcd-operator project, which develops an operator for deploying and maintaining etcd clusters on Kubernetes, has been donated to the Cozystack project. Alongside the donation, a from-scratch implementation of the operator has been published under a...

---

## Aggiornamento 2026-06-27

### [Open source maintainership in the age of AI](https://kubernetes.io/blog/2026/06/26/open-source-maintainership-in-the-age-of-ai/)
*Fri, 26 Ju*

AI has really changed the game around software development.
More people are leveraging AI than ever to contribute patches to projects they use.
To me, this is a good thing as more folks will contribute patches rather than fork or not fix them.
The main problem is that AI has made generating co...

---
### [Security Profiles Operator v1: Stable APIs, Security Hardened, and Shaping Upstream Kubernetes](https://www.cncf.io/blog/2026/06/26/security-profiles-operator-v1-stable-apis-security-hardened-and-shaping-upstream-kubernetes/)
*Fri, 26 Ju*

Linux provides powerful kernel-level security mechanisms, seccomp, SELinux, and AppArmor, that restrict what containerized workloads can do. Each uses profiles that define permitted behavior, but writing, distributing, and maintaining those profiles by hand is tedious and...

---
### [Securing CI/CD for an open source project, part 3: Credentials, verification, and what’s next](https://www.cncf.io/blog/2026/06/26/securing-ci-cd-for-an-open-source-project-part-3-credentials-verification-and-whats-next/)
*Fri, 26 Ju*

This is the third and final post in a series on how Cilium hardens its CI/CD pipeline. Part 1 covered access control and Part 2 covered dependency hardening. This post covers the last layer: keeping CI...

---

## Aggiornamento 2026-06-26

### [How to Generate an SBOM for Container Workflows](https://www.docker.com/blog/sbom-generation-for-container-workflows/)
*Thu, 25 Ju*

Learn when, where, and how to generate SBOMs for container images. Covers build-time vs. post-build approaches, quality criteria, and CI/CD integration.

---
### [EU Cyber Resilience Act: Overview, Requirements, and Timelines](https://www.docker.com/blog/eu-cyber-resilience-act-overview/)
*Thu, 25 Ju*

Learn what the EU Cyber Resilience Act requires, including SBOM mandates, vulnerability reporting, and compliance deadlines for container teams.

---
### [Google Antigravity agents get full context with GitLab Orbit](https://about.gitlab.com/blog/gitlab-orbit-and-google-antigravity/)
*2026-06-25*

Developers working in Google Antigravity can now install our lifecycle context graph,  GitLab Orbit, directly from the Antigravity MCP Store and give their agen...

---

## Aggiornamento 2026-06-26

### [Introducing the Cluster API plugin for Headlamp](https://kubernetes.io/blog/2026/06/25/headlamp-cluster-api-plugin/)
*Thu, 25 Ju*

Headlamp is an open-source, extensible Kubernetes SIG UI
project designed to let you explore, manage, and debug cluster resources directly
from a browser.
Cluster API (CAPI) is a Kubernetes sub-project
tha...

---
### [Inspect Volcano workloads faster with Headlamp](https://kubernetes.io/blog/2026/06/25/visual-context-volcano-headlamp-plugin/)
*Thu, 25 Ju*

Volcano is a cloud native batch scheduler for Kubernetes, built for high-performance computing, AI/ML, and other batch workloads.
Headlamp is an extensible Kubernetes web UI. With its plugin system, Headlamp can surfa...

---
### [See your serverless: introducing the Headlamp plugin for Knative](https://kubernetes.io/blog/2026/06/25/headlamp-knative-plugin/)
*Thu, 25 Ju*

Headlamp is an open-source, extensible Kubernetes SIG UI project designed to let you explore, manage, and debug cluster resources.
Knative brings serverless workloads to Kubernetes, handling traffic routing, autoscal...

---

## Aggiornamento 2026-06-25

### [Building a Cluster-Aware AI Agent with Kubernetes, Argo CD, and GitOps](https://www.cncf.io/blog/2026/06/25/building-a-cluster-aware-ai-agent-with-kubernetes-argo-cd-and-gitops/)
*Thu, 25 Ju*

A practical walkthrough of running a self-hosted, read-only AI agent inside a Kubernetes cluster, with the full CI/CD chain handled by GitHub Actions and Argo CD Image Updater. No data leaves the cluster, no cloud AI...

---

## Aggiornamento 2026-06-25

### [Spotlight on WG Device Management](https://kubernetes.io/blog/2026/06/24/wg-device-management-spotlight-2026/)
*Wed, 24 Ju*

The rising popularity of AI, Edge, and Telecommunications workloads on Kubernetes has led to new requirements for hardware management. We now need hardware specification beyond CPU time and memory allocations. This includes allocating GPUs, TPUs, network interfaces, and other hardware, sometim...

---
### [What is Software Supply Chain Security?](https://www.docker.com/blog/what-is-software-supply-chain-security/)
*Wed, 03 Ju*

Learn what software supply chain security is, why it matters, and how to protect every stage of your software delivery pipeline with container-based infrastructure and trusted content.

---
### [How to Secure AI Agents: A Practical Overview for Development Teams](https://www.docker.com/blog/how-to-secure-ai-agents/)
*Tue, 02 Ju*

Learn how to secure AI agents with practical overview on isolation, tool access control, identity management, and runtime monitoring for production deployments.

---

## Aggiornamento 2026-06-24

### [What is an SBOM (and Why Can’t You Ship Without One)?](https://www.docker.com/blog/what-is-an-sbom/)
*Tue, 23 Ju*

In Omdia's 2026 software supply chain security report, 73% of organizations that generate SBOMs say they enable more efficient vulnerability mitigation, yet 86% still find the generation process challenging. That gap between recognized value and operational difficulty is where most teams are stuc...

---

## Aggiornamento 2026-06-22

### [Telemetry that matters: Designing sustainable, high-impact observability pipelines](https://www.cncf.io/blog/2026/06/22/telemetry-that-matters-designing-sustainable-high-impact-observability-pipelines/)
*Mon, 22 Ju*

As system architectures grow increasingly complex, the cloud-native community faces a subtle but pressing challenge: we are drowning in our own telemetry data. It is easier than ever to instrument an application and collect signals, but...

---

## Aggiornamento 2026-06-19

### [CNCF and Linux Foundation Education Partner with Udemy to Provide a Unified Cloud Native Training & Certification Opportunity](https://www.cncf.io/announcements/2026/06/17/cncf-and-linux-foundation-education-partner-with-udemy-to-provide-a-unified-cloud-native-training-certification-opportunity/)
*Thu, 18 Ju*

Partnership combines Udemy training with CKA, CKAD, CKS, and CNPE exams into a unified purchasing process to simplify training for developers Key Highlights KUBECON + CLOUDNATIVECON INDIA, MUMBAI — June 18, 2026 — The Cloud Native...

---

## Aggiornamento 2026-06-19

### [One vulnerability view: From scanner coverage to AI governance](https://about.gitlab.com/blog/one-vulnerability-view/)
*2026-06-18*

Most enterprises use a handful of different security scanners, each configured and enforced, project by project. With no single view of what scanners run where, policies drift, blind spots go undetected, and important projects could silently go unprotected. With <a href="https://docs.gitlab.co...

---
### [AI Catalog updates for governance and operations](https://about.gitlab.com/blog/ai-catalog-updates-for-governance-and-operations/)
*2026-06-18*

Enterprise AI adoption often stalls not because the technology isn't ready, but because admins can't answer the question their security team is asking: What's actually running in our environment, and who put it there?<a href="https://docs.gitlab.com/releases/19/gitlab-19-1-released/" re...

---
### [KubeCon + CloudNativeCon, OpenInfra Summit and PyTorch Conference Unite in China to Scale AI](https://www.cncf.io/announcements/2026/06/18/kubecon-cloudnativecon-openinfra-summit-and-pytorch-conference-unite-in-china-to-scale-ai/)
*Thu, 18 Ju*

Schedule highlights global communities bridging cloud native infrastructure with AI stacks Key Highlights SHANGHAI — JUNE 18, 2026 — The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems for cloud native software, the OpenInfra Foundation,...

---

## Aggiornamento 2026-06-18

### [CNCF and SlashData Report Confirms India as One of the Largest Cloud Native Communities with 2.25 Million Developers](https://www.cncf.io/announcements/2026/06/17/cncf-and-slashdata-report-confirms-india-as-one-of-the-largest-cloud-native-communities-with-2-25-million-developers/)
*Thu, 18 Ju*

New research released at KubeCon + CloudNativeCon India highlights rising hybrid cloud adoption, platform engineering maturity and growing cloud native AI development Key Highlights: MUMBAI – KubeCon + CloudNativeCon India —June 18, 2026— The Cloud Native...

---
### [CNCF Welcomes New Silver Members as Global Demand for Cloud Native Infrastructure Grows](https://www.cncf.io/announcements/2026/06/17/cncf-welcomes-new-silver-members-as-global-demand-for-cloud-native-infrastructure-grows/)
*Thu, 18 Ju*

New organizations join CNCF as enterprises expand Kubernetes adoption for platform engineering and AI workloads MUMBAI – KubeCon + CloudNativeCon India —June 18, 2026— The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems for cloud...

---

## Aggiornamento 2026-06-18

### [GitLab named a Leader in the 2026 Gartner® Magic Quadrant™ for DevSecOps Platforms](https://about.gitlab.com/blog/gitlab-leader-2026-gartner-mq-devsecops-platforms/)
*2026-06-17*

For the fourth year running, Gartner has named GitLab a Leader in the 2026 Gartner® Magic Quadrant™ for DevSecOps Platforms. We believe this recognition reflects what our customers already see: The work of building software has moved past the editor, and the platform underneat...

---
### [Flipkart Wins CNCF End User Case Study Contest for Kubernetes and Chaos Engineering Scale](https://www.cncf.io/announcements/2026/06/17/flipkart-wins-cncf-end-user-case-study-contest-for-kubernetes-and-chaos-engineering-scale/)
*Thu, 18 Ju*

Integration of LitmusChaos with Kubernetes-native architecture drives production-grade reliability for India&#8217;s largest e-commerce platform Key Highlights KUBECON + CLOUDNATIVECON INDIA, MUMBAI, India — June 18, 2026 — The Cloud Native Computing Foundation® (CNCF®), which builds sustainable...

---
### [Expanding CARE: Passing CKS can now extend your CKA certification](https://www.cncf.io/blog/2026/06/17/expanding-care-passing-cks-can-now-extend-your-cka-certification/)
*Thu, 18 Ju*

A few months ago, CNCF introduced the CARE Program — Certification Advancement &#38; Recertification Experience — to make it easier for certified professionals to keep their credentials current as they continue growing their cloud native skills....

---

## Aggiornamento 2026-06-17

### [Why cloud native belongs at the heart of agentic AI: Lessons from building a multi-agent security platform on Kubernetes](https://www.cncf.io/blog/2026/06/17/why-cloud-native-belongs-at-the-heart-of-agentic-ai-lessons-from-building-a-multi-agent-security-platform-on-kubernetes/)
*Wed, 17 Ju*

In March, I gave a talk at KubeCon + CloudNativeCon Europe 2026 in Amsterdam. After the session, the same questions kept coming up on the CNCF Slack and in person: why build agentic AI on cloud...

---

## Aggiornamento 2026-06-17

### [Docker Content Trust: Retirement and Migration Guidance](https://www.docker.com/blog/docker-content-trust-retirement-and-migration-guidance/)
*Tue, 16 Ju*

TLDR: Docker Content Trust (DCT) and the Notary v1 service at notary.docker.io are being fully retired (first announced in July of 2025). This blog explains what is changing, who is affected, and how to move to modern alternatives.  Ten years ago, Docker Content Trust (DCT) gave the container eco...

---
### [GitLab and Capgemini accelerate DevSecOps transformation](https://about.gitlab.com/blog/gitlab-and-capgemini-global-alliance-partnership/)
*2026-06-17*

We're excited to share that GitLab and Capgemini have signed a global alliance partnership agreement. As a GitLab Select Partner, Capgemini will leverage the GitLab portfolio for clients globally, including GitLab Duo Agent Platform, which orchestrates AI across the entire software development...

---
### [Introducing the 2026 EMEA GitLab Partner Award winners](https://about.gitlab.com/blog/2026-emea-gitlab-partner-awards/)
*2026-06-17*

The GitLab Partner Program continues to cultivate a thriving ecosystem of DevSecOps professionals committed to helping customers modernize their software development, from foundational DevSecOps practices to the latest AI-powered capabili...

---

## Aggiornamento 2026-06-16

### [From data residency to digital sovereignty: Architectural patterns for  cloud native platforms](https://www.cncf.io/blog/2026/06/16/from-data-residency-to-digital-sovereignty-architectural-patterns-for-cloud-native-platforms/)
*Tue, 16 Ju*

Over the past two years, digital sovereignty has evolved from a policy discussion into a practical platform engineering concern. The EU Data Act has been fully applicable since January 11, 2025. NIS-2 and DORA already shape...

---

## Aggiornamento 2026-06-15

### [Docker joins the Athena coalition: a cross-industry collaboration for supply chain security](https://www.docker.com/blog/docker-joins-the-athena-coalition-a-cross-industry-collaboration-for-supply-chain-security/)
*Mon, 15 Ju*

The obvious takeaway from 2026's biggest incidents is that attackers are increasingly using AI to move fast. Docker's CISO, Mark Lechner, wrote about this shift and what every engineering team should do now. What worries us is that the bar is about to drop further. For most of the last decade, fi...

---

## Aggiornamento 2026-06-15

### [Spotlight on SIG Storage](https://kubernetes.io/blog/2026/06/15/sig-storage-spotlight-2026/)
*Mon, 15 Ju*

In our ongoing SIG Spotlight series, we shine a light on the groups that keep the Kubernetes project
moving forward. This time, we catch up with SIG
Storage, the group responsible
for persistent data...

---
### [Improving Arm64 support in CNCF projects with OCI credits](https://www.cncf.io/blog/2026/06/15/improving-arm64-support-in-cncf-projects-with-oci-credits/)
*Mon, 15 Ju*

In recent years, Arm64 has been taking the cloud service provider world by storm. Recent reports indicate that, as of the end of 2025, over 50% of new instances on AWS and over 33% on Azure...

---

## Aggiornamento 2026-06-12

### [Securing CI/CD for an open source project: Locking down dependencies](https://www.cncf.io/blog/2026/06/12/securing-ci-cd-for-an-open-source-project-locking-down-dependencies/)
*Fri, 12 Ju*

Part two This is the second post in a three-part series on how Cilium hardens its CI/CD pipeline. Part 1 covered access control: who can trigger builds and what code CI is allowed to execute. This...

---

## Aggiornamento 2026-06-11

### [Introducing Verifiable Execution in Dapr 1.18](https://www.cncf.io/blog/2026/06/11/introducing-verifiable-execution-in-dapr-1-18/)
*Thu, 11 Ju*

Bringing attestation, provenance, and tamper-evident execution history to workflows and AI agents For years, the cloud native ecosystem has focused on making distributed systems resilient. Applications recover from failures. Services retry requests. Workflows survive crashes and...

---

## Aggiornamento 2026-06-11

### [Docker Hardened Images enhanced vulnerability scanning with Docker and Aikido](https://www.docker.com/blog/docker-hardened-images-enhanced-vulnerability-scanning-with-docker-and-aikido/)
*Thu, 11 Ju*

Aikido now scans Docker Hardened Images (DHI) with built-in VEX support. Vulnerabilities that Docker has verified as non-exploitable drop out of the queue automatically, so developers spend their time on findings that actually matter. This post walks through what changed, why it matters, and how ...

---

## Aggiornamento 2026-06-10

### [GitLab on Google Cloud: Fully managed, compliant, and AI-ready](https://about.gitlab.com/blog/gitlab-expands-google-model-support/)
*2026-06-10*

You can now run GitLab as a fully managed platform on Google Cloud, delivered by GitLab-certified managed service providers (MSPs) — with the latest Google AI models built in. Through MSP partners, including Beyond and <a href="https://digital-future....

---
### [Shai-Hulud copycat campaign targets Python developers through PyPI typosquatting](https://about.gitlab.com/blog/shai-hulud-copycat-campaign-targets-python-developers/)
*2026-06-09*

GitLab's Vulnerability Research team has identified a coordinated supply chain attack on PyPI deploying a copy of the Shai-Hulud malware. We found five malicious packages: four typosquats im...

---
### [Mythos-class Claude Fable 5 arrives on GitLab Duo Agent Platform](https://about.gitlab.com/blog/mythos-class-claude-fable-5-on-gitlab/)
*2026-06-09*

Claude Fable 5, a Mythos-class model with robust safeguards from Anthropic, is now available on GitLab Duo Agent Platform. For developers, platform engineers, and engineering leaders, this is not an incremental model update. Claude Fable 5 completes multi-step, goal-directed work that previous...

---

## Aggiornamento 2026-06-10

### [Introducing GitLab Orbit: Full code and lifecycle context, in one query](https://about.gitlab.com/blog/introducing-gitlab-orbit/)
*2026-06-10*

Agents are good at writing code. They're far worse at navigating the system around it: the related code, the pipelines that run it, the deployments that ship it, the work items that asked for it, and the teams that own it. That gap is where AI-assisted engineering breaks down today.In a...

---
### [GitLab Flex: Commit once, reshape your seats and AI spend](https://about.gitlab.com/blog/introducing-gitlab-flex/)
*2026-06-10*

The agentic era made your needs harder to predict, and the way you buy software hasn't caught up. Six months out, you don't know how many seats you'll need, how much AI your teams will consume, or which new capabilities you'll want to turn on. Yet the contract you sign today fixes all three up...

---
### [GitLab: Built for the agentic engineering era](https://about.gitlab.com/blog/gitlab-transcend-announcements/)
*2026-06-10*

GitLab Transcend, our customer event showcasing our roadmap, success stories, and industry research just wrapped. Here's what we announced and demonstrated:Next-generation source code management, a Git engine rebuilt for agent-scale concurrency, now in <a href="htt...

---

## Aggiornamento 2026-06-09

### [5 Software Supply Chain Security Best Practices for Development Teams](https://www.docker.com/blog/software-supply-chain-security-best-practices/)
*Mon, 08 Ju*

Understanding software supply chain security is one thing. Putting it into practice across a real pipeline, with real deadlines and real constraints, is another. Most organizations recognize that their software supply chain is a growing attack surface, but translating that awareness into concrete...

---
### [Solving secret sprawl in multi-account Kubernetes with External Secrets Operator](https://www.cncf.io/blog/2026/06/09/solving-secret-sprawl-in-multi-account-kubernetes-with-external-secrets-operator/)
*Tue, 09 Ju*

Infrastructure provisioning in Kubernetes has become increasingly automated, but secret management often remains a challenge as environments grow. Organizations commonly separate development, staging, and production workloads across clusters, namespaces, or cloud accounts to improve security and...

---

## Aggiornamento 2026-06-08

### [Breaking free of a single datacenter: Practical geo-distributed AI operations with the k0smos platforms](https://www.cncf.io/blog/2026/06/08/breaking-free-of-a-single-datacenter-practical-geo-distributed-ai-operations-with-the-k0smos-platforms/)
*Mon, 08 Ju*

Breaking the single datacenter assumption Modern AI architectures are built on the assumption of centralized, homogeneous data centers. In reality, infrastructure is messy. For most organizations, compute resources are fragmented across private clouds, research environments, and...

---
### [Benchmarking KubeVirt performance with virtbench](https://www.cncf.io/blog/2026/06/08/benchmarking-kubevirt-performance-with-virtbench/)
*Mon, 08 Ju*

Organizations migrating VM estates from traditional hypervisors to KubeVirt often discover that many Kubernetes observability tools were originally designed around container workloads rather than VM-centric operational metrics. While KubeVirt schedules VMs as pods, the performance variables...

---

## Aggiornamento 2026-06-05

### [Hardened Images Explained: Fewer CVEs, Smaller Attack Surface](https://www.docker.com/blog/what-are-hardened-images/)
*Thu, 04 Ju*

When security teams scan their container environments for the first time, they often discover hundreds of known vulnerabilities, and almost none of them trace back to application code. The overwhelming majority come from packages that shipped with the base image: shells, compilers, debug utilitie...

---
### [Identity and Access Management Whitepaper](https://www.cncf.io/blog/2026/06/04/identity-and-access-management-whitepaper/)
*Thu, 04 Ju*

As cloud native architectures become more distributed, dynamic, and automated, identity increasingly becomes the new security perimeter. Traditional approaches to authentication and authorization struggle to keep pace with short-lived workloads, service-to-service communication, and zero-trust re...

---

## Aggiornamento 2026-06-04

### [Coding Agent Horror Stories: The Security Crisis Threatening Developer Infrastructure](https://www.docker.com/blog/coding-agent-horror-stories-the-security-crisis-threatening-developer-infrastructure/)
*Mon, 18 Ma*

This is issue 1 of a new series called Coding Agent Horror Stories where we examine critical security failures in the AI coding agent ecosystem and how Docker Sandboxes provide enterprise-grade protection against these threats. AI coding agents are everywhere. According to Anthropic's 2026 Agenti...

---
### [Securing CI/CD for an open source project: Controlling who runs what](https://www.cncf.io/blog/2026/06/04/securing-ci-cd-for-an-open-source-project-controlling-who-runs-what/)
*Thu, 04 Ju*

Part one The last twelve months have been rough on the open source supply chain. Axios was compromised on npm and shipped a remote access trojan inside otherwise normal-looking releases. LiteLLM&#8217;s PyPI package was hijacked to...

---
### [Inspektor Gadget: Results from the first security audit](https://www.cncf.io/blog/2026/06/03/inspektor-gadget-results-from-the-first-security-audit/)
*Wed, 03 Ju*

Inspektor Gadget, the open source eBPF-based toolkit for Kubernetes observability and Linux host inspection, has completed its first independent security audit. The audit was coordinated by the Open Source Technology Improvement Fund (OSTIF), funded by the...

---

## Aggiornamento 2026-06-02

### [From Kubernetes Dashboard to Headlamp: Understanding the Transition](https://kubernetes.io/blog/2026/06/01/dashboard-to-headlamp/)
*Mon, 01 Ju*

For many people, Kubernetes Dashboard was their first window into Kubernetes. It offered a simple visual way to see what was running in a cluster, inspect resources, and build confidence without relying on the command line. For years, it helped developers, students, and operators make sense of...

---
### [Cloud native is now AI-native: Engineering production-ready AI](https://www.cncf.io/blog/2026/06/02/cloud-native-is-now-ai-native-engineering-production-ready-ai/)
*Tue, 02 Ju*

At KubeCon + CloudNativeCon Europe in Amsterdam from March 23-26, CNCF brought together a roundtable with experts in the cloud native ecosystem, including Ellis Tarn of AWS, Allan Naim of Google Cloud, Jorge Palma of Microsoft,...

---
### [Mumbai Maha Mahotsav – KubeCon + CloudNativeCon India edition](https://www.cncf.io/blog/2026/06/02/mumbai-maha-mahotsav-kubecon-cloudnativecon-india-edition/)
*Tue, 02 Ju*

Welcome to Mumbai &#8211; the City of Dreams, where ambition is the only dress code &#8211; and the host city for KubeCon + CloudNativeCon India 2026. As a co-chair of this year&#8217;s program, I&#8217;ve spent months...

---

## Aggiornamento 2026-06-01

### [Coding Agent Horror Stories: The rm -rf ~/ Incident](https://www.docker.com/blog/coding-agent-horror-stories-the-rm-rf-incident/)
*Mon, 01 Ju*

This is Part 2 of our AI Coding Agent Horror Stories series, an in-depth look at real-world security incidents exposing the vulnerabilities in AI coding agents, and how Docker Sandboxes deliver workspace-scoped isolation that contains the worst failures at the execution layer. In part 1 of this s...

---
### [Dynamic configuration for cloud native Swift services](https://www.cncf.io/blog/2026/06/01/dynamic-configuration-for-cloud-native-swift-services/)
*Mon, 01 Ju*

Modern Swift services increasingly run alongside the same cloud native infrastructure stacks that power much of today’s Kubernetes ecosystem — including ConfigMaps, containerized workloads, declarative deployments, and service lifecycle management. Projects such as Prometheus and OpenTelemetry...

---

## Aggiornamento 2026-05-29

### [Agentic coding is only as good as its context](https://about.gitlab.com/blog/agentic-coding-only-as-good-as-context/)
*2026-05-28*

Every week, another coding agent demo shows a prompt turning into a pull request in under five minutes. These demos often highlight a narrow use case not yet in production, and they skip everything that happens after the commit.The pull request doesn’t include a link to the iss...

---
### [Building a cloud native internal developer platform with Kubernetes, GitOps, and supply chain security](https://www.cncf.io/blog/2026/05/29/building-a-cloud-native-internal-developer-platform-with-kubernetes-gitops-and-supply-chain-security/)
*Fri, 29 Ma*

Modern software delivery is no longer constrained by application code — it is constrained by the platform that runs it. This article presents the design of a cloud-native Internal Developer Platform (IDP) built on Kubernetes and...

---

## Aggiornamento 2026-05-28

### [The Kubernetes integration tax: Prometheus, Cilium and production reality](https://www.cncf.io/blog/2026/05/28/the-kubernetes-integration-tax-prometheus-cilium-and-production-reality/)
*Thu, 28 Ma*

I still remember the first time we lost sleep over something that wasn’t a bug. It was a Tuesday. Grafana dashboards showed blank panels for Cilium network metrics. Hubble was working fine — DNS visibility, TCP...

---

## Aggiornamento 2026-05-27

### [Mitigating CVE-2026-31431 (“Copy Fail”) in Docker Engine](https://www.docker.com/blog/mitigating-cve-2026-31431-copy-fail-in-docker-engine/)
*Wed, 27 Ma*

CVE-2026-31431 is a Linux kernel vulnerability that was recently disclosed. This CVE does not compromise Docker infrastructure. That said, Docker Engine's default profiles prior to v29.4.3 allowed containers to create AF_ALG sockets, which is the syscall surface the exploit uses. You are not expo...

---

## Aggiornamento 2026-05-27

### [Reconciling the Past: Correcting Records for Unfixed Kubernetes CVEs](https://kubernetes.io/blog/2026/05/26/reconciling-unfixed-kubernetes-cves/)
*Tue, 26 Ma*

The Kubernetes project relies on transparency to empower cluster administrators and security
researchers. One important way we do that is by publishing CVE records into the Common
Vulnerabilities and Exposures database. As part of our ongoing effort to mature the official
<a href="https://kube...

---
### [GPU autoscaling on Kubernetes with KEDA: Building an external scaler](https://www.cncf.io/blog/2026/05/27/gpu-autoscaling-on-kubernetes-with-keda-building-an-external-scaler/)
*Wed, 27 Ma*

If you run GPU workloads on Kubernetes — vLLM, Triton, training jobs, or the newer agentic inference stacks — you&#8217;ve probably hit a familiar problem: the default autoscaling path still reasons about CPU and memory, while...

---
### [How Jaeger is evolving to trace AI agents with OpenTelemetry](https://www.cncf.io/blog/2026/05/26/how-jaeger-is-evolving-to-trace-ai-agents-with-opentelemetry/)
*Tue, 26 Ma*

As software architectures evolve, observability tools must adapt. When the industry moved to microservices, distributed tracing became a necessity. Jaeger emerged as a core tool for engineers to understand those fragmented systems. Now, as organizations integrate...

---

## Aggiornamento 2026-05-26

### [The Untrusted Autonomous Workload: How AI Coding Agents Reshape What Isolation Has to Do](https://www.docker.com/blog/untrusted-autonomous-workload-ai-sandboxes/)
*Tue, 26 Ma*

Earlier this year I mass-migrated my blog to Astro using Claude Code. 146 posts. 6,024 images. Canonical URLs, JSON-LD markup, sitemap generation, the whole stack. I'd spent hours writing a skills file to teach the agent about my blog's architecture, how deployment worked, what not to touch. And ...

---
### [Full security scanner coverage of your codebase in minutes](https://about.gitlab.com/blog/security-configuration-profiles/)
*2026-05-26*

Across the industry, every CI/CD platform faces the same challenge: As organizations grow, manually configuring scanners to run across every pipeline definition file isn't scalable. AI is accelerating how fast teams ship code, and with this comes more projects, more pipelines, and more surface...

---
### [Reduce supply chain risk with SBOM-based dependency scanning](https://about.gitlab.com/blog/sbom-based-dependency-scanning/)
*2026-05-26*

Third-party code dominates most codebases, and four recent supply chain incidents show how a single compromised package can ripple into every project that depends on it. AI is compou...

---

## Aggiornamento 2026-05-25

### [Why Kubernetes policy enforcement happens too late—and what to do about it](https://www.cncf.io/blog/2026/05/25/why-kubernetes-policy-enforcement-happens-too-late-and-what-to-do-about-it/)
*Mon, 25 Ma*

Kubernetes has become the backbone of modern cloud-native infrastructure. Its flexibility lets teams move fast, compose complex systems from modular components, and deploy across environments with relative ease. But that flexibility comes with a well-known cost:...

---
### [Zero-Downtime migration from ingress NGINX to Envoy Gateway](https://www.cncf.io/blog/2026/05/25/zero-downtime-migration-from-ingress-nginx-to-envoy-gateway/)
*Mon, 25 Ma*

Teams running Ingress NGINX in production are increasingly evaluating migration paths as Kubernetes networking evolves toward Gateway API. For many organizations, the challenge is not just selecting a Gateway API implementation, but designing a migration strategy...

---

## Aggiornamento 2026-05-22

### [More AI models for GitLab Duo Agent Platform Self-Hosted](https://about.gitlab.com/blog/more-ai-models-for-duo-agent-platform-self-hosted/)
*2026-05-21*

Customers running GitLab Duo Agent Platform Self-Hosted operate under constraints many software teams don't face: data residency mandates, air-gapped networks, and compliance ...

---
### [Designing end-to-end ingress request tracing for multi-tenant SaaS platforms](https://www.cncf.io/blog/2026/05/22/designing-end-to-end-ingress-request-tracing-for-multi-tenant-saas-platforms/)
*Fri, 22 Ma*

Modern SaaS platforms built on cloud‑native architectures frequently consist of dozens of independently deployed microservices. A single customer request entering the platform at the ingress layer may traverse authentication services, orchestration engines, data services, and downstream...

---

## Aggiornamento 2026-05-22

### [Transform MRs from manual tasks to an automated workflow](https://about.gitlab.com/blog/transform-mrs-to-automated-workflow/)
*2026-05-21*

AI made writing code dramatically faster, but the work between opening a merge request and merging it has stayed almost entirely manual. Assigning reviewers, addressing feedback round after round, untangling conflicts, rebasing before merge — each step still requires a developer's attention. T...

---
### [Track CI component usage across your organization](https://about.gitlab.com/blog/track-ci-component-usage/)
*2026-05-21*

If your platform team publishes standardized pipeline components, you've probably encountered this: once they're out in the wild, you lose visibility. You can't see if anyone’s actually using it, who's on which version, or which projects are still running outdated versions that open your organ...

---
### [Manage CI/CD credentials with GitLab Secrets Manager](https://about.gitlab.com/blog/secrets-manager-in-public-beta/)
*2026-05-21*

Many credential leaks start with a developer who needs a credential, doesn’t have a good place to put it, and improvises. It lands in an over-scoped CI/CD variable, a config file, or a .env committed “just for a moment.”GitLab Secrets Manager, <a href="https://docs.gitlab.c...

---

## Aggiornamento 2026-05-21

### [Aamchi Mumbai: A KubeCon + CloudNativeCon field guide](https://www.cncf.io/blog/2026/05/21/aamchi-mumbai-a-kubecon-cloudnativecon-field-guide/)
*Thu, 21 Ma*

Welcome to Mumbai KubeCon + CloudNativeCon India lands in Mumbai on 18-19 June 2026, at the Jio World Convention Centre in BKC. Thousands of cloud native engineers are flying in, many of you for the first...

---
### [Cloud Native Computing Foundation Announces OpenTelemetry’s Graduation, Solidifying Status as the De Facto Observability Standard](https://www.cncf.io/announcements/2026/05/21/cloud-native-computing-foundation-announces-opentelemetrys-graduation-solidifying-status-as-the-de-facto-observability-standard/)
*Thu, 21 Ma*

The milestone for OpenTelemetry reflects widespread production adoption and a stable, vendor-neutral observability standard&#160;&#160; Key Highlights: MINNEAPOLIS – OBSERVABILITY SUMMIT – May 21, 2026 – The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems for...

---

## Aggiornamento 2026-05-21

### [Announcing etcd 3.7.0-beta.0](https://kubernetes.io/blog/2026/05/20/etcd-370-beta/)
*Wed, 20 Ma*

SIG-Etcd announces the availability of the first beta release of etcd v3.7.0. This new version of the popular distributed database and key Kubernetes component includes the long-requested RangeStream feature, as well as a...

---
### [How NetEase Games achieved 30-second LLM cold starts on Kubernetes](https://www.cncf.io/blog/2026/05/21/how-netease-games-achieved-30-second-llm-cold-starts-on-kubernetes/)
*Thu, 21 Ma*

At NetEase Games, we learned a hard lesson about large language model (LLM) inference in production: elastic compute is only useful if data can move just as fast. “Elastic compute is only useful if data can...

---

## Aggiornamento 2026-05-20

### [Meet Gordon: Docker’s AI Agent For Your Entire Container Workflow](https://www.docker.com/blog/meet-gordon-dockers-ai-agent-for-your-entire-container-workflow/)
*Tue, 19 Ma*

Gordon understands your environment, proposes fixes, and takes action across your entire Docker workflow. Now generally available. Image 1: Gordon in Docker Desktop Why Gordon Exists&#160; Developers are more productive than ever. AI coding assistants are writing code, merging PRs and cutting rev...

---

## Aggiornamento 2026-05-19

### [Automating Confidential Containers (CoCo) infrastructure with Kyverno](https://www.cncf.io/blog/2026/05/19/automating-confidential-containers-coco-infrastructure-with-kyverno/)
*Tue, 19 Ma*

Confidential Containers (CoCo) adds a critical security layer for containerized workloads, especially in environments where parts of the platform are not inherently trusted. However, deploying CoCo-enabled workloads often requires application teams to manage infrastructure-heavy details that...

---
### [CNCF Welcomes CVS Health as a Platinum Member To Expand Cloud Native Collaboration](https://www.cncf.io/announcements/2026/05/18/cncf-welcomes-cvs-health-as-a-platinum-member-to-expand-cloud-native-collaboration/)
*Mon, 18 Ma*

CVS Health strengthens commitment to secure healthcare and modernization efforts further reducing engineering complexity&#160; SAN FRANCISCO, California – May 18, 2026 &#160;– The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems for cloud native software,...

---

## Aggiornamento 2026-05-19

### [GitLab Dedicated for Government now GovRAMP-authorized](https://about.gitlab.com/blog/govramp-gitlab-dedicated-for-government/)
*2026-05-18*

State and local agencies now have a faster path to adopting secure, compliant DevSecOps. GitLab Dedicated for Government has achieved GovRAMP Authorization, removing a critical procurement barrier for agencies ready to modernize their soft...

---
### [Beyond BYOK: Why governance matters for AI agents](https://about.gitlab.com/blog/gitlab-duo-cli-governance/)
*2026-05-18*

GitHub recently announced that Copilot CLI now supports bring-your-own-key (BYOK) and locally running models. Developers can route CLI requests through their own model provider or run ...

---
### [Codex and GitLab: From code fix to production](https://about.gitlab.com/blog/fix-bugs-with-codex-and-gitlab/)
*2026-05-18*

Codex, a coding agent, is a lot of fun when you are deep in the terminal. Point it at a repository, give it a focused task, and it gets to work fast. It reads the code, proposes a fix, runs commands, and helps you move from idea to code without leaving the flow. That developer experience is a ...

---

## Aggiornamento 2026-05-18

### [Coding Agent Horror Stories: The Security Crisis Threatening Developer Infrastructure](https://www.docker.com/blog/ai-coding-agent-horror-stories-security-risks/)
*Mon, 18 Ma*

This is issue 1 of a new series called Coding Agent Horror Stories where we examine critical security failures in the AI coding agent ecosystem and how Docker Sandboxes provide enterprise-grade protection against these threats. AI coding agents are everywhere. According to Anthropic's 2026 Agenti...

---

## Aggiornamento 2026-05-18

### [What kubectl debug doesn’t tell you: The silent evidence gap](https://www.cncf.io/blog/2026/05/18/what-kubectl-debug-doesnt-tell-you-the-silent-evidence-gap/)
*Mon, 18 Ma*

The session that left no record A kubectl debug session can contain the only direct observation of a failing system state. However, once the session ends, Kubernetes does not retain the termination context of that session...

---

## Aggiornamento 2026-05-16

### [Kubernetes v1.36: New Metric for Route Sync in the Cloud Controller Manager](https://kubernetes.io/blog/2026/05/15/ccm-new-metric-route-sync-total/)
*Fri, 15 Ma*

This article was originally published with the wrong date. It was later republished, dated the 15th of
May 2026.
Kubernetes v1.36 introduces a new alpha counter metric route_controller_route_sync_total
to the Cloud Controller Manager (CCM) route controller implemen...

---
### [Kubernetes v1.36: Mixed Version Proxy Graduates to Beta](https://kubernetes.io/blog/2026/05/15/kubernetes-1-36-feature-mixed-version-proxy-beta/)
*Fri, 15 Ma*

Back in Kubernetes 1.28, we introduced the Mixed Version Proxy (MVP) as an Alpha feature (under the feature gate UnknownVersionInteroperabilityProxy) in a previous blog ...

---

## Aggiornamento 2026-05-15

### [Kubernetes v1.36: Deprecation and removal of Service ExternalIPs](https://kubernetes.io/blog/2026/05/14/kubernetes-v1-36-deprecation-and-removal-of-service-externalips/)
*Thu, 14 Ma*

The .spec.externalIPs field for Service was an early attempt to provide
cloud-load-balancer-like functionality for non-cloud clusters.
Unfortunately, the API assumes that every user in the cluster is fu...

---

## Aggiornamento 2026-05-14

### [Harden your pipeline perimeter for the era of AI-assisted coding](https://about.gitlab.com/blog/harden-pipeline-perimeter-for-ai-assisted-coding/)
*2026-05-13*

AI-assisted development is moving faster than the security models built to govern it — agents write code, open merge requests, and ship changes at a pace where vulnerabilities go unnoticed. The problem isn't a shortage of scanning tools; it's that security lives outside the workflow where deci...

---
### [When AI agents become contributors: How KubeStellar reached 81% PR acceptance](https://www.cncf.io/blog/2026/05/14/when-ai-agents-become-contributors-how-kubestellar-reached-81-pr-acceptance/)
*Thu, 14 Ma*

In mid-December, I started building&#160;KubeStellar Console&#160;from scratch. It’s a multi-cluster management dashboard for Kubernetes, and it sits inside the KubeStellar project in the Cloud Native Computing Foundation (CNCF) Sandbox. The stack is Go on the back...

---
### [CNCF Debuts KubeCon + CloudNativeCon Japan 2026 Schedule](https://www.cncf.io/announcements/2026/05/13/cncf-debuts-kubecon-cloudnativecon-japan-2026-schedule/)
*Wed, 13 Ma*

Second annual Japanese event to spotlight AI, observability, platform engineering and more Key Highlights: YOKOHAMA, Japan, May 13, 2026 – The Cloud Native Computing Foundation® (CNCF®), which builds sustainable ecosystems for cloud native software, today announced...

---

## Aggiornamento 2026-05-14

### [Kubernetes v1.36: Advancing Workload-Aware Scheduling](https://kubernetes.io/blog/2026/05/13/kubernetes-v1-36-advancing-workload-aware-scheduling/)
*Wed, 13 Ma*

AI/ML and batch workloads introduce unique scheduling challenges that go beyond simple Pod-by-Pod scheduling.
In Kubernetes v1.35, we introduced the first tranche of workload-aware scheduling improvements,
featuring the foundational Workload API alongside basic gang scheduling</em...

---
### [Kubernetes v1.36: PSI Metrics for Kubernetes Graduates to GA](https://kubernetes.io/blog/2026/05/12/kubernetes-v1-36-psi-metrics-ga/)
*Tue, 12 Ma*

Since its original implementation in the Linux kernel in 2018,
Pressure Stall Information (PSI) has provided users
with the high-fidelity signals needed to identify resource saturation before it becomes an outage.
Unlike traditional utilization metrics, PSI tells the story of tasks st...

---
### [5 ways to fix misleading vulnerability severities with policy](https://about.gitlab.com/blog/severity-override-vulnerability-management-policy/)
*2026-05-13*

A typical enterprise vulnerability report surfaces hundreds of findings per scan cycle, all ranked by the Common Vulnerability Scoring System (CVSS). The problem: CVSS describes the theoretical characteristics of a Common Vulnerabilities and Exposures (CVE), not whether it matters in your envi...

---

## Aggiornamento 2026-05-13

### [NIST Narrows the NVD: What Container Security Programs Should Reassess](https://www.docker.com/blog/nist-narrows-the-nvd-what-container-security-programs-should-reassess/)
*Wed, 13 Ma*

On April 15, NIST announced a prioritized enrichment model for the National Vulnerability Database. Most CVEs will still be published, but fewer will receive the CVSS scores, CPE mappings, and CWE classifications that container scanners and compliance programs have historically relied on. The cha...

---
### [Docker AI Governance: Unlock Agent Autonomy, Safely](https://www.docker.com/blog/docker-ai-governance-unlock-agent-autonomy-safely/)
*Tue, 12 Ma*

Introducing Docker AI Governance: centralized control over how agents execute, what they can reach on the network, which credentials they can use, and which MCP tools they can call, so every developer in your company can run AI agents safely, wherever they work. Your laptop is the new prod Agents...

---
### [Building a cloud native platform from the ground up with Kairos, k0rdent, and bindy](https://www.cncf.io/blog/2026/05/13/building-a-cloud-native-platform-from-the-ground-up-with-kairos-k0rdent-and-bindy/)
*Wed, 13 Ma*

As we shared in our&#160;earlier post on FluxCD, RBC Capital Markets has been on a deliberate journey to modernize our Kubernetes platform. GitOps with FluxCD gave us a solid deployment foundation. But as our platform grew,...

---

## Aggiornamento 2026-05-12

### [GitLab Act 2](https://about.gitlab.com/blog/gitlab-act-2/)
*2026-05-11*

We've been working through some significant changes inside GitLab over the past few days, and I want to share them with you directly. The email I sent the team is included below for full context.The agentic era affords GitLab the largest opportunity in our history as a company, and we'r...

---
### [A decade of governance: Cloud Custodian at 10 and its role in the agentic AI era](https://www.cncf.io/blog/2026/05/12/a-decade-of-governance-cloud-custodian-at-10-and-its-role-in-the-agentic-ai-era/)
*Tue, 12 Ma*

What is Cloud Custodian? It is an open source, stateless policy engine used to manage public cloud environments, Kubernetes and infrastructure as code through a unified DSL. As an incubating project within CNCF, it allows organizations...

---

## Aggiornamento 2026-05-11

### [How to get engineering time back from Kubernetes upgrades](https://www.cncf.io/blog/2026/05/11/how-to-get-engineering-time-back-from-kubernetes-upgrades/)
*Mon, 11 Ma*

Kubernetes powers your products, but with that power and flexibility comes organizational challenges around managing complexity and maintenance. It can be tough for an organization to keep up with the speed of open source, especially at...

---

## Aggiornamento 2026-05-09

### [Kubernetes v1.36: Moving Volume Group Snapshots to GA](https://kubernetes.io/blog/2026/05/08/kubernetes-v1-36-volume-group-snapshot-ga/)
*Fri, 08 Ma*

Volume group snapshots were introduced as an Alpha feature with the Kubernetes v1.27 release, moved to Be...

---

## Aggiornamento 2026-05-08

### [Automate deployment processes using a custom agent in GitLab Duo Agent Platform](https://about.gitlab.com/blog/automate-deployment-with-duo-agent-platform/)
*2026-05-07*

Every engineering organization has those tasks: complex, repetitive, and time-consuming, but absolutely critical to get right. Onboarding a new microservice into an established GitOps deployment workflow is a perfect example. It involves generating bespoke manifests, updating delivery pipeline...

---
### [Benchmarking AI agent retrieval strategies on Kubernetes bug fixes](https://www.cncf.io/blog/2026/05/08/benchmarking-ai-agent-retrieval-strategies-on-kubernetes-bug-fixes/)
*Fri, 08 Ma*

I&#8217;ve been using AI coding agents as part of my daily engineering workflow and wanted to understand how well they actually perform on real-world bugs. To test this, I ran a series of structured experiments using...

---

## Aggiornamento 2026-05-08

### [Kubernetes v1.36: More Drivers, New Features, and the Next Era of DRA](https://kubernetes.io/blog/2026/05/07/kubernetes-v1-36-dra-136-updates/)
*Thu, 07 Ma*

Dynamic Resource Allocation (DRA) has fundamentally changed how platform administrators handle hardware
accelerators and specialized resources in Kubernetes. In the v1.36 release, DRA
continues to mature, bringing a wave of feature graduations, critical usability
improvements, and new capabili...

---
### [Consolidate your GitLab stack with Gitaly on Kubernetes](https://about.gitlab.com/blog/gitaly-on-kubernetes-generally-available/)
*2026-05-07*

With GitLab 18.11 came good news for teams running GitLab on Kubernetes: Gitaly on Kubernetes is now generally available. Teams hosting GitLab on Kubernetes previously faced the challenge of maintaining a hybrid setup — running most GitL...

---
### [Limit credential exposure with fine-grained personal access tokens](https://about.gitlab.com/blog/fine-grained-pats/)
*2026-05-07*

Personal access tokens (PATs) authenticate most of the automation that runs in GitLab. When a token is issued with a broad scope like api or read_api, it extends permissions across many projects and groups. Fine-grained permissions for PATs, now in beta, let you scope...

---

## Aggiornamento 2026-05-07

### [Claude Code and GitLab: Three workflows that ship](https://about.gitlab.com/blog/claude-code-and-gitlab/)
*2026-05-06*

Developers love Claude Code because it feels like pairing with a senior engineer right in the terminal or IDE: it helps you understand unfamiliar code, propose fixes, and scaffold new features quickly.But here is a pattern worth watching. The better agentic coding tools get at writing c...

---

## Aggiornamento 2026-05-07

### [Kubernetes v1.36: Server-Side Sharded List and Watch](https://kubernetes.io/blog/2026/05/06/kubernetes-v1-36-server-side-sharded-list-and-watch/)
*Wed, 06 Ma*

As Kubernetes clusters grow to tens of thousands of nodes, controllers that watch
high-cardinality resources like Pods face a scaling wall. Every replica of a
horizontally scaled controller receives the full stream of events from the API
server, paying the CPU, memory, and network cost to dese...

---

## Aggiornamento 2026-05-06

### [The tools are ready. So why are most cloud native teams still running three observability stacks?](https://www.cncf.io/blog/2026/05/06/the-tools-are-ready-so-why-are-most-cloud-native-teams-still-running-three-observability-stacks/)
*Wed, 06 Ma*

I’ve spent enough time in and around cloud native infrastructure to know that we’re reasonably good at standardizing the theory. OpenTelemetry for instrumentation, Prometheus for metrics, Jaeger and Tempo for distributed tracing, Fluentd or Loki for...

---

## Aggiornamento 2026-05-06

### [Kubernetes v1.36: Declarative Validation Graduates to GA](https://kubernetes.io/blog/2026/05/05/kubernetes-v1-36-declarative-validation-ga/)
*Tue, 05 Ma*

In Kubernetes v1.36, Declarative Validation for Kubernetes native types has reached General Availability (GA).
For users, this means more reliable, predictable, and better-documented APIs. By moving to a declarative model, the project also unlocks the future ability to ...

---
### [Kubernetes v1.36: Admission Policies That Can't Be Deleted](https://kubernetes.io/blog/2026/05/04/kubernetes-v1-36-manifest-based-admission-control/)
*Mon, 04 Ma*

If you've ever tried to enforce a security policy across a fleet of
Kubernetes clusters, you've probably run into a frustrating chicken-and-egg
problem. Your admission policies are API objects, which means they don't
exist until someone creates them, and they can be deleted by anyone with
the ...

---
### [8 Agentic AI patterns reshaping team collaboration](https://about.gitlab.com/blog/8-agentic-ai-patterns-reshaping-team-collaboration/)
*2026-05-05*

As AI agents become more capable and can help individuals work faster, the next milestone is surfacing: How do you design AI for optimal team collaboration?As a user experience researcher, I decided to go looking for answers in the competitive landscape. Most tools I examined are doing ...

---

## Aggiornamento 2026-05-05

### [Generate Images Locally with Docker Model Runner and Open WebUI](https://www.docker.com/blog/blog-generate-images-locally-dmr-open-webui/)
*Tue, 05 Ma*

We've all been there: you need to generate a few images for a project, you fire up an AI image service, and suddenly you're wondering what happens to your prompts, how many credits you have left, or why that "safe content" filter rejected your perfectly reasonable request for a dragon wearing a b...

---
### [Announcing Kyverno release 1.18!](https://www.cncf.io/blog/2026/05/05/announcing-kyverno-release-1-18/)
*Tue, 05 Ma*

We’re excited to announce the release of Kyverno 1.18, our first release since graduating within the Cloud Native Computing Foundation. This release builds on Kyverno’s growing role as a Kubernetes-native policy engine, with major investments in...

---

## Aggiornamento 2026-05-05

### [Precision Container Security with Docker and Black Duck](https://www.docker.com/blog/precision-container-security-with-docker-and-black-duck/)
*Tue, 05 Ma*

The complexity of modern containerized applications often leaves developers drowning in a sea of "noise"—vulnerabilities that exist in the file system but pose zero actual risk to the application. The integration between Black Duck and Docker Hardened Images (DHI) provides a definitive answer to ...

---
### [Atlassian will train on your data: Opt out with GitLab](https://about.gitlab.com/blog/atlassian-will-train-on-your-data-opt-out-with-gitlab/)
*2026-05-04*

Starting August 17, 2026, Atlassian will begin collecting customer metadata and in-app content from Jira, Confluence, and other cloud products to train its AI offerings, including Rovo and Rovo Dev. This announcement comes after <a href="https://about.gitlab.com/blog/github-copilots-new-policy...

---

## Aggiornamento 2026-05-02

### [Kubernetes v1.36: Pod-Level Resource Managers (Alpha)](https://kubernetes.io/blog/2026/05/01/kubernetes-v1-36-feature-pod-level-resource-managers-alpha/)
*Fri, 01 Ma*

Kubernetes v1.36 introduces
Pod-Level Resource Managers
as an alpha feature, bringing a more flexible and powerful resource management
model to performance-sensitive workloads. This enhan...

---

## Aggiornamento 2026-05-01

### [A Virtual Agent team at Docker: How the Coding Agent Sandboxes team uses a fleet of agents to ship faster](https://www.docker.com/blog/a-virtual-agent-team-at-docker-how-the-coding-agent-sandboxes-team-uses-a-fleet-of-agents-to-ship-faster/)
*Fri, 01 Ma*

I work on Coding Agent Sandboxes, aka “sbx” at Docker. The project provides secure, microVM-based isolation for running AI coding agents like Claude Code, Gemini, Codex, Docker Agent and Kiro. Agents get full autonomy inside a sandbox (their own Docker daemon, network, filesystem) without touchin...

---
### [AI sandboxing is having its Kubernetes moment](https://www.cncf.io/blog/2026/04/30/ai-sandboxing-is-having-its-kubernetes-moment/)
*Thu, 30 Ap*

Recently, Anthropic announced that its new model, Mythos, had autonomously found and exploited zero-day vulnerabilities in every major operating system and web browser – including a 27-year-old bug that had survived decades of human review and...

---

## Aggiornamento 2026-05-01

### [Kubernetes v1.36: In-Place Vertical Scaling for Pod-Level Resources Graduates to Beta](https://kubernetes.io/blog/2026/04/30/kubernetes-v1-36-inplace-pod-level-resources-beta/)
*Thu, 30 Ap*

Following the graduation of Pod-Level Resources to Beta in v1.34 and the General Availability (GA) of In-Place Pod Vertical Scaling in v1.35, the Kubernetes community is thrilled to announce that In-Place Pod-Level Resources Vertical Scaling has graduated to Beta in v1.36!...

---
### [From Security Blocked to Prod Ready: ClickHouse on Docker Hardened Images](https://www.docker.com/blog/from-security-blocked-to-prod-ready-clickhouse-on-docker-hardened-images/)
*Thu, 30 Ap*

In November 2025, a team self-hosting Langfuse, an open-source LLM observability platform, on Kubernetes uploaded their ClickHouse image to AWS ECR as part of their production preparation. They found that the pipeline scanner had returned three critical vulnerabilities - not in ClickHouse, but in...

---
### [Build an automated detection testing framework with GitLab CI/CD and Duo](https://about.gitlab.com/blog/automated-detection-testing-framework/)
*2026-04-30*

When it comes to managing a healthy alerting system for your security operations center (SOC), tuning false positives is only half the battle. An often overlooked aspect of a healthy alerting system is making sure that critical detections which rarely fire haven’t simply broken completely with...

---

## Aggiornamento 2026-04-30

### [Kubernetes v1.36: Tiered Memory Protection with Memory QoS](https://kubernetes.io/blog/2026/04/29/kubernetes-v1-36-memory-qos-tiered-protection/)
*Wed, 29 Ap*

On behalf of SIG Node, we are pleased to announce updates to the Memory QoS
feature (alpha) in Kubernetes v1.36. Memory QoS uses the cgroup v2 memory
controller to give the kernel better guidance on how to treat container memory.
It was first introduced in v1.22 and updated in v1.27. In Kubern...

---
### [Teaching software development the easy way using GitLab](https://about.gitlab.com/blog/teaching-software-development-the-easy-way-using-gitlab/)
*2026-04-29*

For instructors teaching software development, one of the biggest logistical challenges is assignment distribution and feedback at scale. How do you give large groups of students access to course materials, keep solution code private, and still deliver meaningful, contextual feedback without l...

---

## Aggiornamento 2026-04-29

### [GitLab and Anthropic: Governed AI for enterprise development](https://about.gitlab.com/blog/gitlab-and-anthropic-governed-ai-for-enterprise-development/)
*2026-04-28*

For enterprise and public sector leaders, the tension is familiar: Software teams need to move faster with AI, while security, compliance, and regulatory expectations only get more stringent. GitLab deepens its Anthropic Claude integration so organizations get access to newly released Claude m...

---

## Aggiornamento 2026-04-29

### [Kubernetes v1.36: Staleness Mitigation and Observability for Controllers](https://kubernetes.io/blog/2026/04/28/kubernetes-v1-36-staleness-mitigation-for-controllers/)
*Tue, 28 Ap*

Staleness in Kubernetes controllers is a problem that affects many controllers, and is something may affect controller behavior
in subtle ways. It is usually not until it is too late, when a controller in production has already taken incorrect action, that
staleness is found to be an issue due...

---
### [Securing the git push pipeline: Responding to a critical remote code execution vulnerability](https://github.blog/security/securing-the-git-push-pipeline-responding-to-a-critical-remote-code-execution-vulnerability/)
*Tue, 28 Ap*

How we validated, fixed, and investigated a critical vulnerability in under two hours, and confirmed no exploitation.
The post Securing the git push pipeli...

---
### [How to build CI/CD observability at scale](https://about.gitlab.com/blog/how-to-build-ci-cd-observability-at-scale/)
*2026-04-28*

CI/CD optimization starts with visibility. Building a successful DevOps platform at enterprise scale should include understanding pipeline performance, job execution patterns, and quantifiable operational insights — especially for organizations running GitLab self-managed inst...

---

## Aggiornamento 2026-04-28

### [Kubernetes v1.36: Mutable Pod Resources for Suspended Jobs (beta)](https://kubernetes.io/blog/2026/04/27/kubernetes-v1-36-mutable-pod-resources-for-suspended-jobs/)
*Mon, 27 Ap*

Kubernetes v1.36 promotes the ability to modify container resource requests and limits
in the pod template of a suspended Job to beta. First introduced as alpha in v1.35, this
feature allows queue controllers and cluster administrators to adjust CPU, memory, GPU,
and extended resource specific...

---
### [Give your AI agent direct, structured GitLab access with glab CLI](https://about.gitlab.com/blog/give-your-ai-agent-direct-structured-gitlab-access-with-glab-cli/)
*2026-04-27*

When teams use GitLab Duo, Claude, Cursor, and other AI assistants, more of the development workflow runs through an AI agent acting on your behalf — reading issues, reviewing merge requests, running pipelines, and helping you ship faster. Most developers are already using the GitLab CLI (<cod...

---

## Aggiornamento 2026-04-27

### [Kubernetes for platform teams: Leveraging k0s and k0rdent](https://www.cncf.io/blog/2026/04/27/kubernetes-for-platform-teams-leveraging-k0s-and-k0rdent/)
*Mon, 27 Ap*

In our previous blog, we explored a GitOps use case for on-premises infrastructure, managing multiple clusters hosted on the k3s Kubernetes distribution using k0rdent.&#160; But the platform engineering ecosystem is vast, and one blog barely scratches...

---

## Aggiornamento 2026-04-25

### [Kubernetes v1.36: Fine-Grained Kubelet API Authorization Graduates to GA](https://kubernetes.io/blog/2026/04/24/kubernetes-v1-36-fine-grained-kubelet-authorization-ga/)
*Fri, 24 Ap*

On behalf of Kubernetes SIG Auth and SIG Node, we are pleased to announce the
graduation of fine-grained kubelet API authorization to General Availability
(GA) in Kubernetes v1.36!
The KubeletFineGrainedAuthz feature gate was introduced as an opt-in alpha
featu...

---
### [Kubernetes v1.36: User Namespaces in Kubernetes are finally GA](https://kubernetes.io/blog/2026/04/23/kubernetes-v1-36-userns-ga/)
*Thu, 23 Ap*

After several years of development, User Namespaces support in
Kubernetes reached General Availability (GA) with the v1.36 release.
This is a Linux-only feature.
For those of us working on low level container runtimes and rootless
technologies, this has been a long awaited milestone. We...

---

## Aggiornamento 2026-04-24

### [Trivy, KICS, and the shape of supply chain attacks so far in 2026](https://www.docker.com/blog/trivy-kics-and-the-shape-of-supply-chain-attacks-so-far-in-2026/)
*Thu, 23 Ap*

Catching the KICS push: what happened, and the case for open, fast collaboration In the past few weeks we've worked through two supply chain compromises on Docker Hub with a similar shape: first Trivy, now Checkmarx KICS. In both cases, stolen publisher credentials were used to push malicious ima...

---

## Aggiornamento 2026-04-23

### [GitLab AI Hackathon 2026: Meet the winners](https://about.gitlab.com/blog/gitlab-ai-hackathon-2026-meet-the-winners/)
*2026-04-22*

AI writes code. That is expected now. But planning, security, compliance, and deployments? Those gaps remain. I have run contributor programs for years. I have never seen a community respond to technology like this.That is why we opened <a href="https://about.gitlab.com/gitlab-duo-agent...

---
### [From Ingress NGINX to Higress: migrating 60+ resources in 30 minutes with AI](https://www.cncf.io/blog/2026/04/23/from-ingress-nginx-to-higress-migrating-60-resources-in-30-minutes-with-ai/)
*Thu, 23 Ap*

With the official retirement of Ingress NGINX that took place in March 2026, enterprise platform teams are facing an urgent security and compliance mandate. Remaining on a retired controller leaves critical infrastructure vulnerable to unpatched security...

---

## Aggiornamento 2026-04-23

### [SELinux Volume Label Changes goes GA (and likely implications in v1.37)](https://kubernetes.io/blog/2026/04/22/breaking-changes-in-selinux-volume-labeling/)
*Wed, 22 Ap*

If you run Kubernetes on Linux with SELinux in enforcing mode, plan ahead: a future release (anticipated to be v1.37) is
expected to turn the SELinuxMount feature gate on by default. Thi...

---
### [Kubernetes v1.36: ハル (Haru)](https://kubernetes.io/blog/2026/04/22/kubernetes-v1-36-release/)
*Wed, 22 Ap*

Editors: Chad M. Crowell, Kirti Goyal, Sophia Ugochukwu, Swathi Rao, Utkarsh Umre
Similar to previous releases, the release of Kubernetes v1.36 introduces new stable, beta, and alpha features. The consistent delivery of high-quality releases underscores the strength of ...

---
### [Kubernetes v1.36: New Metric for Route Sync in the Cloud Controller Manager](https://kubernetes.io/blog/2026/02/26/ccm-new-metric-route-sync-total/)
*Thu, 26 Fe*

Kubernetes v1.36 introduces a new alpha counter metric route_controller_route_sync_total
to the Cloud Controller Manager (CCM) route controller implementation at
k8s.io/cloud-provider. This metric
increments e...

---

## Aggiornamento 2026-04-22

### [Gateway API v1.5: Moving features to Stable](https://kubernetes.io/blog/2026/04/21/gateway-api-v1-5/)
*Tue, 21 Ap*

The Kubernetes SIG Network community presents the release of Gateway API (v1.5)!
Released on March 14, 2026, version 1.5 is our biggest release yet, and concentrates on movin...

---

## Aggiornamento 2026-04-22

### [GitLab + Amazon: Platform orchestration on a trusted AI foundation](https://about.gitlab.com/blog/gitlab-amazon-platform-orchestration-on-a-trusted-ai-foundation/)
*2026-04-21*

If your team runs GitLab and has a strong AWS practice, a new combination of Duo Agent Platform and Amazon Bedrock is just for you. The model is simple: GitLab acts as your orchestration layer to help accelerate your entire software lifecycle with agentic AI, and Bedrock is designed to provide...

---
### [Auto-diagnosing Kubernetes alerts with HolmesGPT and CNCF tools](https://www.cncf.io/blog/2026/04/21/auto-diagnosing-kubernetes-alerts-with-holmesgpt-and-cncf-tools/)
*Tue, 21 Ap*

What a two-person SRE team learned building an AI investigation pipeline. Spoiler: the runbooks mattered more than the model. Why we built this At STCLab, our SRE team supports multiple Amazon EKS clusters running high-traffic production...

---

## Aggiornamento 2026-04-21

### [What’s new in Git 2.54.0?](https://about.gitlab.com/blog/whats-new-in-git-2-54-0/)
*2026-04-20*

The Git project recently released Git 2.54.0. Let's look at a few notable highlights from this release, which includes contributions from the Git team at GitLab.Pluggable Ob...

---
### [Prepare your pipeline for AI-discovered zero-days](https://about.gitlab.com/blog/prepare-your-pipeline-for-ai-discovered-zero-days/)
*2026-04-20*

Anthropic's Mythos Preview model recently identified thousands of zero-day vulnerabilities across every major operating system and web browser, including an OpenBSD bug that went undetected for 27 years. In testing, Mythos aut...

---
### [GitHub Copilot's new policy for AI training is a governance wake-up call](https://about.gitlab.com/blog/github-copilots-new-policy-for-ai-training-is-a-governance-wake-up-call/)
*2026-04-20*

GitHub recently announced a significant change to how it handles data from Copilot users. Starting April 24, 2026, interaction data from Copilot Free, Pro, and Pro+ user...

---

## Aggiornamento 2026-04-20

### [From public static void main to Golden Kubestronaut: The Art of unlearning](https://www.cncf.io/blog/2026/04/20/from-public-static-void-main-to-golden-kubestronaut-the-art-of-unlearning/)
*Mon, 20 Ap*

Ten years ago, my entire world fit inside a public static void main. I was a Java developer. Infrastructure? That was someone else&#8217;s problem a black box where my JAR files went to live, or quietly...

---

## Aggiornamento 2026-04-19

### [CNCF and PyTorch communities come together at KubeCon + CloudNativeCon China 2026: CFP now open](https://www.cncf.io/blog/2026/04/09/cncf-and-pytorch-communities-come-together-at-kubecon-china-2026-cfp-now-open/)
*Thu, 09 Ap*

The cloud native, open infrastructure, and AI communities are coming together this year at one of Asia’s flagship open source events. KubeCon + CloudNativeCon + OpenInfra Summit Asia + PyTorch Conference China 2026 will take place from...

---
### [Peer-to-Peer acceleration for AI model distribution with Dragonfly](https://www.cncf.io/blog/2026/04/06/peer-to-peer-acceleration-for-ai-model-distribution-with-dragonfly/)
*Mon, 06 Ap*

The problem: AI model distribution is broken at scale Large-scale AI model distribution presents challenges in performance, efficiency, and cost. Consider a typical scenario: an ML platform team manages a Kubernetes cluster with 200 GPU nodes....

---
### [GitOps policy-as-code: Securing Kubernetes with Argo CD and Kyverno](https://www.cncf.io/blog/2026/04/02/gitops-policy-as-code-securing-kubernetes-with-argo-cd-and-kyverno/)
*Thu, 02 Ap*

A hands-on guide to deploying Kyverno with Argo CD and enforcing custom policies As Kubernetes environments develop, GitOps with Argo CD has become the standard for declarative, self-healing infrastructure. Yet without guardrails for your deployments, misconfigured,...

---

## Aggiornamento 2026-04-18

### [ingress-nginx to Envoy Gateway migration on CNCF internal services cluster](https://www.cncf.io/blog/2026/04/13/ingress-nginx-to-envoy-gateway-migration-on-cncf-internal-services-cluster/)
*Mon, 13 Ap*

CNCF hosts a Kubernetes cluster to run some services for internal purposes (namely; codimd, GUAC, kcp). The Kubernetes Project announced the ingress-nginx retirement (not to be confused with NGINX or NGINX Ingress Controller), which also affects the above mentioned Cluster. So...

---
### [What I Learned at My First KubeCon + CloudNativeCon as a High School Speaker](https://www.cncf.io/blog/2026/04/11/what-i-learned-at-my-first-kubecon-cloudnativecon-as-a-high-school-speaker/)
*Sat, 11 Ap*

KubeCon + CloudNativeCon Europe 2026 is one of the biggest open-source conferences in the world, organized by the Cloud Native Computing Foundation (part of the Linux Foundation, which manages major projects like Linux). It brings together...

---
### [Rethinking platform engineering through diverse perspectives at KubeCon + CloudNativeCon EU Amsterdam](https://www.cncf.io/blog/2026/04/10/rethinking-platform-engineering-through-diverse-perspectives-at-kubecon-cloudnativecon-eu-amsterdam/)
*Fri, 10 Ap*

KubeCon + CloudNativeCon Europe 2026 in Amsterdam highlighted the evolution of cloud native practices, particularly in platform engineering, and the growing focus on inclusion and accessibility within the community. This year’s conference emphasized that technical success...

---

## Aggiornamento 2026-04-18

### [Automating detection gap analysis with GitLab Duo Agent Platform](https://about.gitlab.com/blog/automating-detection-gap-analysis-with-gitlab-duo-agent-platform/)
*2026-03-10*

After an incident wraps up, every incident response or security operations center faces the same uncomfortable question: What did we miss, and why? Answering that question well takes real work — someone has to read through the incident timeline, map the attacker's actions to detection opportun...

---
### [K3s on On-Prem Infrastructures the GitOps Way: Writing a Custom k0rdent Template from Scratch](https://www.cncf.io/blog/2026/04/17/k3s-on-on-prem-infrastructures-the-gitops-way-writing-a-custom-k0rdent-template-from-scratch/)
*Fri, 17 Ap*

Kubernetes turns 12 this year. In that time, it&#8217;s gone from a Google side project to the operating system of modern infrastructure&#160; running everywhere from mainframes to GPUs, across multi-cloud, hybrid, on-prem, and edge environments. The...

---
### [How To Measure the ROI of Developer Tools](https://www.cncf.io/blog/2026/04/15/how-to-measure-the-roi-of-developer-tools/)
*Thu, 16 Ap*

There’s been a growing emphasis in the cloud native community on investing in tools that improve developer experience. Platform engineering, accompanied with the rise of projects like Backstage, is all about making developers more productive by...

---

## Aggiornamento 2026-04-17

### [Claude Opus 4.7 is now available in GitLab Duo Agent Platform](https://about.gitlab.com/blog/claude-opus-4-7-is-now-available-in-gitlab-duo-agent-platform/)
*2026-04-16*

The GitLab Duo Agent Platform now supports Claude Opus 4.7, Anthropic's latest model, available today via model selection in <a href="https://docs.gitlab.co...

---
### [GitLab 18.11: CI Expert and Data Analyst AI agents target development gaps](https://about.gitlab.com/blog/ci-expert-and-data-analyst-ai-agents-target-development-gaps/)
*2026-04-16*

AI-generated code moves faster than the systems around it can keep up with. More code means more merge requests queued, more pipelines to configure, more questions about delivery that nobody has time to answer — and most of the tooling teams rely on wasn't built for this pace.In GitLab ...

---
### [GitLab 18.11: Automate remediation with ready-to-merge AI code fixes](https://about.gitlab.com/blog/automate-remediation-with-ready-to-merge-ai-code-fixes/)
*2026-04-16*

AI is writing code faster than any security team can review it. What used to be a manageable backlog of static application security testing (SAST) vulnerabilities is now an overwhelming list  that has become difficult to parse. Expecting developers to manually research and fix each one isn't a...

---

## Aggiornamento 2026-04-17

### [Why MicroVMs: The Architecture Behind Docker Sandboxes](https://www.docker.com/blog/why-microvms-the-architecture-behind-docker-sandboxes/)
*Thu, 16 Ap*

Last week, we launched Docker Sandboxes with a bold goal: to deliver the strongest agent isolation in the market. This post unpacks that claim, how microVMs enable it, and some of the architectural choices we made in this approach. The Problem With Every Other Approach Every sandboxing model asks...

---
### [How GitHub uses eBPF to improve deployment safety](https://github.blog/engineering/infrastructure/how-github-uses-ebpf-to-improve-deployment-safety/)
*Thu, 16 Ap*

Learn how Github uses eBPF to detect and prevent circular dependencies in its deployment tooling. 
The post How GitHub uses eBPF to improve deployment safety appeared first on...

---
### [GitLab 18.11: Budget guardrails for GitLab Credits](https://about.gitlab.com/blog/gitlab-18-11-budget-guardrails-for-gitlab-credits/)
*2026-04-16*

Teams using GitLab Duo Agent Platform with on-demand GitLab Credits are shipping faster, catching bugs earlier, and automating tasks that used to take entire sprints. But as adoption grows, so does oversight from finance, procurement, and platform teams to prove that AI spending is bounded, pr...

---

## Aggiornamento 2026-04-16

### [GitLab 18.10: Agentic AI now open to even more teams on GitLab](https://about.gitlab.com/blog/gitlab-18-10-agentic-ai-now-open-to-even-more-teams-on-gitlab/)
*2026-03-19*

Agentic AI is changing how software gets built. But for many teams, especially small and midsize ones, the path to adopting it has felt like an all-or-nothing decision: commit to a full platform subscription, or don't use AI at all.That changes with GitLab 18.10. Starting today, Free Gi...

---
### [Agentic code reviews for $0.25 each](https://about.gitlab.com/blog/agentic-code-reviews-with-flat-rate-pricing/)
*2026-03-19*

Code review has become the bottleneck nobody budgeted for. Developers are shipping faster than ever with AI assistance, but the review queue hasn't kept up. Code review times have jumped 91% on teams ...

---
### [How to use GitLab Container Virtual Registry with Docker Hardened Images](https://about.gitlab.com/blog/using-gitlab-container-virtual-registry-with-docker-hardened-images/)
*2026-03-12*

If you're a platform engineer, you've probably had this conversation:&quot;Security says we need to use hardened base images.&quot;&quot;Great, where do I configure credentials for yet another registry?&quot;&quot;Also, how do we make sure everyone ac...

---

## Aggiornamento 2026-04-16

### [Manage vulnerability noise at scale with auto-dismiss policies](https://about.gitlab.com/blog/auto-dismiss-vulnerability-management-policy/)
*2026-03-25*

Security scanners are essential, but not every finding requires action. Test code, vendored dependencies, generated files, and known false positives create noise that buries the vulnerabilities that actually matter. Security teams waste hours manually dismissing the same irrelevant findings ac...

---
### [Agile planning gets a boost from new features in GitLab 18.10](https://about.gitlab.com/blog/agile-planning-gets-a-boost-from-new-features-in-gitlab-18-10/)
*2026-03-23*

GitLab's Agile planning experience is getting a significant upgrade. Starting in GitLab 18.10, the new work items list and saved views bring together two long-requested capabilities: one list that displays all work item types together, and saved views that let you store and return to customize...

---
### [GitLab 18.10 brings AI-native triage and remediation](https://about.gitlab.com/blog/gitlab-18-10-brings-ai-native-triage-and-remediation/)
*2026-03-19*

GitLab 18.10 introduces new AI-powered security capabilities focused on improving the quality and speed of vulnerability management. Together, these features can help reduce the time developers spend investigating false positives and bring automated remediation directly into their workflow, so...

---

## Aggiornamento 2026-04-15

### [A guide to the breaking changes in GitLab 19.0](https://about.gitlab.com/blog/a-guide-to-the-breaking-changes-in-gitlab-19-0/)
*2026-04-15*

GitLab 17.0 shipped with 80 breaking changes. GitLab 18.0 had 27. The upcoming GitLab 19.0 release is projected to include 15.We know that managing breaking changes across a major upgrade is time-consuming: It requires investigation and coordination across your organization. In response...

---
### [Changes to packages.gitlab.com: What you need to know](https://about.gitlab.com/blog/changes-to-packages-gitlab-com-what-you-need-to-know/)
*2026-03-31*

Over the past few months, we have been gradually migrating the infrastructure behind packages.gitlab.com to a new package hosting system.The base domain packages.gitlab.com remains the same, but URL formats, GPG key locations, network requirements, and the pack...

---
### [Getting started with GitLab feature flags in Python](https://about.gitlab.com/blog/getting-started-with-gitlab-feature-flags-in-python/)
*2026-03-26*

You've spent weeks building a new feature. It passes every test, the code review is done, and it's ready to ship. So you deploy it and within an hour your inbox is full of bug reports. The feature works fine for most users, but something about production traffic you didn't anticipate is causin...

---

## Aggiornamento 2026-04-15

### [Why We Chose the Harder Path: Docker Hardened Images, One Year Later](https://www.docker.com/blog/why-we-chose-the-harder-path-docker-hardened-images-one-year-later/)
*Tue, 14 Ap*

We're coming up on a year since launching Docker Hardened Images (DHI) this May, and crossing a milestone earlier this month made me stop and reflect on what we've actually been building. Earlier this month, we crossed over 500k daily pulls of DHIs, and over 25k continuously patched OS level arti...

---
### [GitLab and Vertex AI on Google Cloud: Advancing agentic software development](https://about.gitlab.com/blog/gitlab-and-vertex-ai-on-google-cloud/)
*2026-04-14*

GitLab Duo Agent Platform is helping redefine how organizations build, secure, and deliver software. Since its general availability in January 2026, the platform is bringing agentic AI to every phase of the software development lifecycle. Duo Agent Platform is an intelligent orchestration laye...

---
### [GitLab Duo CLI: Agentic AI for the development lifecycle, now in the terminal](https://about.gitlab.com/blog/gitlab-duo-cli/)
*2026-04-07*

Debugging a broken pipeline at the end of a sprint, or wiring AI into a CI/CD workflow that runs without anyone watching, is exactly where today's AI assistants fall short given their focus on coding – which is only a portion of the software lifecycle. They're built for interactive coding sess...

---

## Aggiornamento 2026-04-14

### [5 ways GitLab pipeline logic solves real engineering problems](https://about.gitlab.com/blog/5-ways-gitlab-pipeline-logic-solves-real-engineering-problems/)
*2026-04-09*

Most CI/CD tools can run a build and ship a deployment. Where they diverge is what happens when your delivery needs get real: a monorepo with a dozen services, microservices spread across multiple repositories, deployments to dozens of environments, or a platform team trying to enforce standar...

---
### [Streamline test management with the SmartBear QMetry GitLab component](https://about.gitlab.com/blog/streamline-test-management-with-the-smartbear-qmetry-gitlab-component/)
*2026-04-07*

In modern software development, test management and continuous integration are two sides of the same coin. DevSecOps teams need seamless integration between their CI/CD pipelines and test management platforms to maintain visibility, traceability, and compliance across the software development ...

---
### [Pipeline security lessons from March supply chain incidents](https://about.gitlab.com/blog/pipeline-security-lessons-from-march-supply-chain-incidents/)
*2026-04-07*

Note: The GitLab product did not use any of the compromised package versions mentioned in this post.In the span of 12 days, four separate supply chain attacks revealed that continuous integration and continuous delivery (CI/CD) pipelines have become a high-valu...

---

## Aggiornamento 2026-04-14

### [How to Analyze Hugging Face for Arm64 Readiness](https://www.docker.com/blog/how-to-analyze-hugging-face-for-arm64-readiness/)
*Mon, 13 Ap*

This post is a collaboration between Docker and Arm, demonstrating how Docker MCP Toolkit and the Arm MCP Server work together to scan Hugging Face Spaces for Arm64 Readiness. In our previous post, we walked through migrating a legacy C++ application with AVX2 intrinsics to Arm64 using Docker MCP...

---
### [From the Captain’s Chair: Naga Santhosh Reddy Vootukuri](https://www.docker.com/blog/from-the-captains-chair-naga-santhosh-reddy-vootukuri/)
*Wed, 18 Ma*

Docker Captains are leaders from the developer community that are both experts in their field and are passionate about sharing their Docker knowledge with others. “From the Captain’s Chair” is a blog series where we get a closer look at one Captain to learn more about them and their experiences. ...

---
### [GitLab named a 2026 Omdia Universe Leader](https://about.gitlab.com/blog/gitlab-named-a-2026-omdia-universe-leader/)
*2026-04-13*

GitLab is named a Leader in the 2026 Omdia Universe for AI-assisted Software Development, IDE-based Tools. Of the nineteen vendors evaluated by the independent analyst firm, GitLab earned best-in-class scores in three categories: Solution Breadth (100%), Strategy and Innovation (88%), and Core...

---

## Aggiornamento 2026-04-13

### [Docker Sandboxes: Run Agents in YOLO Mode, Safely](https://www.docker.com/blog/docker-sandboxes-run-agents-in-yolo-mode-safely/)
*Tue, 31 Ma*

Agents have crossed a threshold. Over a quarter of all production code is now AI-authored, and developers who use agents are merging roughly 60% more pull requests. But these gains only come when you let agents run autonomously. And to unlock that, you have to get out of the way. That means letti...

---
### [Building a News Roundup with Docker Agent, Docker Model Runner, and Skill](https://www.docker.com/blog/building-a-news-roundup-with-docker-agent-docker-model-runner-and-skill/)
*Fri, 27 Ma*

Hello, I’m Philippe, and I am a Principal Solutions Architect helping customers with their usage of Docker. I wanted a lightweight way to automate my IT news roundups without burning through AI credits. So I built a Docker Agent skill that uses the Brave Search API to fetch recent articles on a t...

---
### [Trivy supply chain compromise: What Docker Hub users should know](https://www.docker.com/blog/trivy-supply-chain-compromise-what-docker-hub-users-should-know/)
*Mon, 23 Ma*

We wanted to provide you information about a security incident that we became aware of that affects customers who use the Aqua Security Vulnerability scanner (Trivy) across multiple distribution channels including Docker Hub, GitHub, and npm. Between 18:24 UTC on March 19, 2026 and 01:36 UTC on M...

---

## Aggiornamento 2026-04-13

### [Gemma 4 is Here: Now Available on Docker Hub](https://www.docker.com/blog/gemma4-dockerhub/)
*Thu, 02 Ap*

Docker Hub is quickly becoming the home for AI models, serving millions of developers and bringing together a curated lineup that spans lightweight edge models to high-performance LLMs, all packaged as OCI artifacts. Today, we’re excited to welcome Gemma 4, the latest generation of lightweight, s...

---
### [Docker Offload now Generally Available: The Full Power of Docker, for Every Developer, Everywhere.](https://www.docker.com/blog/docker-offload-now-generally-available-the-full-power-of-docker-for-every-developer-everywhere/)
*Thu, 02 Ap*

Docker Desktop is one of the most widely used developer tools in the world, yet for millions of enterprise developers, running it simply hasn’t been an option. The environments they rely on, such as virtual desktop infrastructure (VDI) platforms and managed desktops, often lack the resources or c...

---
### [Run and Iterate on LLMs Faster with Docker Model Runner on DGX Station](https://www.docker.com/blog/blog-docker-model-runner-new-nvidia-dgx-station/)
*Tue, 31 Ma*

Back in October, we showed how Docker Model Runner on the NVIDIA DGX Spark makes it remarkably easy to run large AI models locally with the same familiar Docker experience developers already trust. That post struck a chord: hundreds of developers discovered that a compact desktop system paired wi...

---

## Aggiornamento 2026-04-12

### [Before You Migrate: Five Surprising Ingress-NGINX Behaviors You Need to Know](https://kubernetes.io/blog/2026/02/27/ingress-nginx-before-you-migrate/)
*Fri, 27 Fe*

As announced November 2025, Kubernetes will retire Ingress-NGINX in March 2026.
Despite its widespread usage, Ingress-NGINX is full of surprising defaults and side effects that are probably present in your cluster to...

---
### [Spotlight on SIG Architecture: API Governance](https://kubernetes.io/blog/2026/02/12/sig-architecture-api-spotlight/)
*Thu, 12 Fe*

This is the fifth interview of a SIG Architecture Spotlight series that covers the different
subprojects, and we will be covering SIG Architecture: API
Governance....

---
### [Reclaim Developer Hours through Smarter Vulnerability Prioritization with Docker and Mend.io](https://www.docker.com/blog/reclaim-developer-hours-through-smarter-vulnerability-prioritization-with-docker-and-mend-io/)
*Wed, 08 Ap*

We recently announced the integration between Mend.io and Docker Hardened Images (DHI) provides a seamless framework for managing container security. By automatically distinguishing between base image vulnerabilities and application-layer risks, it uses VEX statements to differentiate between exp...

---

## Aggiornamento 2026-04-12

### [Securing Production Debugging in Kubernetes](https://kubernetes.io/blog/2026/03/18/securing-production-debugging-in-kubernetes/)
*Wed, 18 Ma*

During production debugging, the fastest route is often broad access such as cluster-admin (a ClusterRole that grants administrator-level access), shared bastions/jump boxes, or long-lived SSH keys. It works in the moment, but it comes with two common problems: auditing becomes di...

---
### [The Invisible Rewrite: Modernizing the Kubernetes Image Promoter](https://kubernetes.io/blog/2026/03/17/image-promoter-rewrite/)
*Tue, 17 Ma*

Every container image you pull from registry.k8s.io got there through
kpromo, the Kubernetes image
promoter. It copies images from staging registries to
production, signs them with <a href="https://sigstore....

---
### [Announcing the AI Gateway Working Group](https://kubernetes.io/blog/2026/03/09/announcing-ai-gateway-wg/)
*Mon, 09 Ma*

The community around Kubernetes includes a number of Special Interest Groups (SIGs) and Working Groups (WGs) facilitating discussions on important topics between interested contributors. Today, we're excited to announce the formation of the <a href="https://github.com/kubernetes-sigs/wg-ai-gat...

---

## Aggiornamento 2026-04-12

### [Kubernetes v1.36 Sneak Peek](https://kubernetes.io/blog/2026/03/30/kubernetes-v1-36-sneak-peek/)
*Mon, 30 Ma*

Kubernetes v1.36 is coming at the end of April 2026. This release will include removals and deprecations, and it is packed with an impressive number of
enhancements. Here are some of the features we are most excited about in this cycle!
Please note that this information reflects the cur...

---
### [Announcing Ingress2Gateway 1.0: Your Path to Gateway API](https://kubernetes.io/blog/2026/03/20/ingress2gateway-1-0-release/)
*Fri, 20 Ma*

With the Ingress-NGINX retirement scheduled for March 2026, the Kubernetes networking landscape is at a turning point.
For most organizations, the question isn't whether to migrate to <a href="https://gateway-api.sig...

---
### [Running Agents on Kubernetes with Agent Sandbox](https://kubernetes.io/blog/2026/03/20/running-agents-on-kubernetes-with-agent-sandbox/)
*Fri, 20 Ma*

The landscape of artificial intelligence is undergoing a massive architectural shift. In the early days of generative AI, interacting with a model was often treated as a transient, stateless function call: a request that spun up, executed for perhaps 50 milliseconds, and terminated.
Tod...

---
Questo file viene aggiornato ogni giorno alle 09:00 (IT) da GitHub Actions.
Aggiunge automaticamente articoli da Kubernetes Blog, Docker, GitHub Blog, GitLab, CNCF.
NotebookLM sincronizza questo file come sorgente del notebook **Tecnologie Abilitanti IT**.

---
