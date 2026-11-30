# CLAUDE.md

The `hebrish` Claude Code marketplace (Hebrish-ASR/Hebrish-Claude-Plugins). **Public.** Read
[AUTHORING.md](AUTHORING.md) before adding a skill.

- It lists two plugins, neither in this repo (each entry points at its own repo):
  `asr-mic-tuner` (Hebrish-ASR/ASR-Mic-Tuner, skills in its `skills/`) and `hebrish-setup`,
  at Hebrish-ASR/Hebrish-Agent-Skills (`strict: false`, skills listed in `marketplace.json`). Edit
  those skills there, then bump its `version` in `.claude-plugin/marketplace.json` and run
  `claude plugin validate .`.
- It also lists `asr-mic-tuner` (added 2026-11-30), likewise not in this repo: it points at
  Hebrish-ASR/ASR-Mic-Tuner (the app repo is the plugin; `strict: false`, its four `skills/` folders listed
  here). Add a new skill folder there to the `skills` list here, and bump `version` here when skills change.
- **`hebrish-maintainers` was deleted on 2026-11-09** (Daniel: two plugins in parallel was too
  risky). Every one of its skills moved to the private plugin `hebrish-private`
  (`danielrosehill/Hebrish-Private-Plugin`). Do not re-create a maintainer plugin here; new
  maintainer skills go in the private plugin.
