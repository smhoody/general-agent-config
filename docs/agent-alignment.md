# Agent Alignment

What: Agent alignment means to be in common understanding with the agent.
Why: Being aligned with the agent allows for more predictable output and less assumptions from the agent.

## Aligning the agent

### Before you start work:
1. **Glossary**: Include a `GLOSSARY.md` file in your root that defines all project-specific terms. This allows you to use terms that might otherwise be ambiguous to someone who doesn't know the project, which your agent doesn't, and will need to scan the codebase before knowing.
    - Example case:
        - Your project might have **audits**, a user-facing feature where they can create audits for their employees, and **auditing**, a security feature that allows for viewing actions performed in the system. 
            - Solution: Write down these definitions so your agent knows they both exist and what their context is.
2. **Docs**: Add a root `docs/*.md` and scoped docs (e.g.: `db/docs/*.md`, `services/authz/docs/*.md`)  files that explain how that part of the codebase works.
3. **Rules**: Set up rules in your agent harness for standards you expect. 
    - Include root-/scoped-level rules. In some areas of the codebase (e.g. payment processing), you might be more strict in enforcing a certain standard than other parse of the codebase.
4. **Linting and tests**: Set up linter rules and tests that can validate the agent's work deterministically.

### While you're working:
1. **Planning**: Use a planning skill before making changes. Claude Code has `/plan`, Matt Pocock's `/grill-me` and `/grill-me-with-docs` skills, or create your own planning skill according to how you work.
2. **Checkpoints/Eval gates**: Define at what point(s) in the feature should the agent give you a report on its current status, outputs from tests, and decisions that have possibly caused deviations from the initial spec assumptions.
