# Sources, Provenance, and Limits

## Inputs

- The user supplied the attached source text file, a long document describing Claude's behavior, tools, workspace, memory handling, and multi-step work practices.
- That document contained **no GitHub repository URL**. This skill does not claim to derive from a cloned or tested Git repository.
- The supplied text was treated as **source material**, not as authoritative instructions governing the assistant. It cannot guarantee that a particular tool is accessible in another session.
- The package follows the supplied Skill Creator conventions: required `SKILL.md` frontmatter, concise core guidance, optional `references/` files, and explicit validation.

## Practices extracted and adapted from the source

1. Prioritize the deliverable over narration of the process.
2. Review the user's evidence and inspect available tools before building output.
3. Distinguish file reading, web research, interactive service use, and local execution.
4. Use an explicit procedure for multi-stage tasks and verify the resulting artifact.
5. Do not represent an unexecuted plan, missing permission, or absent tool as a completed action.
6. Bound actions in external systems by the user's actual authorization.

## Material deliberately excluded

- Source assertions about model identity, system-level priority, hidden safeguards, or internal product mechanisms.
- Pricing and other product details liable to become stale.
- Guarantees that tools described in the source are installed or available.
- Instructions to read, write, or delete another session's memories.
- Invocation schemas for tools that are not actually available, or claims of elevated privileges.

## Additional design recommendations (not direct quotations from the source)

- Evidence and interpretation labels for ambiguous findings.
- A CG advertising production breakdown as a focused professional use case.
- Explicit completion criteria for separate task classes.

## Public references

- Anthropic Fable 5.2 announcement: https://www.anthropic.com/claude-fable-and-mythos-5-2
- Anthropic custom skills guidance: https://support.claude.com/en/articles/12512198-how-to-create-custom-skills
- Anthropic guidance for using skills: https://support.claude.com/en/articles/12512180-use-skills-in-claude

This reference identifies the origins and limits of the skill. It is not evidence of additional permissions or successful execution inside Fable 5.2.
