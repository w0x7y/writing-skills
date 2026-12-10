---
name: writing-docs
description: Write, edit, or review help pages, how-to guides, tutorials, and developer reference docs. For repository READMEs, use writing-readmes.
---

# Writing docs

Follow all rules in this skill unless the user gives different instructions.

Follow [writing-for-humans](../writing-for-humans/SKILL.md) for prose. For a repository README, see [writing-readmes](../writing-readmes/SKILL.md).

## Structure

- For procedures, put prerequisites before the steps that need them. Number actions that must happen in order.
- Show what success looks like when readers need to check the result, such as expected output or where to find a saved change.
- Use examples that show the documented task or API in use.

## Callouts and links

- Use a callout when readers could miss a warning, requirement, or helpful tip while skimming. Put it next to what it applies to and before any affected action. Use the alert style supported by the project. In GitHub Markdown, choose the label that fits from `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, and `[!CAUTION]`.

  ```markdown
  > [!WARNING]
  > This command replaces your config. Back it up before continuing.
  ```

- Give each procedure or reference topic one home. When an existing guide covers it, link directly to the relevant section with descriptive link text. Keep the prerequisite, consequence, or short context readers need at that point.

## Final pass

- Check commands, examples, UI labels, and claims against the source. Read procedures from start to finish to catch missing steps or prerequisites.
