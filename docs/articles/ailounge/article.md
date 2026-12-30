<!--
AI Lounge metadata (new take on the legacy modernization articles)
Type: Article
Title: Ask AI what the old system does before you ask it to rewrite
Spaces (max 4): AI Engineering, AI Adoption, Agents
Tags: Legacy modernization, Software architecture, AI coding
Cover: banner.jpg (first image, 1600x900); second image: diagrams/explain-first.png
Live: https://ai.lounge.ai/p/ask-ai-what-the-old-system-does-before-you-ask-it-to-rewrite-dec-30-2026
Published: 2026-12-30
Earlier article on the idea: https://medium.com/@wallaceespindola/above-the-rewrite-how-ai-is-changing-legacy-modernization-ed757a9087a3
-->

# Ask AI what the old system does before you ask it to rewrite

**TL;DR:** Converting old code has become cheap, so the expensive mistake is converting something nobody understands. Use the model first as a reader: get the rules, the callers and the open questions, then record real outputs before you write new code.

Picture a pricing module that has been running for fifteen years. The people who wrote it have left, the documentation stops somewhere in year three, and it works. Someone gives it to a coding agent with the prompt "migrate this to a modern stack". The result compiles, reads well and has tests.

I'd worry about that result more than about a failed one. The agent converted what it saw, including the workaround for a customer who left years ago and the rule nobody remembers is a legal requirement. You now have the same questions as before, in newer code.

I've written about legacy modernization before, mostly for architects. This is the short version for people who build with agents, and it comes down to the order of two prompts.

## The first prompt is a reading task

Models are useful readers of old code. They don't get bored on page 40, and they can follow a field through several files. What they're missing is the reason behind it, and a good prompt makes them say so.

So before any conversion, I'd run something like this on one module:

```text
Read the module in <path>. Don't write any new code.

1. List each business rule as one sentence a domain expert can
   confirm. Give the file and line range for each one.
2. List what calls this module, and which files, tables and queues
   it reads or writes.
3. Group the rules by business capability, not by class or program.
4. List inputs that would show each rule at work, with the edge
   cases. Leave the expected output empty.
5. List what you can't explain from the code alone.
```

Three details in there do most of the work.

The line ranges make the answer checkable. A rule without a source is a guess, and a person can open the file and see. For the callers in point 2, I'd compare the answer with static analysis or the logs, because a model can miss a caller and sound just as sure.

The empty expected output is on purpose, and I'll come back to it.

Point 5 is the one I'd read first. "I can't tell why orders before 2014 skip this check" is worth more than ten clean summaries, because it tells you who to go and talk to while that person still works there.

## Rules belong to capabilities, not classes

Old modules collect jobs. Something called `CustomerManagement` may hold onboarding, contact preferences, contracts and a piece of billing, because that's where there was room at the time.

If you convert it class by class, you get a new `CustomerManagementService` with the same mix inside. Grouping the rules by capability gives you other options. Some parts move, some stay where they are, and some turn out to be dead code you can delete. Deleting is still the cheapest migration I know.

The model can propose the groups. Where to cut is a decision for people, since it depends on who owns the data and which team will run the result.

## Let the old system fill in the answers

Now the empty column. If you ask an agent to write tests for the new code, it will read the new code and describe it. Those tests pass on day one and prove very little.

What you want first is characterization tests, the name Michael Feathers gave to tests that record what a system does today. The agent suggests the inputs. You run them through the old system, and whatever comes out is the expected value, including the odd results. Then the new version has to match, or someone has to say in writing that a difference is wanted.

The order looks like this (there's a drawn version at the end of the post):

```text
old code -> AI explains: rules, callers, open questions
              |
         people confirm the rules and group them
              |
         old system runs the inputs -> recorded outputs
              |                              |
         AI helps write one new slice --> compare
                                             |
                    match: route traffic     differ: back to the rules
```

![Flow: old code is explained by AI into rules, callers and open questions; people confirm and group the rules; the old system runs the inputs and its outputs are recorded; AI helps write one new slice, which is compared with the recorded outputs. A match routes traffic to the slice, a difference goes back to the rules](diagrams/explain-first.png)

After that, the new slice takes over a piece of the traffic while the rest stays on the old system. That's the [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html) approach, and it's older than any of these tools. AI makes each step shorter. I don't think it makes it safe to skip one.

## When a comparison fails

A difference isn't always a bug in the new code. In the Java example in my repo, the parallel run puts each mismatch in a bucket: rounding, day count, within tolerance or unexplained. The first two have a known cause and need a decision. The last one is where you stop and go back to reading.

This is another good job for a model: grouping hundreds of mismatches by probable cause. A person still checks the cause before anyone closes it.

## When I'd skip this

- **Small tools:** if a script has one user and you can ask that user, just rewrite it.
- **Behavior you want to change:** recording the old outputs makes little sense for a process the business is about to redesign. Keep the rules, skip the tests.
- **Systems you can't run:** without a test environment or stored inputs and outputs, there's nothing to compare with. I'd solve that before anything else.
- **Code you can't share:** check which models your company approves for its source code first. Old code tends to contain names, comments and credentials that shouldn't leave the building.

It's also slower at the start. For a few weeks you'll have a list of rules and questions and no new code, and somebody will ask why.

## Try it on one module

1. Pick one module people avoid changing.
2. Run the prompt above and read point 5 first.
3. Take the rules to someone who knows the business and count how many they correct.
4. Record the old outputs for the inputs on the list.
5. Then decide: move it, leave it or delete it.

If the person in step 3 corrects nothing, I'd be a bit suspicious and check a few line ranges.

## Wrapping up

A rewrite used to be expensive enough that somebody had to understand the system first. That natural brake is mostly gone, so we have to put it back on purpose: explain, confirm, record, and only then convert.

Have you pointed an agent at code nobody understands anymore? What did it find that surprised you, and what did it get wrong? Let me know in the comments.

**Examples repository:** the prompt, the migration patterns and the Java parallel run are in [github.com/wallaceespindola/legacy-modernization-patterns](https://github.com/wallaceespindola/legacy-modernization-patterns).

---

Need more tech insights?

Check out my [GitHub](https://github.com/wallaceespindola/), [LinkedIn](https://www.linkedin.com/in/wallaceespindola/), and [Speaker Deck](https://speakerdeck.com/wallacese).

Happy coding!

Wallace Espindola, Solution Architect
