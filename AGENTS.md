# Repository instructions

Before editing, read README.md, all standards it lists, every applicable file under docs/standards/ and any nested AGENTS.md governing the affected paths. Apply current and future coding, testing, security and documentation rules to every change. Check the relevant standards again before reporting completion.

## Write all documentation for beginners

Apply this rule to every documentation change across the repository, including README files, standards, specifications, architecture documents, setup guides and troubleshooting instructions, regardless of file format.

Assume the reader has no prior knowledge of email systems, networking, security, programming or the tools involved. Begin with the reader's goal and explain why the topic matters. Introduce each concept in plain language before relying on it. Expand abbreviations on first use and explain what the named technology does here. Give enough context for someone reading the document independently.

Walk through unfamiliar processes in order. Explain who performs each action, what happens next and how the reader can recognise the result. Use concrete examples to illustrate permissions, decisions and failure cases. For procedures, explain prerequisites, where to run each command, what it changes and how to check the outcome. Preserve exact technical requirements and identifiers alongside the explanations.

Before finishing, reread the changed material from a beginner's perspective. Expand any passage that requires unstated knowledge or leaves the reader guessing why a step matters.

## Standards and implementation

When adding a standard, place it in docs/standards/ and link it from README.md. Apply the Markdown filename standard to new and renamed files and verify affected links.

For product work, consult the functional specification and architecture linked from README.md. Follow section 25.2 of the specification. Trace changes and verification to relevant requirement IDs. Preserve mandatory constraints, enforce permissions server-side and test denial and failure paths. Use real integration evidence for delivery and recipient provenance.

Record design decisions with rationale and relevant IDs. Flag conflicting requirements or unresolved product and security decisions for review before implementing the affected behaviour. Report checks run and any verification gaps.

