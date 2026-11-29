# Darius Tokam

I build tools that show what an AI agent is doing, help it ask better questions, and review its work.

You'll find my open-source projects here and at [Arivex](https://github.com/Arivex-ca). Pick one below, try it, and tell me where it falls short.

[Portfolio](https://tokamdarius.ca) · [LinkedIn](https://www.linkedin.com/in/darius-tokam-1677b72a7/) · [Français](README.fr.md)

## Selected projects

### 01 / [MascotForge](https://github.com/Arivex-ca/mascotforge)

**Give your agent a face that shows what it's doing.**

A spinner tells you very little. MascotForge lets you design an animated mascot, connect its states to your agent, and export a web component. Blob and 3D styles run in the browser without an API key. AI video generation is a separate, paid option.

<a href="https://arivex-ca.github.io/mascotforge/">
  <img src="https://raw.githubusercontent.com/Arivex-ca/mascotforge/main/docs/media/demo.gif" alt="MascotForge demo: fox, snake, blob, and robot mascots animated across agent states" width="800">
</a>

[Try the playground](https://arivex-ca.github.io/mascotforge/) · [Watch the full video](https://arivex-ca.github.io/mascotforge/media/demo-video.mp4) · [Code and integration](https://github.com/Arivex-ca/mascotforge#for-agents)

### 02 / [superSkill](https://github.com/Darius-Tokam/superSkill)

**Get the questions right before the agent starts coding.**

Skills for clarifying a request through rounds of questions, sharpening a coding prompt, and removing filler from generated text. I adapt and package them for coding agents, with [credits to the original authors](https://github.com/Darius-Tokam/superSkill#credits).

After installation, start a conversation with:

```text
/superskill:cuisine-moi
I want to build a new feature. Help me work out the decisions first.
```

[Install for your agent](https://github.com/Darius-Tokam/superSkill#install) · [Browse the skills](https://github.com/Darius-Tokam/superSkill/tree/main/skills)

### 03 / [ai-packs](https://github.com/Darius-Tokam/ai-packs)

**Give an agent a specific job and a repeatable workflow.**

Claude Code plugins and n8n workflows for tasks such as reviewing a branch, investigating deployment failures, and preparing follow-up drafts.

Start with [pr-squad](https://github.com/Darius-Tokam/ai-packs/tree/main/claude/pr-squad): eight review roles cover secrets, dependencies, migrations, scope, tests, bugs, queries, and the PR description.

```bash
claude plugin marketplace add Darius-Tokam/ai-packs
claude plugin install pr-squad@ai-packs
```

Then run `/pr-squad:ship` in your project.

[Browse the packs](https://github.com/Darius-Tokam/ai-packs) · [Read pr-squad's test report](https://github.com/Darius-Tokam/ai-packs/blob/main/claude/pr-squad/test/RESULTS.md)

---

Found a bug or tried one of these in your own project? Open an issue in its repository. Include what you expected, what happened, and enough detail to reproduce it.
