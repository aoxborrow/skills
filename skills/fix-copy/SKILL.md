---
name: fix-copy
description: Fix website, UI and product copy by running every skill on the fix-copy roster (humanizer, sepia, ste80-humanizer, unslop-ui, avoid-ai-writing by default) independently and applying only the changes they agree on. Use when asked to fix, humanize, simplify, de-AI or unslop copy, UI text, microcopy or a page. Also manages the roster when asked to list, add, drop, emphasize or de-emphasize fix-copy skills.
---

# fix-copy

Runs several copy skills on the same text, then keeps the edits they agree on. The roster of skills, their weights and notes live in `roster.md` beside this file. Read it at the start of every run. If this file sits inside `~/.claude/plugins/cache/`, the roster is a cached copy that a plugin update overwrites, so tell the user to make lasting roster changes in the source repo instead.

## Roster commands

When the user asks about the roster rather than for a copy fix, edit `roster.md` and show the updated table. Do not touch any copy.

- **list**: print the roster table.
- **add <skill>**: add a row with weight 1. Confirm the skill exists first (see "Loading a skill").
- **drop / disable <skill>**: set weight to 0 and keep the row, so it can come back. Delete the row only if the user says remove.
- **emphasize <skill>**: weight 2. **de-emphasize**: weight 0.5. Any other weight the user names is fine.
- **note <skill> <text>**: set its Notes cell. Notes are instructions for that skill's pass, such as "only flag, never rewrite" or "ignore its dash rule".

Every roster edit also appends one dated line to the History section.

## Fixing copy

### 1. Scope

Work out exactly which text is in play: pasted text, a file, or the user-facing strings in some components (JSX text, labels, placeholders, aria-labels, titles, meta descriptions, i18n values). Never edit code, identifiers, class names, URLs, numbers, product names, commands, or anything inside code blocks. Keep every fact and claim. Copy must still fit where it renders: a button stays a button-length label.

### 2. Independent passes

Each skill with weight > 0 gets its own pass over the **original** copy. Passes never see each other's output, so do not chain them.

Run the passes in parallel with subagents when the Agent/Task tool is available, one subagent per skill. Otherwise run them one after another, starting each from the original. Give each pass:

- the skill to load and follow (and its Notes from the roster),
- the copy, with locations (file:line or a short label per string),
- this instruction: "Audit and rewrite this copy using only this skill's rules. Do not edit files. Return a list of findings, each as: location, the original span, the problem (name the skill's pattern), and your replacement, or 'delete' or 'flag only'."

### 3. Consensus

Group findings that touch the same span and point at the same problem, even if their wording differs. For each group, add up the weights of the skills that raised it.

The total active weight is the sum of the weights of the skills whose passes actually ran. A skipped skill (weight 0, or not installed) is left out of it.

If fewer than two passes ran, there is no consensus. Skip the rules below, apply nothing, and show the findings as suggestions.

- **Apply** a change when at least two skills raised it and their agreeing weight is at least half the total active weight.
- **Also apply** a change that fails the rule above, even one raised by a single skill, if at least one agreeing skill has weight 2 or more and the change is a pure cut (deleting filler, a dash, a redundant word) that changes no meaning.
- **Otherwise** do not apply it. List it under Minority suggestions.

If two groups that both qualify change the same span in incompatible ways, apply the one with more agreeing weight and list the other as a minority suggestion. On a tie, use the replacement rules below to pick one.

When agreeing skills offer different replacements, choose by: same meaning first, then clearest for a first-time reader, then shortest. Ties go to the higher-weight skill. Write the final wording yourself if a merge of their ideas is better than any single version, but stay within what they agreed on.

After applying, reread the result as a whole. Fix anything the merge broke, such as repeated words between adjacent strings, mismatched tone across a page, or a label that no longer matches its button.

### 4. Report

1. The edits (applied to the files, or the rewritten text if it was pasted).
2. A short table of applied changes: location, before, after, which skills agreed.
3. Minority suggestions: the same columns, with the single skill or minority that raised each one. Keep it short; skip trivial ones.
4. One line per skill that raised nothing or kept proposing things the others rejected. This is how the user decides what to prune.

## Loading a skill

Roster skills are installed Claude Code plugins. Invoke each by its plugin-qualified name in the roster (for example `humanizer:humanizer`) through the Skill tool. If that fails, or a subagent cannot invoke skills, read the SKILL.md directly. It is at `~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/` either at the root or under `skills/<skill>/`. Use the highest version, and read any reference files that SKILL.md says it loads. A skill that cannot be found is skipped. Name it in the report along with the threshold that resulted from leaving it out.
