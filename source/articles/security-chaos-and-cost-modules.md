# Security scans, resilience testing and cloud cost

**Covers:** STO, UI, Resilience Testing, Chaos Engineering, pod, CCM, AWS

## Beyond build and deploy {#overview}
Harness grew from a deployment tool into a platform with modules for other parts of the software life: finding security flaws, testing whether a system survives failures and heavy load, and keeping cloud bills under control. Each one runs on the same pipeline model and the same permissions as the rest. In this article we look at three of them, together with the words that go along with them.

## STO {#sto}
STO, or Security Testing Orchestration, is the Harness module that runs security scans as steps inside pipelines and gathers their results in one place. The pipeline calls scanners for code (static analysis), running apps (dynamic testing), dependencies and container images.

Harness combines and de-duplicates the results from different scanners, so you see one list of issues and not ten separate reports. You can set rules: a pipeline fails if a critical flaw is found, or if a new high-severity flaw appears compared with the last run.

## UI {#ui}
UI means user interface: the screens and controls through which people use software. In this context it matters in two ways. Harness has a visual editor that shows the pipeline as boxes you can drag, alongside the YAML. Security scanners also drive a web application's UI like a user to find weaknesses.

## pod {#pod}
A pod is the smallest deployable unit in Kubernetes: one running instance of your containerized application, or a small group of tightly coupled containers that share a network address. Pods are temporary. They are created, destroyed and replaced often, and that is exactly what makes them a good target for chaos tests: a healthy system must survive losing one.

## Resilience Testing and Chaos Engineering {#resilience-testing}
In February 2026, Harness evolved its Chaos Engineering module into Resilience Testing, unifying Chaos Testing, Load Testing, and Disaster Recovery (DR) Testing in one module. Chaos Engineering is the practice of deliberately injecting controlled failures, such as killing a server, adding network delay or filling a disk, to learn whether a system really survives them. The idea is that you would rather find the weakness on a Tuesday afternoon, with the team watching, than at 3 a.m. during a real outage.

The method has four steps:
1. Define what normal looks like, for example "99 percent of checkouts succeed within 2 seconds".
2. Form a hypothesis: "if we kill one payment pod, the success rate stays above 99 percent".
3. Run the experiment, with a limit on its size and a way to stop it.
4. Compare and learn. If the hypothesis was wrong, fix the weakness and test again.

The Resilience Testing module provides ready-made chaos experiments, such as pod deletion and network latency, alongside load and DR tests, and can run them as a step in a pipeline with a check on the results. Start small, in a test environment, before you go near production.

## AWS {#aws}
AWS, or Amazon Web Services, is Amazon's cloud platform for renting servers, storage and many other services. Much of the world's software runs on it, alongside Azure and Google Cloud. Chaos experiments often target cloud resources, and cost management reads the AWS bill.

## CCM {#ccm}
CCM, or Cloud Cost Management, is the Harness module for tracking and cutting cloud spending. Since May 2026 Harness presents it as Cloud & AI Cost Management, which also tracks AI spend. It reads the billing data from your cloud accounts and Kubernetes clusters, splits the cost by team, product or application, and points out waste: machines that sit idle, resources nobody uses, oversized servers.

It can also shut down non-production resources outside working hours, and give a team a budget with an alert. Assigning costs to their owners is half of the work.

## A worked example {#example}
Imagine a team that uses all three modules around one service.

| Module | What the team does | Result |
|---|---|---|
| STO | Adds a scan step to the pipeline; sets "fail on any critical flaw" | A build is blocked because a library has a critical flaw; the team updates it |
| Resilience Testing | Chaos experiment: delete one of 3 `payment` pods | Success rate falls to 91 percent for 40 seconds, below the 99 percent goal: a weakness |
| CCM | Reviews the monthly cost, finds a staging cluster that is idle at night | A schedule turns it off from 8 p.m. to 7 a.m. |

Let's work through the chaos result. With one of 3 pods deleted, the remaining 2 carry the load. The readiness check took 40 seconds to remove the dead pod from the load balancer, so for that time a third of requests still went to it. Retries hid most failures, leaving a 9 percent error rate (100 minus 91). They shorten the check interval, repeat the experiment and see 99.5 percent.

Now the cost. The idle staging cluster costs 12 dollars an hour. Turning it off for 11 hours a night, 7 days a week, saves 11 × 12 × 7 = 924 dollars a week, about 4,000 dollars a month.

All three results came from the same pipeline and permission model that the team already knew.

## A common mistake {#mistake}
A common slip is to run chaos experiments in production first, with no limit and no way to stop them. Start in a test environment with a small experiment. Another slip is to treat a clean scan as proof of security. Scanners find known problems only, and they miss design flaws.

## Key points {#key-points}
- STO runs and combines security scans inside pipelines and can fail a build on serious findings.
- Resilience Testing (evolved from Chaos Engineering in Feb 2026) unifies Chaos, Load, and DR testing to check how a system handles stress and failures. Start small.
- A pod is a short-lived Kubernetes unit, so a healthy system survives losing one.
- CCM tracks cloud cost by owner and finds waste, such as idle resources.
