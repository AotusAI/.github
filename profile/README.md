<div align="center">
  <a href="https://aotus.ai/"><img src="https://aotus.ai/android-chrome-192x192.png" width="80" height="80" alt="Aotus logo"></a>
  <h1>Aotus — Code that keeps moving.</h1>
  <p>Build with an agent in your editor or terminal. Give the cloud agent a task and a test before you sign off.<br>In the morning, review the diff and see what passed.</p>
  <p><a href="https://aotus.ai/download"><strong>Download Aotus</strong></a> · <a href="https://aotus.ai/docs">Read the docs</a> · <a href="https://marketplace.aotus.ai/">Explore the Marketplace</a></p>
  <p><sub>macOS · Windows · Linux</sub></p>
  <a href="https://aotus.ai/night-shift"><img src="./assets/day-to-night.svg" width="880" alt="Example Night Shift run: queue a fix for flaky checkout tests before signing off, with npm test as the acceptance check. Review a draft pull request with passing checks the next morning."></a>
</div>

## Build by day. Hand off at night.

**01 / Stay in your workflow.** Use the [Aotus IDE](https://aotus.ai/ide), a VS Code-compatible editor, or the [Aotus CLI](https://aotus.ai/cli) in your terminal and CI. The [Code Agent](https://aotus.ai/code-agent) proposes a plan, makes changes across files, and runs checks. Use [Agent Manager](https://aotus.ai/agent-manager) to follow parallel runs across projects.

**02 / Edit what actually ships.** [Design Mode](https://aotus.ai/design) puts your own components and design tokens on the canvas. Change the UI directly or describe what you want, then promote the change to a pull request.

**03 / Give the next task a finish line.** With [Night Shift](https://aotus.ai/night-shift), queue a cloud task with a command that can verify the result. Start with something small enough to review in one pull request:

```sh
aotus night add "Fix the flaky checkout tests" --done-when "npm test"
```

[Capuchin 2.0](https://aotus.ai/capuchin) is built for long, multi-step coding runs. [Auto](https://aotus.ai/auto) can pick a model for each step.

## Build on Aotus

GitHub is home to the **Go SDK** and the public source for Aotus plugins, skills, starters, and design adapters. Start with the repo that fits what you want to build:

| I want to… | Start here |
| :--- | :--- |
| **Embed the agent in a Go tool** | [Aotus Go SDK](https://github.com/AotusAI/aotus-go) runs your local CLI and lets your application approve or deny tool calls. |
| **Give the agent a repeatable workflow** | [Core Skills](https://github.com/AotusAI/core-skills), [Code Review](https://github.com/AotusAI/code-review), and [Test Writer](https://github.com/AotusAI/test-writer). |
| **Work on a real UI** | [Design Studio](https://github.com/AotusAI/design-studio), [Night Shift design templates](https://github.com/AotusAI/night-design), and adapters for [Next.js](https://github.com/AotusAI/design-nextjs), [React + Vite](https://github.com/AotusAI/design-react-vite), and [WordPress block themes](https://github.com/AotusAI/design-wordpress-block). |
| **Start a project or write a plugin** | [Starters](https://github.com/AotusAI/starters) for project recipes and [Plugin Dev](https://github.com/AotusAI/plugin-dev) for authoring guidance. |
| **Build with MonkeysLegion** | The [PHP API starter recipe](https://github.com/AotusAI/monkeyslegion) is based on the upstream [MonkeysLegion Skeleton](https://github.com/MonkeysCloud/MonkeysLegion-Skeleton). Pair it with the [MonkeysLegion design adapter](https://github.com/AotusAI/design-monkeyslegion). |

[Browse all repositories →](https://github.com/orgs/AotusAI/repositories) · [Find available releases in the Marketplace →](https://marketplace.aotus.ai/)

---

<div align="center">
  <a href="https://aotus.ai/">aotus.ai</a> · <a href="https://aotus.ai/changelog">Changelog</a> · <a href="https://aotus.ai/support">Support</a>
</div>
