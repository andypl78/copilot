---
description: >-
  Review criteria for Copilot prompts, instructions, agents, skills, and plugins.
applyTo: >-
  **/*.prompt.md, **/*.instructions.md, **/*.agent.md, skills/**, **/skills/**,
  plugins/**, **/plugins/**
---

# Copilot file review

Apply these criteria only when performing a code review and only to the
applicable file or directory types below.

Frontmatter must be valid YAML and satisfy the required fields, types, lengths,
and naming rules. Accept any valid YAML scalar style (plain, single-quoted,
double-quoted, literal, or folded); do not flag a value solely because it is not
single-quoted.

## Prompt files

Apply only to files ending in `.prompt.md`:

- Require Markdown frontmatter, a nonempty `description`, and an `agent` value
  of `agent`, `ask`, or `Plan`.
- Require a lowercase, hyphen-separated filename.
- Encourage `tools`; strongly encourage `model` and `name`.

## Instruction files

Apply only to files ending in `.instructions.md`:

- Require Markdown frontmatter and a nonempty `description`.
- Require a lowercase, hyphen-separated filename.
- Require `applyTo` to specify the applicable files; for multiple paths, use a
  comma-separated string such as `'**.js, **.ts'`.

## Agent files

Apply only to files ending in `.agent.md`:

- Require Markdown frontmatter and a nonempty `description`.
- Require a lowercase, hyphen-separated filename.
- Encourage `tools`; strongly encourage `model` and `name`.

## Agent skills

Apply only to folders in a `skills/` directory. Review `SKILL.md` against the
[Agent Skills specification](https://agentskills.io/specification), not just
general YAML syntax. Parsed values must meet the specification's field types,
structure, and constraints; scalar style is not itself a defect. The
repository's 10-character description minimum is an additional requirement.

- Require a `SKILL.md` file with Markdown frontmatter.
- Require `name` to match the folder name and be a string of 1–64 lowercase
  letters, numbers, and hyphens, with no leading, trailing, or consecutive
  hyphens.
- Require `description` to be a string of 10–1024 characters describing what
  the skill does and when to use it.
- If present, `license` must be a string identifying a license or referencing
  a bundled license file.
- If present, `compatibility` must be a string of 1–500 characters describing
  environment requirements.
- If present, `metadata` must map string keys to string values; quote versions
  if needed to keep them strings.
- If present, `allowed-tools` must be a space-separated string, not a YAML
  sequence; the field is experimental.
- Require a lowercase, hyphen-separated folder name.
- Require bundled assets to be referenced in `SKILL.md` and reasonably sized
  (under 5 MB per file).

## Plugins

Apply only to directories in a `plugins/` directory:

- Require a root `plugin.json` and a `README.md`.
- Require a lowercase, hyphen-separated directory name and a matching `name` in
  `plugin.json`.
- Require a nonempty `description` in `plugin.json`.
- If present, `tags` must be an array of lowercase hyphenated strings.
- If present, each item in `items` must have `path` and `kind`; `kind` must be
  `prompt`, `agent`, `instruction`, `skill`, or `hook`.
- The plugin must not reference nonexistent files.
