# Words of security and resilience testing

**Covers:** static analysis, dynamic testing, SAST, DAST, vulnerability, load testing, load test, Disaster Recovery

## Two ways of looking for trouble {#overview}
You can look for problems before users meet them in two broad ways. One looks for flaws that an attacker could use. The other asks whether the system keeps working when it is busy, slow or broken. Harness has a module for each, and both use a few words that are worth knowing well. We start with security and then turn to resilience.

## vulnerability {#vulnerability}
Think of an unlocked window. Nothing bad has happened yet, but someone could climb in. In software the window may be a query built from user input, an outdated library or a password left in a file. Scanners report each finding with a severity, such as critical or low, so that you fix the worst first.

## static analysis {#static-analysis}
A tool reads your files the way a careful reviewer would, and follows how data moves through them. Because nothing is executed, it can run on every change, early and cheaply. It may also raise false alarms, since it cannot see how the program behaves for real.

## SAST {#sast}
This is the security flavour of the idea above. It points at a file and a line, which makes fixing easy. A typical finding is user input that reaches a database query unchecked.

## dynamic testing {#dynamic-testing}
Here the tool treats your program as a black box. It sends requests and watches the answers. It finds problems that appear only in operation, such as a missing security header, but it cannot always say which line is at fault.

## DAST {#dast}
In a pipeline, this kind of scan usually runs after the application has been deployed to a test environment, because it needs something live to probe.

## load testing {#load-testing}
Suppose your shop handles 100 orders a minute today and a sale may bring 1,000. A load test sends that traffic on purpose, ahead of time, and you watch where the system slows or fails.

## Disaster Recovery {#disaster-recovery}
Plan for the day a whole data centre is unreachable. You need copies of the data elsewhere and a practised way to switch over. Two questions guide the plan: how much data may be lost, and how long the service may stay down.

## A worked example {#example}
A team prepares a release of its checkout service.

1. A static scan reports 1 critical finding in the payment code. The team fixes it before merging.
2. A dynamic scan of the test environment reports a missing security header. They add it.
3. A load run at 10 times normal traffic raises the response time from 200 to 900 milliseconds. They add a second copy of the service, and the time falls to 250 milliseconds.
4. A recovery drill restores the database from a copy in 40 minutes, within their limit of one hour.

Each check answers a different question, so passing one says little about the others.

## A common mistake {#mistake}
A common slip is to run these checks once, just before a big release, when there is no time left to fix anything. Put the quick ones in every pipeline run and schedule the slow ones.

## Key points {#key-points}
- Static checks read code. Dynamic checks probe a running program.
- Findings are ranked by severity, so fix the worst first.
- Heavy traffic and recovery drills show limits before real events do.
- Delay is a failure too, so test for it.
