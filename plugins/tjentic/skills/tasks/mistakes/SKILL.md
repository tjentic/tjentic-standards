---
name: mistakes
description: Use when handling a mistake in agent work on a TJentic repository, one the user points out or one you find, such as a skipped standard, a wrong lane or a step done by hand, to find whether a skill, its loading or a missing TJ check caused it.
---

# Mistakes in TJentic development

Apply `agent:mistakes`, splitting its skill defect, agent error and tool gap into the causes below. Collect each cause's evidence from the transcript of the agent that took the mistaken step, a subagent's own where a subagent took it, before naming the cause. A clear rule that reached the agent and was not followed stays an agent error, as `agent:mistakes` says; check whether its step is also deterministic.

| Cause | Evidence | Fix | Regression check |
| --- | --- | --- | --- |
| **Rule wrong or missing**: the skill, read as written, led there, or no skill covers the case | The rule quoted from the skill at the commit the session loaded, or the skill that should own it | Fix the rule in its publisher, as `template:update-skill` or `template:new-skill` says | The publisher's checker, where it can test the rule |
| **Misread**: the skill reached the agent and its text allows the reading taken | The skill's text in the session's instructions, its `Skill` call, its `SKILL.md` read or the user's command for it, and the sentence that allows both readings | Reword that sentence so it allows one reading | A fresh session given the same task follows the rule |
| **Not invoked**: the skill was listed but not loaded before the mistaken step | Its entry in the session's skill listing, and no `Skill` call, `SKILL.md` read or user command for it before that step | Rewrite its description from the missed moment, as `template:writing` says | A fresh session doing an ordinary task in that moment loads it, as `template:new-skill` tests |
| **Never reached**: the agent was never offered the skill | No listing entry or instructions text for it; the launch arguments where they survive; the repository's selection on the session's branch; the plugin's manifests and the marketplace's listing and pin as they stood at the session's start | Fix whichever failed: TJ's loading in `tjentic/tjentic`, the repository's selection, the publisher's manifests, or the marketplace's listing or pin | Where the fix lives: a TJ test that a session launched there is offered the skill, the plugin checker or `marketplace verify` |
| **Deterministic**: the step has one right result that code can produce or check | The step, and why no judgement chooses its result | Make TJ perform or enforce it. Drop the step from rules only TJentic's repositories load, and word a shared publisher's rule so the agent's tooling may perform it | The TJ test of that enforcement |

Find the evidence here:

- **Claude Code**: the transcript is `projects/<folder>/<session>.jsonl` under `CLAUDE_CONFIG_DIR`, normally `~/.claude`, and a subagent's is `projects/<folder>/<session>/subagents/agent-<id>.jsonl`. Its `skill_listing` attachment lists the skills offered. A `tool_use` named `Skill`, or the user's `<command-name>/<plugin>:<skill></command-name>`, loads one.
- **Codex**: the rollout is under `$CODEX_HOME/sessions/`, normally `~/.codex`. Its developer instructions list the skills offered; a read of a `SKILL.md`, or a skill body Codex inserts after the user names the skill, loads one.
- **Rule as loaded**: quote the skill's text from the session itself: in Claude, the message after the `Skill` call or command that opens `Base directory for this skill:`; in Codex, the `SKILL.md` it read or the body it inserted. Without it, read the copy the session used: under TJ, the plugin at the pin the `tjentic/marketplace` manifests held at the session's start, not today's `tj selection`; in a plain session, the client's installed copy.
- **Launch**: for a running session, `ps -o args= -p <pid>` shows Claude's `--plugin-dir` folders or Codex's `-c` settings. `tj report` lists the errors TJ recorded, with their session.

A gap in Claude Code or Codex that TJ could close is TJ's: fix it in TJ, not through the client's vendor. Record a TJ cause with `tj item create` from a `tjentic/tjentic` checkout, and fix it in the current work only when that work needs it or the user asks. Add the mistake as an acceptance case to the item, and to the design or plan step that gives TJ that control.

## Check

Check that each cause has its evidence from the transcript of the agent that made the mistake, its launch or its selection, that each fix went to the owner the table names with its regression check where one fits, and that every TJ cause is recorded in `tjentic/tjentic` with its acceptance case.
