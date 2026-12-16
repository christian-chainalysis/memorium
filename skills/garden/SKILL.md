---
name: garden
description: Tend the agent setup after the worklog. Turn paper cuts into fixes, publish changed skills, run weekly checks, and prune skills and rules that nothing uses or a check already enforces. Shows one plan and waits for OK.
disable-model-invocation: true
---

# Garden

The worklog records the work. Garden tends the setup the agents work in: skills, global agent rules, hooks, and docs. It adds fixes where friction keeps coming back, and it pulls out what no longer earns its place. Adding feels safe and removing feels risky, so without this pass instructions only pile up.

Follow the rules in `~/notes/AGENTS.md`. Read `~/notes/_meta/profile.md` first. Garden reads what the worklog already saved, never the sessions again, except for the skill use count in step 3.

Garden only reads until the user approves the plan. Every change waits for one OK.

## 1. Pick the window

Garden keeps its state in `~/notes/_meta/garden-checkpoint.json`:

```json
{ "last_run": "2026-10-12", "upstreams": { "<url>": "<sha>" }, "ablations": [{ "month": "2026-10", "section": "<heading>", "result": "kept" }] }
```

The window runs from `last_run` to the worklog checkpoint (`sessions.py checkpoint` in the `worklog` skill's `scripts/`). With no `last_run`, use the previous full ISO week. When the user names a window, use it. Garden runs right after the worklog, or alone on any window the worklog already wrote.

## 2. Friction to fixes

Read the inputs for the window:

- Paper cuts: `~/notes/_meta/papercuts/<YYYY-Www>.jsonl` for each week, with `papercut.py summary --week <label>` from the `papercut` skill.
- The Friction sections of `~/notes/_meta/findings/` files whose `date` falls in the window.
- Known fixes: `~/notes/_meta/Fixes.md` and `~/notes/_meta/Worklog Changelog.md`.

Then draft:

- **Paper cuts:** group the cuts by cause, not by wording. Count every cut, repeats included. For each group, ask what sits one level up: one missing doc, one skill step, one setup script, or one code bug can explain cuts that look different. Pick the fix on the ladder below, and say where it goes: a work repo PR, a personal skill, the global agent rules, the kit, or nothing for a one-off. Then count the Friction items with `logged: no`. A high count means agents are not logging, and the rule that tells them to needs work.
- **Fix candidates:** open friction only, ranked by how often it came back and how cheap the fix is. Before you list one, check that it still happens: read the current repo docs, skill, or config it points at. Friction older than a month is history, not a to-do, unless it showed up again in the last month.
- **Fixed since:** one line per old friction that a known fix now covers, with the count of sessions it cost. This shows the payoff of each fix.

### The fix ladder

Pick the strongest rung that fits:

1. code or tool
2. types
3. lint or hook
4. test
5. skill step
6. global rules line
7. doc

A new check (a type, lint, hook, or test) must fail on a real past mistake before you trust it. Take the mistake from a paper cut or a findings file, run the check on it, and show it go red. When a fix lands on rung 1 to 4, delete the old instruction that asked agents to behave. The check now owns the rule.

## 3. Prune

- **Unused skills:** run `sessions.py skills --since <60 days ago>`. A skill counts as used only when a tool call invoked it, the user typed it as a command, or a tool read its `SKILL.md`. A skill that only appears in a skills list in the system prompt is not use. Propose cutting each skill under `unused` that is older than the window (`age_days`). Claude Code deletes transcripts after 30 days by default, so say how far back the data reaches. A skill used only through `read` may have been edited, not run. Check one of its sessions before you call it used.
- **Rules a check enforces:** read the global agent rules (such as `~/.config/agents/AGENTS.md` or `~/.claude/CLAUDE.md`) and the user's skills. For each instruction, look for a hook, lint rule, or script that already blocks the same mistake. Propose deleting the text only when the check fires at the moment the agent would break the rule. Quote the line and name the check.
- **Upstreams:** `profile.md` may list skill repos under `garden_upstreams`, as GitHub URLs with an optional `/tree/<branch>/<path>`. For each, get the head SHA with `gh api repos/<owner>/<repo>/commits/<branch>`. Diff it against the SHA in the checkpoint with `gh api repos/<owner>/<repo>/compare/<old>...<new>`, limited to the path. With no saved SHA, read the current skills at the path instead. List the ideas worth taking, each with a short quote and its file path. Skip ideas the setup already has.
- **Ablation:** at most one section per month. Skip it when `ablations` already has this month. Pick one section of the global rules that was never tested. Pick three real past tasks from findings where the section could matter. For each task, run two fresh subagents with the same prompt, one given the rules with the section and one without. Tell them to plan or answer only, with no edits. Then have one more fresh subagent compare each pair under the labels A and B, without knowing which is which, and say whether the outcomes differ. Harnesses load the global rules on their own, so say when the test could not remove them. Propose deleting the section when no pair differs. Record the result either way.

## 4. Show the plan

Show one plan with every section above, then wait for the user. They may drop, reword, or approve each item. Make only the approved changes.

## 5. Write

- **Paper cuts:** write `~/notes/_meta/papercuts/<YYYY-Www>.md` for each week next to its `.jsonl`: the groups, their counts, the chosen fix and where it went, and the unlogged count. Leave the `.jsonl` as it is. It is the raw record.
- **Fixes:** in `~/notes/_meta/Fixes.md`, add each fix the user ships for a friction, with its date and link. Raise the "sessions affected" count on fixes that showed up again in this window.
- **Changelog:** for each change to a skill, the global rules, a hook, or a script, add a dated entry to `~/notes/_meta/Worklog Changelog.md`. Each entry says what changed, why, and which run found it. Removals get entries too.
- **Checkpoint:** save `last_run`, the new upstream SHAs, and any ablation result.

Commit in `~/notes` and push.

## Skill changes

After the fixes land, list every skill that changed in the window.

1. Find the skills. Check the fixes this run shipped, and `git log --since <window start>` in `skills_source` from `profile.md` when it is set. Fix PRs that are still open do not count yet. Ask whether they merged.
2. For each changed skill, write one bullet: the skill name, then what changes for the person who uses it, in plain words. Leave out why it changed, who asked, and any company or repo names. Keep it to 2 to 4 bullets in total.
3. Show the bullets in the run summary. Do not draft a chat message unless the user asks.
4. Drop every skill listed in `skills_private` in `profile.md`. Those stay private, so never offer to publish them. If `profile.md` sets `skills_publish` and skills remain, run that command with the remaining skill names and the bullets. Run it without asking when `skills_publish_auto: true`. Otherwise offer it first. The command owns how skills get shared and what counts as safe to share. This skill never pushes them itself.
5. Add a line to `~/notes/_meta/Worklog Changelog.md` that names the changed skills and whether they were published.

Skip this section when no skill changed.

## Weekly checks

`profile.md` may list `weekly_checks`: recurring upkeep the user wants offered each week, such as sweeping a skill's memory file. Each item names what to run, in the user's words. List the items and ask which to run now. Run only the ones the user picks. Each item owns its own steps and its own private details, so this skill holds no knowledge of them. Note the ones that ran in the run summary.

Skip this section when `weekly_checks` is unset or empty.

The run is done when the user saw one plan, every approved change landed with a changelog entry, the checkpoint is saved, and the push succeeded.
