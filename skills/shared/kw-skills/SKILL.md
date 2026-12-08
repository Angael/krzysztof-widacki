---
name: kw-skills
description: Sync/download/upload personal skills
---

# kw-skills

Source: `https://github.com/Angael/krzysztof-widacki`, dir `skills/` (local clone usually `~/repos/krzysztof-widacki`). Shared skills in `skills/shared/`, private in `skills/private/`.

- `uname -s` = `Darwin` (work): only `shared`. `Linux` (home): `shared` + `private`.
- Each skill lives in `${CODEX_HOME:-~/.codex}/skills/<name>`; `${CLAUDE_CONFIG_DIR:-~/.claude}/skills/<name>` is a symlink to it. Nothing else.

## Synced skills

Sync only skills on this list. Every other local skill is ignored: never upload, list as missing, or propose it.

- shared: `adhd`, `bro`, `great`, `grill-me`, `kw-skills`, `orchestrate-sol`, `refactors`, `sync`
- private: `analytics`, `dokploy`

Add a skill to the list and upload it only on my explicit command naming that skill (e.g. "upload `x` to my skills"). A general "sync" is not one. Remove a skill from the list only on my command too. If the repo has a skill not on the list, ask before adding or downloading it.

## Sync

Sync listed skills both ways: copy missing ones; on differences the newer version (file mtimes) wins. If both sides changed or it's unclear which is newer, show the diff and ask. Commit and push repo changes without AI attribution; commit list changes together with the skill they concern.

On first download of this skill, offer right away to install the other listed skills for this machine.
