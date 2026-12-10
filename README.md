<p align="center">
  <img src="assets/icon.svg" width="256" alt="Rime blue agent face above two lines of text">
</p>

# Writing skills

Three skills that help coding agents write clear prose, documentation, and project READMEs. They work together and follow your project's writing style.

## Skills

- [Writing for humans](writing-for-humans/SKILL.md) sets shared rules for plain language, punctuation, and project voice.
- [Writing docs](writing-docs/SKILL.md) covers help pages, guides, and reference docs.
- [Writing READMEs](writing-readmes/SKILL.md) covers project overviews, quick starts, examples, and links to deeper docs.

## Install

With Node.js 22.20 or later, run this from your project directory.

```sh
npx skills add w0x7y/writing-skills --skill '*' \
  -a codex -a claude-code -a antigravity-cli
```

Keep the `-a` flags for the agents you use. Add `-g` to install for all projects. Start a new agent session to pick up the skills.

### Manual setup

Clone the repository and link the three skill folders into your agent's personal skills directory.

- Codex uses `~/.agents/skills`.
- Claude Code uses `~/.claude/skills`.
- Antigravity (`agy`) uses `~/.gemini/config/skills`.

The example uses the Codex path. Set `skills_dir` to the path for your agent.

```sh
git clone https://github.com/w0x7y/writing-skills.git
cd writing-skills
skills_dir="$HOME/.agents/skills"
mkdir -p "$skills_dir"
for skill in writing-for-humans writing-docs writing-readmes; do
  ln -s "$PWD/$skill" "$skills_dir/"
done
```

Keep the clone in place so the links stay valid. In a new session, ask your agent to write or edit a document as usual. It can select the matching skill automatically.

## License

[MIT](LICENSE)
