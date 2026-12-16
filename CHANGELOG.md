# Changelog

Changes to the Memorium kit, newest first.

## 0.2.0 (2026-12-16)

- `garden`: new skill. It takes the setup upkeep out of `worklog`: paper cut groups, fix candidates, fixed since, `Fixes.md`, changelog entries, Skill changes, and Weekly checks. It reads the findings and paper cuts the worklog saved, so it runs right after the worklog or alone on an earlier window. Everything it proposes comes as one plan that waits for OK.
- `garden`: prunes. It proposes cutting skills with no real use in 60 days, deleting rule text that a hook, lint, or script now enforces, and, at most once a month, deleting one rules section that a small blind A/B test shows changes nothing.
- `garden`: a fix ladder, strongest first: code or tool, types, lint or hook, test, skill step, global rules line, doc. A new check must fail on a real past mistake first. When a structural fix lands, the old instruction goes.
- `garden`: diffs the skill repos under the new `garden_upstreams` key in `profile.md` since the last run, and lists ideas worth taking with a quote and path. Head SHAs live in `_meta/garden-checkpoint.json`.
- `worklog`: `sessions.py skills --since <ISO>` counts real skill use per skill: a skill tool call, a typed command, or a tool read of an installed `SKILL.md`. A skill that only sits in a system prompt's skills list does not count. It lists unused skills with their age.
- `worklog`: keeps only the memory job. Problems with its own findings go to the `papercut` skill, so garden sees them. The last step offers to run garden.
- `worklog`: `sessions.py` reads T3 Code's database, read-only, when it exists. Claude sessions that ran in T3 Code get the thread title, `harness: t3`, `t3_thread`, `t3_project`, and linked PR URLs in `list`, plus a header in `dump`. T3 Code's own helper runs under `~/.t3/caches/` are skipped.
- `worklog`: `sessions.py` skips automated runs in `list` and `stats`. A run counts as automated when it starts in a temp folder, sends one prompt, and calls no tools, such as a scripted grader. Both commands report the count as `skipped_automated`.
- `worklog`: stats count reviews by when they were submitted and merged PRs by merge date. The old counts took only PRs created in the window, so they missed reviews and merges on older PRs.
- `worklog`: each Friction item in a findings file has a `logged: yes | no | unsure` field. It says whether a paper cut in the window matches it.
- `worklog`: a session that already has a findings file from an earlier run gets an `## Update <YYYY-Www>` block appended, with its activity range and only the new work. `end:` moves forward. Earlier content stays.
- `worklog`: EXTRACT.md says each About you item starts with `kind:`. Some subagents wrote the kind as the key.
- `worklog`: the orchestrator names existing findings files to each subagent and tells it to fill `logged:` from the paper cuts.
- `worklog`: each open question names who, what, and where, so the user can answer it without the plan open.
- `worklog`: the plan shows the `skipped_automated` count as one line under dropped sessions.
- `papercut`: quote the description in the frontmatter. Its `"papercut: ..."` broke strict YAML parsers, so Pi skipped the skill.
- `worklog`: `gather.sh` stops with a clear error when GitHub or Confluence auth fails. A token that lost SSO for an org returned empty PR searches, and a Confluence 403 was written as zero pages, so a week could look empty with no warning.
- `worklog`: sessions started in the vault are listed and counted in stats again. Only worklog and meeting runs there are skipped. Real work often starts in the vault, and the old skip hid it.
- `papercut`: say that agents commit `_meta/papercuts/*.jsonl` with their vault commits and never edit a line.
- `worklog`: a Weekly checks step. List recurring upkeep under `weekly_checks` in `profile.md`, and each regular run offers it after the notes are written. The kit holds no details about the checks themselves.
- `papercut`: new skill. Agents log friction the moment it happens, one JSON line per cut in `_meta/papercuts/<YYYY-Www>.jsonl`, repeats included. Ten categories, from `correction` to `flaky`. The script refuses text that looks like a secret.
- `worklog`: reads the week's paper cuts as the main friction source. The plan groups cuts by cause, names the layer and place for each fix, and counts friction the sessions show that no cut logged. Each week gets a `_meta/papercuts/<YYYY-Www>.md` summary.
- `worklog`: skills listed in `skills_private` in `profile.md` are never offered for publishing.
- `tools/leak-guard`: new pre-push hook for public repos. Blocks a private term list, ignoring case and accents, in added lines, paths, commit messages, and authors. Also scans full history and the working tree.

- `worklog`: Skill changes no longer drafts a message to paste. Set `skills_publish_auto: true` in `profile.md` to run `skills_publish` after each run without asking.
- `meeting` and `worklog`: when a person has no handle in `people.md`, follow its "Finding someone's handle" steps before writing the name alone. If the section is empty, ask the user once and save the answer. The vault template has the empty section.
- `worklog`: a Skill changes step. When a run's fixes change your agent skills, it lists them as plain bullets you can paste to the people who use them. Set `skills_source` in `profile.md` to read changes from git, and `skills_publish` to name your own command for sharing them.
- `topic`: topics can name any live source, not only a repo. A brief lists sources under `live:`, each a `repo` or a read-only `command` (such as an issue tracker CLI), with a `checked` marker and a `snapshot`. Chat and update read every source and report what changed. Old `repo:` fields still work.

## 0.1.0

- First release: `worklog`, `meeting`, and `topic` skills, the vault template, and the bootstrap prompt.
- Session readers for OpenCode, Pi, and Claude Code (transcripts and prompt history).
- Stats: prompts, active hours split into weekday core, early, evening, and weekend, PRs, time to merge, and reviews per person.
- Optional Confluence source.
