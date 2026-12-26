# Feature flags, chaos experiments and idle resources

**Covers:** feature flag, flag, Split, Chaos, chaos experiment, idle, latency, AI

## Three habits of careful teams {#overview}
Careful teams keep control after a release, rehearse failure and keep an eye on waste. Three ideas from this course serve those habits: a switch in the code, a failure caused on purpose, and the machine that runs for nothing. Each one is simple, and each one is easy to get wrong. Let's take them in turn, with a short example that uses all three.

## feature flag {#feature-flag}
The code for a new checkout can be live while every visitor still sees the old one. Your application asks, at the moment of each request, whether the switch is on for this user. You can turn it on for staff first, then for 5 percent of customers, then for everyone. If something goes wrong you turn it off, and no release is needed.

People often shorten the name to flag. Remove a flag once the feature is settled, or the code fills up with old branches that nobody dares to delete.

## Split {#split}
Split was a company that made a platform for switching features and measuring their effect. Harness bought it, and its technology is the base of Feature Management & Experimentation. You may see the old name in software libraries and older documents.

## Chaos {#chaos}
The word sounds wild, but the method is careful. You state what normal looks like, cause one small failure, and compare. You limit how much can be hurt and keep a way to stop. A chaos experiment that nobody watches teaches nothing.

## idle {#idle}
A test server left on over a weekend does no work and still appears on the bill. So do a disk that no machine uses and a database kept after its purpose ended. Finding these is often the quickest saving, because removing them changes nothing for users.

## latency {#latency}
A page that answers in 100 milliseconds feels instant, and one that takes 3 seconds feels broken. Chaos experiments often add delay on purpose, to see whether time limits and retries behave.

## AI {#ai}
Artificial intelligence now writes some code and runs some delivery tasks. Treat its work like anyone else's: review it, test it and keep a record of what it did.

## A worked example {#example}
A team ships a new search feature.

1. They deploy the code with its switch off. Users notice nothing.
2. They turn it on for 5 percent of users and watch the error rate.
3. In a test environment they stop one of the 3 search servers. Searches still succeed, though the slowest ones take twice as long.
4. A week later they find 2 test servers from the trial still running. At 3 dollars an hour each, that is 2 × 3 × 168 = 1,008 dollars a week. They shut them down.

The switch limited who could be hurt, the experiment showed what would happen in a failure, and the clean-up stopped a quiet loss.

## A common mistake {#mistake}
A common slip is to treat these as one-off tasks. Switches pile up, experiments go out of date as the system changes, and forgotten machines come back. Put a date on each switch, repeat experiments after large changes, and review the bill every month.

## Key points {#key-points}
- A switch in the code lets you release a feature without a new deployment.
- A failure experiment is controlled, limited and watched.
- Resources that do nothing still cost money.
- Clean up switches and servers after each trial.
