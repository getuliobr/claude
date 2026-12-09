# Skills and agents

Personal collection of reusable skills, agents and mods for coding assistants. Each folder under `skills/` is an independently installable skill (Codex or Claude Code, as noted below), each file under `agents/` is an independently installable Claude Code subagent, and each folder under `mods/` is a Claude Code mod: a plugin that changes Claude Code's own interface.

## Skills

| Skill | Purpose |
| --- | --- |
| [editable-diagrams](skills/editable-diagrams/SKILL.md) | Generate or use a visual reference, rebuild it as named HTML/SVG artwork, inspect the render, and refine through conversation. |
| [tv-control](skills/tv-control/SKILL.md) | Claude Code: control a Samsung Tizen TV on your network (keys, exact volume, apps, power) and look at its screen through screenshots, and an Android TV / Google TV too (keys, volume, apps, power). Needs [samsung-tv-remote](https://github.com/getuliobr/samsung-tv-remote). |
| [tv-youtube](skills/tv-youtube/SKILL.md) | Claude Code: search YouTube and play the chosen video or song on the Samsung TV, the same way a phone casts. Needs [samsung-tv-remote](https://github.com/getuliobr/samsung-tv-remote). |
| [alô](skills/alo/SKILL.md) | Claude Code: call you on Discord and talk by voice, or DM you and wait for the reply, while you're away from the terminal. Needs [alô](https://github.com/getuliobr/alo). |

## Agents

| Agent | Purpose |
| --- | --- |
| [relatorio-semanal](agents/relatorio-semanal.md) | Write a short weekly work report from your commits, pull requests and issues on GitHub, in Brazilian Portuguese, with issue numbers as Markdown links. |

### Install an agent

Copy the agent file into your Claude Code agents directory. User-level agents are available in every project:

```bash
mkdir -p ~/.claude/agents
cp agents/relatorio-semanal.md ~/.claude/agents/
```

To share it with a single project instead, copy it into that project's `.claude/agents/`. Start a new Claude Code session, or reload agents with `/agents`, if it does not appear immediately.

### Use relatorio-semanal

Run it from inside the repository you worked on. It needs `git` and an authenticated [GitHub CLI](https://cli.github.com/) (`gh auth status`), and it only reads the repository: it never checks out, stashes or edits anything.

```text
gera meu relatório da semana
```

```text
@relatorio-semanal relatório de 06/04 a 10/04
```

Without a date range it covers Monday of the current week through today. It groups the work by theme instead of by pull request, describes effects rather than code, keeps the technical terms your team already uses untranslated (ledger, webhook, deploy), and does not claim an open issue is in progress unless it finds commits for it. After the report it adds a short note listing what you should check before sending it. If the repository keeps a versioned work journal with an `autor:` field in the frontmatter, it reads your entries for the context behind each issue.

## Mods

| Mod | Purpose |
| --- | --- |
| [FileTree](mods/file-tree/README.md) | Keep a Neovim-style file tree docked beside the chat: nvim-tree look, vim keys, git marks, and Enter to `@mention` a file. |
| [gh-issues](mods/gh-issues/README.md) | List the GitHub issues of every project in the session's folder beside the chat, search them, read one with its comments in a sheet above the prompt, and hand it to Claude or a subagent. |
| [gh-prs](mods/gh-prs/README.md) | List the GitHub pull requests of every project in the session's folder beside the chat with their checks, read one's conversation or diff in a sheet above the prompt, and have Claude review it or fix its feedback. |

Load a mod for one session with `claude --plugin-dir mods/<mod>`. Each mod's README lists its keys and options.

## Install a skill

Copy the desired skill folder into your Codex skills directory:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/editable-diagrams "${CODEX_HOME:-$HOME/.codex}/skills/"
```

If it is already installed, review your local changes before replacing it. Start a new Codex session after installation if the skill does not appear immediately. The skill works with available image-generation and rendering tools; the Python starter itself uses only the standard library.

## Use the TV skills

`tv-control` and `tv-youtube` are Claude Code skills. They drive the Python tooling in
[getuliobr/samsung-tv-remote](https://github.com/getuliobr/samsung-tv-remote), so set that up first (clone, venv,
`remote.py pair <tv-ip>`; for screenshots, the TVShot app described in its README). For an Android TV, pair it with
`atv.py pair <tv-ip>` and type the code it shows. With both paired, the Samsung is the default; name the other one
("na outra TV", "na TCL") to use it. The skills look for the clone at `$TV_REMOTE_DIR`, defaulting to
`~/Documents/my-remote`.

```bash
mkdir -p ~/.claude/skills
cp -R skills/tv-control skills/tv-youtube ~/.claude/skills/
```

The samsung-tv-remote repository also ships them in `.claude/skills/`, so they load automatically when Claude Code
runs inside that clone. Then ask in plain language:

```text
coloca o volume em 20
```

```text
toca Tempo Perdido da Legião Urbana na TV
```

```text
tira um print da TV e me diz o que está passando
```

The TV calls need local network access, so Claude Code runs them outside its sandbox; you will be asked to
approve them unless your permissions allow it.

## Use alô

`alô` is a Claude Code skill. It drives the `alo` CLI from
[getuliobr/alo](https://github.com/getuliobr/alo), so set that up first. Setup takes:
- a Mac with Apple Silicon;
- `uv sync` and a one-time model download;
- a second Discord account (an alt) that is friends with your main account;
- `alo setup` to store the alt's token.

The skill looks for the clone at `$ALO_DIR`, defaulting to `~/Documents/alo`.

```bash
mkdir -p ~/.claude/skills
cp -R skills/alo ~/.claude/skills/
```

The alô repository also ships the skill at its root. Symlinking the clone as `~/.claude/skills/alo` works
too; install only one of the two. Then ask in plain language:

```text
me liga quando terminar os testes
```

```text
call me if the deploy fails, otherwise DM me the summary
```

```text
fica lendo minhas mensagens no discord enquanto eu tô fora
```

Calls go out through a selfbot on the alt, which breaks Discord's Terms of Service. The ban risk sits on the
alt. Voice, speech recognition and turn detection all run locally; nothing but Discord is contacted.

## Use editable-diagrams

```text
Use $editable-diagrams to generate a concept for a three-stage research
pipeline, then rebuild it as editable HTML/SVG. Keep the background transparent.
```

```text
Use $editable-diagrams to recreate this reference image closely.
Keep the wording exactly as supplied and inspect the exported result.
```

Later edits can use ordinary descriptions:

- “Give the arrow between the first two stages more space.”
- “Remove the title and keep it removed in future exports.”
- “Make the review stage green.”

Stable IDs and saved artifact decisions let the agent locate elements and preserve accepted choices. The working source remains editable; the visual concept is not used as a flattened final image.

## Try the starter

```bash
python3 skills/editable-diagrams/scripts/build_diagram.py \
  skills/editable-diagrams/assets/starter.json \
  --output examples/editable-diagrams/workflow
```

Open `examples/editable-diagrams/workflow.html` in a browser. It contains SVG and 4096px-wide PNG download buttons. The standalone SVG and JSON source are included too.

![Example workflow](examples/editable-diagrams/workflow.svg)

The starter supports horizontal pipelines with forward connections between adjacent nodes. Card text wraps, card heights grow, arrow anchors follow geometry, and gutters expand for labels. It is deliberately small: branching graphs and close reconstruction of complex references need a tailored layout. Font widths are estimated, so visual inspection remains required. SVG text uses Arial with fallbacks; exact metrics can vary by machine. Outlining a separate export is an option when exact font portability is necessary.

`decisions` in each scene records accepted choices; it is descriptive context for the agent, not executable layout configuration. Change the actual scene fields to implement those choices. Preserve IDs when renaming or moving elements. Color accepts six-digit hex codes, and `background` accepts a hex code or `transparent`.

## Develop and verify

```bash
python3 -m pip install pyyaml
python3 -m unittest discover -s tests -v
```

Tests cover diagram geometry after edits, long labels, text escaping, stable IDs, transparency, invalid connections and reproducible examples, and check that every agent has valid YAML frontmatter whose `name` matches its file name. GitHub Actions runs them on pushes and pull requests. Visual inspection is a separate required part of the skill workflow; these tests do not replace it.

Add future skills under `skills/<skill-name>/` with a `SKILL.md` and only the supporting files they need, and future agents as a single `agents/<agent-name>.md` file whose `name` matches the file name. Keep examples and repository tests outside installable skill folders.

## License

This repository is licensed under the [MIT License](LICENSE).
