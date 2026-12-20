# Agent Skills in JARVIS

JARVIS can import Skills that use Anthropic's portable Agent Skills format.

## Import a Skill

1. Open the **Skills** section in the JARVIS sidebar.
2. Choose **Import SKILL.md** to import one skill manifest, or **Import folder** to choose a complete skill folder.
3. A valid skill folder contains a `SKILL.md` file at its root.
4. The imported skill appears in the Skills list and can be enabled or disabled like other skills.

A minimal manifest looks like this:

~~~markdown
---
name: react-components
description: Build reusable React components when the user asks for front-end UI work.
---

# React components

Use small, accessible components with clear props.
~~~

The `name` must be lowercase letters, numbers, or hyphens (up to 64 characters). The `description` is required and limited to 1,024 characters.

## Progressive loading

JARVIS always includes the name and description of enabled imported Skills. It selects relevant Skills by comparing the current request with their name and description, then includes the selected Skill's full `SKILL.md` instructions and up to three Markdown reference files.

This keeps unrelated Skill instructions out of normal conversations.

## What is imported

- `SKILL.md`: frontmatter and full instruction body.
- Text resources in the selected folder: Markdown, text, JSON, YAML, TOML, Python, JavaScript/TypeScript, shell, HTML, and CSS files, subject to per-file and total size limits.
- Markdown references are included when their parent Skill is selected.

Binary assets such as images, fonts, and other non-text files are not imported by the browser client. Packaged scripts are stored as text references only; JARVIS does not execute imported scripts in the browser.

Import limits: each `SKILL.md` is limited to 90 KB, and text resources are limited to 50 KB per imported Skill. Skills are stored in this browser's local storage, so they are not automatically synced to another device or browser.

## Trust and safety

Only import Skills from sources you trust. Skill instructions are supplied to the model as additional user-level guidance and cannot override system safety rules or the user's explicit instructions. Content from external files and tools remains untrusted data.

## Format reference

The format follows the portable Agent Skills structure: required `SKILL.md` YAML frontmatter with `name` and `description`, Markdown instructions, and optional resource folders such as `references/`, `scripts/`, and `assets/`.

See the [official Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) and [authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices).
