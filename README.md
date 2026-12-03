# Content Farm

**The home of The Lossless Group's Obsidian plugins.** They help you research, cite, illustrate and transcribe, so your notes become content worth publishing.

Content Farm isn't a plugin you install. It's a *homerepo*: one place that holds all our plugins, plus the plans and lessons they share. Obsidian doesn't allow plugins inside plugins, so install each one you want by itself.

[See the website](https://lossless-group.github.io/content-farm/) · [See it used in our content](https://github.com/lossless-group/lossless-content)

## Our plugins

| Plugin | What it does |
|---|---|
| [Cite Wide](https://github.com/lossless-group/cite-wide) | Manages citations across a whole vault |
| [Image Gin](https://github.com/lossless-group/image-gin) | Makes, finds and uploads images |
| [Metafetch](https://github.com/lossless-group/metafetch) | Fills in a note's details from a web page or book catalogue |
| [Perplexed](https://github.com/lossless-group/perplexed-plugin) | Writes research with sources, using AI |
| [Stenographer](https://github.com/lossless-group/stenographer) | Turns videos, podcasts and meetings into transcripts, and plays them in notes |

More are in [`plugin-modules/`](plugin-modules), including early experiments.

## Third-party plugins

We keep these to study and learn from. Thanks to the people who make them.

| Plugin | By | What it does |
|---|---|---|
| [Obsidian Git](https://github.com/Vinzent03/obsidian-git) | Vinzent03 | Backs up a vault with Git |
| [Smart Connections](https://github.com/brianpetro/obsidian-smart-connections) | Brian Petro | Finds related notes |
| [Text Generator](https://github.com/nhaouari/obsidian-textgenerator-plugin) | nhaouari | Writes text with AI |
| [Task Manager](https://github.com/antoneheyward/obsidian-task-manager) | antoneheyward | Manages tasks and events |

Each has its own license. Read it before reusing any code.

## How this repo works

Each plugin is its own repo, added here as a git submodule. It builds, releases and works by itself.

```bash
git clone --recurse-submodules https://github.com/lossless-group/content-farm.git
```

| Folder | What's in it |
|---|---|
| `plugin-modules/` | The plugins |
| `context-v/` | Shared plans, lessons and reminders |
| `changelog/` | What shipped and when |
| `splash/` | The website |

Adding a plugin? Read [AGENTS.md](AGENTS.md) and the [submission checklist](context-v/reminders/Obsidian-Marketplace-Compliance.md).
