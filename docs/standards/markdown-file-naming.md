# Markdown filename standard

Use this convention for repository Markdown files at every depth. Choose a short, descriptive name that stays useful across revisions.

- Use lowercase ASCII letters and digits. Separate words with one hyphen and end with lowercase .md.
- Match the entire filename against ^[a-z0-9]+(-[a-z0-9]+)*\.md$ using case-sensitive matching.
- Keep dates and revision numbers in document metadata.
- Preserve README.md and AGENTS.md wherever used. Preserve other exact filenames required by external tools and document the requirement in the relevant README.md.

For example, rename Web_Mail_Client_Functional_Specification.md to web-mail-client-functional-specification.md. Update links, references and document metadata in the same change. Check the exact spelling of each target, including case.
