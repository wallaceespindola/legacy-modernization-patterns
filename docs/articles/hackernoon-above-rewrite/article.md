<!--
HackerNoon metadata (adapted republish)
Title: Before AI Rewrites Your Legacy System, Make It Explain It
Canonical (first published): https://medium.com/@wallaceespindola/above-the-rewrite-how-ai-is-changing-legacy-modernization-ed757a9087a3
Original on HackerNoon: No
Category: Software Engineering
Tags: legacy modernization, software architecture, ai coding, strangler fig pattern, technical debt, refactoring, software engineering, ai
Meta description: AI makes it easy to convert legacy code into a modern language. Used first to understand the system and capture its behavior, it makes modernization safer.
tldr: AI makes it cheap to translate an old system into a new language, which is how you get a modern implementation of an outdated architecture. Use it first to explain the code and capture its behavior in tests, then let architecture decide what replaces it.
Featured image: banner.jpg (1400x600)
-->

# Before AI Rewrites Your Legacy System, Make It Explain It

**TL;DR:** AI makes it cheap to translate an old system into a new language, which is how you get a modern implementation of an outdated architecture. Use it first to explain the code and capture its behavior in tests, then let architecture decide what replaces it.

Give an AI coding assistant a twenty-year-old module and ask it to port the thing to a modern stack, and you'll probably get working code before lunch. It compiles, it looks clean, the linter is thrilled, and it carries every questionable boundary, hidden business rule and accidental coupling of the original into the new codebase. The tool did exactly what it was asked. The question was wrong. Congratulations, you now have legacy code with a fresh coat of paint.

Legacy modernization has traditionally started with a technology question: **what should we replace this system with?** A newer framework, cloud infrastructure, microservices, new APIs. Those questions still matter. AI makes a different one more urgent: **before we replace the system, do we actually understand it?**

A mature legacy application is rarely just old code. It holds years, sometimes decades, of business knowledge: business rules, edge cases, integration contracts, regulatory requirements, operational workarounds and decisions whose original context disappeared long ago. Sometimes the code is the best documentation the organization still has.

## AI changes the discovery phase

This is where artificial intelligence can have a significant impact.

Modern tools can help engineering teams analyze large codebases, explain unfamiliar modules, identify dependencies, uncover duplicated logic, generate documentation and create characterization tests around existing behavior.

Instead of beginning with:

**“What should we rewrite first?”**

we can begin with:

**“What does this system actually do, why does it exist, and which parts are still valuable?”**

That is a much stronger architectural starting point.

## Don’t reproduce the past faster

There is also a risk.

AI-assisted coding makes it increasingly easy to take an old application and convert it into a newer language or framework.

But newer code does not necessarily mean better architecture.

If we translate a poorly structured legacy system directly into modern technology, we may simply create:

**A modern implementation of an outdated architecture.**

The technology changes.

The problems remain.

Modernization should therefore be more than code conversion.

AI should help us understand the existing system. Architecture should determine what replaces it.

## Modernize capabilities, not classes

A legacy module called CustomerManagement does not automatically need to become a CustomerManagementService.

The better question is:

**What business capabilities are hidden inside it?**

It might actually contain:

- Customer onboarding
- Identity
- Contract management
- Preferences
- Notifications
- Billing

Those capabilities may have completely different scalability, security, ownership and lifecycle requirements.

Artificial intelligence can help uncover these boundaries.

But architecture must decide what those boundaries should become.

That is where modernization moves from **technology replacement** to **system reimagination**.

## Avoid the Big Bang

The same principle applies to migration.

Large rewrites look attractive on architecture diagrams, but the existing system usually continues evolving while the new one is being built.

Eventually, teams can find themselves maintaining two products:

**The legacy platform running the business**

and

**The future platform trying to catch up.**

Incremental modernization is often safer.

Patterns such as the Strangler Fig Pattern allow new capabilities to be introduced gradually while traffic and responsibilities move away from the legacy application over time.

AI can accelerate each step by helping with analysis, implementation, test generation and validation.

## Tests become the bridge

One of the most practical uses of AI in modernization is capturing existing behavior.

Before replacing a legacy component, teams can generate characterization and regression tests around what it currently does.

Then the modern implementation can be compared against that behavior.

Combined with techniques such as shadow traffic, parallel execution, feature flags and controlled rollouts, teams can increasingly move from:

**“We think the new implementation works.”**

to:

**“We have evidence that it behaves correctly.”**

That is a fundamentally safer way to modernize critical systems.

![Modernization flow: AI-assisted discovery explains the legacy code, the team maps business capabilities, characterization tests capture current behavior, capabilities move incrementally behind a Strangler Fig facade, and parallel runs turn the claim that it works into evidence that it behaves the same](diagrams/understand-then-modernize.png)

## Architecture still matters

Artificial intelligence can generate code quickly.

Architecture exists partly to decide which code should exist in the first place.

Modern systems still require deliberate decisions around:

- Domain boundaries
- Data ownership
- Security and identity
- Integration
- Resilience
- Observability
- Deployment
- Governance

The same applies to microservices.

A legacy monolith does not automatically need to become dozens of independently deployed services.

Sometimes a well-designed modular architecture is the better destination.

Services should exist because there is a clear reason for independent ownership, scalability, deployment or reliability, and not because microservices look modern on a diagram.

## The goal is not a newer system

The success of modernization should not be measured by how many lines of legacy code were rewritten.

Better questions are:

- Can teams deliver changes faster?
- Is the system easier to understand?
- Are incidents easier to diagnose?
- Can business capabilities evolve independently?
- Is security stronger?
- Can the organization introduce new products without fighting its own platform?

And perhaps the most important question:

**Will this architecture make the next ten years easier than the previous ten?**

## Make it explain before you let it rewrite

If you're about to start a modernization program with AI tools in the budget, try one rule before any code is converted: no module gets rewritten until the team can explain what it does, which business capabilities it hides and which tests prove its current behavior. Let the AI draft those explanations and tests. Let people check them against real outputs. Then decide, with architecture, what should replace it.

That order is slower in the first month and much faster in the second year. Your future on-call self will send a thank-you note. The rewrite that skips it is how you end up with a modern implementation of an outdated architecture, and a legacy system you still can't switch off.

## Further reading

If you’re interested in exploring legacy modernization, incremental architecture and AI-assisted software engineering further, these are excellent resources:

- [Martin Fowler: Strangler Fig Application / Rewriting Strangler Fig:](https://martinfowler.com/articles/2024-strangler-fig-rewrite.html) A foundational perspective on gradually replacing legacy systems instead of relying on risky Big Bang rewrites.
- [AWS (Amazon Web Services) Prescriptive Guidance: Strangler Fig Pattern:](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/strangler-fig.html) Practical architectural guidance for incrementally decomposing and modernizing legacy applications.
- [Microsoft Learn: Application Modernization Guidance for Azure:](https://learn.microsoft.com/en-us/azure/app-modernization-guidance/) A comprehensive modernization framework covering assessment, planning, modernization strategies, cloud adoption and AI opportunities.
- [Microsoft Learn: The 6 Rs of Application Modernization:](https://learn.microsoft.com/en-us/azure/app-modernization-guidance/plan/the-6-rs-of-application-modernization) A useful decision framework covering Rehost, Replatform, Refactor, Rebuild, Retire and Retain.
- [GitHub Documentation: Modernizing Legacy Code with GitHub Copilot:](https://docs.github.com/en/copilot/tutorials/modernize-legacy-code) A practical example of using AI to understand legacy code, map data flows, generate tests and progressively modernize an application.
- [IBM: Generative AI for Application Modernization](https://www.ibm.com/think/topics/generative-ai-for-application-modernization): An overview of how Generative AI can accelerate application assessment, transformation and modernization programs.

---

Need more tech insights?<br>
Check out my GitHub, LinkedIn, and Speaker Deck.<br>
Happy coding!

Wallace Espindola, Solution Architect<br>
GitHub: [https://github.com/wallaceespindola/](https://github.com/wallaceespindola/)<br>
LinkedIn: [https://www.linkedin.com/in/wallaceespindola/](https://www.linkedin.com/in/wallaceespindola/)<br>
Speaker Deck: [https://speakerdeck.com/wallacese](https://speakerdeck.com/wallacese)
