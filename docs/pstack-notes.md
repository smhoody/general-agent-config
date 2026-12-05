# pstack Notes

Source: [Lauren "poteto" Tan's pstack agent harness](https://github.com/cursor/plugins/tree/main/pstack)

## /poteto-mode

`/poteto-mode` is the main entry when talking to an agent, the agent will handle using the right skills from pstack for the task.

5 details that can be useful to include in the prompt:
1. **Goal**: what's wrong or what you want
2. **Completion Check**: must be able to verify with a pass or fail (avoid: "work on this", "make it better")
3. **Evidence**: ask for an output, a screenshot, etc., something for the agent to prove to you that the task is complete.
4. **Context**: an example case, reproduction steps, or a log.
5. **Constraints**: including "repro first", "don't change any code yet", "let me review before proceeding", each changes how the agent works.

Avoid:
1. Telling the agent how to complete a task; let it find a better path than one you'd pick.
2. Saying your theory of the cause (at first). Let the agent restate the problem before you share your bias.


## Understanding

* `/how`: explains what the code does now
    * Example: `/how do we dedupe notifications?`
* `/why`: digs up the reasons the code is shaped that way using PR discussions and commits.
    * Exmaple: `/why was the retry limit set to five? does the reason still hold?`
    * If you suspect there is some reason for why the code is that way, use `/why` then `/how`.
* `/teach`: blends both `/how` and `/why` into one explanation
    * Example: `/teach me how this PR changes retries. convince me it fixes the cause and not the symptom.`
    * This can also be used to understand why the agent made certain decisions.
* `/recall`: gives you proper context around a piece of work using relevant chats, issues, prior fixes, etc.
    * Example: `/recall catch me up on the export work from last week`
    * This is used for combining multiple chat sessions and other resources, not for one chat session.

## Design

* `/architect`: traces every system the change touches, then sketches 2 plans and picks the one where each piece of state has one owner, each task has one way to do it, and callers need to know least.
    * Example: `/architect design the import pipeline before writing any code. i care most about how callers use it.`
    * If you want to see the design before any code, you need to tell it.
    * For a large design, it will run `/arena` to help plan.
* `/arena`: creates N subagents that attempt to build the same thing and a coordinator takes the best parts of the builds into a final result.
    * Example: `/arena take my prompt to the arena verbatim. i want to compare their proposals with yours.`
    * Default subagents number is set in the `/setup-pstack` skill, default is 3 (2026/12/03).
* `/interrogate`: spawns N subagents to critique whatever you give it. Each subagent tries to break the intention of the code.
    * Example: `/interrogate the whole branch, but skeptically. no nitpicks unless it's an actual bug or regression.`
* `/poteto-mode prototype ...`: telling the agent to prototype a feature will cause it to build sketches (plans with code) in a directory. Works for behavior, algorithms, and UI.
* `/poteto-mode turn this design to a plan`: pstack has no plan skill, instead its encouraged to design first then plan

When to use each:
* A small, finished change you're unsure about needs /interrogate alone.
* A change that crosses function boundaries or moves ownership earns /architect, which brings /arena with it when the design is large or contested.
* A standalone decision where independent attempts would help, like naming, formats, or an algorithm, is /arena directly.
* A coverage matrix, set of parallel checks, or race with declared arms is /swarm.
* An open question you could answer by running something, like a layout, a timing, or an approach, gets a prototype, not a debate.
* A contested design that's expensive to reverse gets /architect, then /interrogate before shipping.
* Work that spans several PRs gets a plan, written after the design settles.
`/poteto-mode` applies this ladder of decision-making automatically (unless you think your judgement is better).


## Build

* `/no-comments`: spawns a read-only reviewer agent with a short keep list: license headers, doc comments on a public API, links that explain what code can't, behavior forced by an external dependency you can't reshape. Everything else goes.


## Ship

* `/poteto-mode land the stack`: verifies all related PRs and requests to merge. Use this after finishing a design implementation with multiple PRs; the agent will use subagents to verify PRs independently with fresh context, and requests to merge after all the testing succeeds.
