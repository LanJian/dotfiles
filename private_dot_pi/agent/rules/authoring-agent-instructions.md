# Authoring Agent Instructions

Apply these rules when creating or editing agent instruction files, prompt templates, skills,
or rules:

- Keep each file under 200 lines.
  Exempt the global `AGENTS.md` when its rule index requires more space.
- Keep always-applicable instructions in the global `AGENTS.md`.
- Move other overflow into focused linked rule files or skills.
- Treat Markdown links as references, not automatic includes.
- Add each linked rule to the global `AGENTS.md` rule index.
  Each entry MUST state its trigger and file path.
- Use skills when the runtime should discover and load instructions by task description.
- Write concrete imperatives such as `Use pnpm, not npm`.
- Use MUST and NEVER only for hard rules.
- Use SHOULD for strong preferences.
- Use MAY only for explicit permission boundaries.
- Do not overuse MUST.
- Omit optional guidance.
- Use `you` when the agent is the actor.
- Use subjectless statements when describing artifact properties.
- Include only non-obvious commands, conventions, and risks.
- Use prose for sequential workflows.
- Use bullets for independent rules.
- Do not bold keywords for emphasis.
