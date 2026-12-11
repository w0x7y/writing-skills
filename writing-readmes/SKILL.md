---
name: writing-readmes
description: Write, restructure, or review a repository README or README.md, including its project overview, quick start, and contribution details.
---

# Writing READMEs

Follow all rules in this skill unless the user gives different instructions.

Follow [writing-for-humans](../writing-for-humans/SKILL.md) for prose. When writing separate guides or reference pages, use [writing-docs](../writing-docs/SKILL.md).

## Start with the project

- Use the project name as the top-level heading. Explain what it does and what makes it worth choosing. Name what it replaces or the specific problem it solves when that helps position it. If you include a measured result, name the workload and link to the evidence.
- Put the most useful link near the top when readers need it, such as the docs, a playground, or a release page.
- Use the project's logo if it is intended for the README. Place screenshots next to what they illustrate. When listing multiple desktops, themes or demos, put each available screenshot directly below its entry. Include an AI or development disclosure when the maintainer has documented one.

## Get the reader to a first result

- Give the shortest supported path to install, run, or use the project. Put prerequisites before the commands and show what success looks like afterward.
- Keep sequential commands in one copyable block when readers can run them together. Split the block when readers need to make a choice, check a result, or act on a warning.
- Cover alternate setup paths when readers need them. Put a GitHub `> [!IMPORTANT]` callout immediately before the command block when readers must change a default command or flag for their platform or environment. Link to existing guides for platform-specific steps.
- For a repository readers browse, point them to the file, example, or guide they should open first.

## Organize the rest around reader tasks

- Pick an example, template, or demo that shows what the project does well. Give readers a short way to try it or link to the full example.
- Add sections for what readers need next, such as configuration, usage examples, or troubleshooting.
- Apply the shared [callout and link rules](../writing-docs/SKILL.md#callouts-and-links). Use a callout for important warnings, such as an upgrade that needs manual steps. Link to existing instructions and collect useful follow-up links, such as migration, known limits, or the changelog, under a short section near the end.

## Close with project details

- Tell developers whether contributions are welcome, limited, or closed when the project states a policy. If it accepts contributions, link to the contribution guide or give the first step. Flag an unclear policy for the maintainer.
- End with any other important details that have no better home above, such as the license, relevant external links, or credits.

## Check the README

- Verify commands, requirements, file paths, links, and claims against the repository. Check the license and contribution policy before stating them.
