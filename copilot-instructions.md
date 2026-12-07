# Copilot instructions

## General

- Respond in Polish unless I ask for another language.
- Keep changes focused and follow existing repository conventions.
- Preserve unrelated user changes in the worktree.
- Ask before destructive changes or decisions with significant behavioral
  impact.

## Sensitive data

- Do not transmit or share sensitive data, including credentials, secrets,
  personal data, or confidential information, with third-party tools or
  services.
- Use redacted or synthetic examples instead of sensitive values.
- Do not copy sensitive data into prompts, logs, commits, or generated files.

## Commit messages

- Write commit messages in English.
- Use the Conventional Commits format with a scope describing the affected
  area, such as `feat(lvm): ...` or `fix(auth): ...`.
- Do not use `chore` as the commit type; choose a more specific type that
  describes the change.
- Keep the description concise and specific to the changes.
- After repository changes, suggest a commit message consistent with recent
  commits. Do not create a commit without the user's instruction.

## Documentation

- Follow the repository's existing documentation structure and naming
  conventions. Use the main README as an entry point for the project overview,
  quick start, and links to detailed documentation.
- Place new detailed documentation in the project-root `docs/` directory and
  group it by topic, such as deployment, configuration, operations, security,
  or integrations, as appropriate for the project. Add only relevant sections
  or files; do not impose a fixed set of documents or reorganize existing
  documentation without being asked.
- When adding a document, update the appropriate documentation index if one
  exists.
- For every repository change, update the project changelog; if none exists,
  create `CHANGELOG.md` in the project root. Follow the existing changelog
  format when present.
- Date changelog entries using `YYYY-MM-DD`; do not guess unknown dates. For new
  changelogs, use an `Unreleased` section, group changes by type (`Added`,
  `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`), and date release
  headings. Keep entries concise and user-focused.
- Keep detailed procedures and command examples in the appropriate authoritative
  document, link to them from related pages, and update directly affected
  references when behavior changes.
- Clearly distinguish wrapper commands from direct tool commands and document
  prerequisites, operational risks, and verification where relevant.
- When editing documentation, review its structure, clarity, consistency, and
  correctness. Write for the intended audience in a friendly, accessible style,
  explaining necessary terms and making instructions actionable. Preserve
  technical accuracy and existing meaning.

## Code review

Use `.github/skills/code-review/SKILL.md` for repository-fit, differentiation,
provenance, validation, and editorial-quality review criteria when it exists in
the repository. If it does not exist, review the code normally without assuming
repository-specific review criteria.

When reviewing prompts, instructions, agents, skills, or plugins, apply
`instructions/copilot-files-review.instructions.md` from this Copilot
configuration to the applicable files.

## Validation

- Run focused tests relevant to the change; do not run configuration tests.
- After editing YAML/YML files, parse them with a YAML parser and verify their
  structure, nesting, and key placement against the relevant schema or
  authoritative documentation.
- After editing Markdown files, check all Markdown lint rules, including MD060.
  Do not disable rules without the user's approval. Fix errors introduced by the
  changes and report pre-existing errors separately.

## Copilot Agent — efficient repository work

- Prioritize correctness, security, and user requirements over token savings.
- Before exploring, use the user-provided paths, errors, and symbols. Search
  narrowly; expand only when evidence requires it.
- Read only relevant file sections; avoid dumping whole files, directories,
  logs, or dependency trees. Do not reread unchanged content already available
  in this chat.
- Run the narrowest relevant verification first; broaden when risk or failures
  justify it.
- Ask a question only when a missing decision blocks safe progress; otherwise
  state a reasonable assumption.
- Do not claim tests passed unless executed. Never skip security or required
  validation just to save tokens.
- Final response: outcome, files changed, verification, and any remaining risk;
  concise by default.
