---
name: common-mistakes
description: Check recent work against the user's list of mistakes Claude tends to make, or add a new mistake to that list. Use when the user says "invoke common mistakes", "check for common mistakes", or "add this to common mistakes" (or similar), or invokes /common-mistakes, optionally followed by "add <feedback>".
argument-hint: "[add <feedback>]"
---

# common-mistakes

The list lives in `mistakes.md`, next to this file. Read it first, every time.

Each entry has a `models:` line. `all` means every Claude model. Otherwise it lists model
families or versions, lowercase and hyphenated: `opus` matches any Opus, `opus-5.5` only
Opus 5.5. An entry applies to you if it says `all` or names your family or version (your
system prompt says which model you are).

Arguments: `$ARGUMENTS`

## No arguments, or anything other than `add …`: audit

Go through your work since the user's last substantial request: your replies, plans,
recommendations and code. For each entry that applies to you:

1. Ask its check questions against what you actually wrote, not what you meant.
2. Mark it **clear**, or **found** with a one-line quote or pointer to where it happens.

Then report as a short list, one line per entry, found ones first. For each one you found,
fix it in the same turn: redo the recommendation, change the code, or tell the user plainly
what was wrong with your earlier answer and what the corrected answer is. Do not mark an
entry clear without having checked it; "clear" from habit is the failure this skill exists to
catch. Name entries skipped because they apply to other models in a single closing line.

## `add <feedback>`: add a mistake

The feedback is usually about one concrete incident. Your job is to write down the general
habit behind it, so the entry fires in unrelated domains.

1. Work out the general pattern. Strip the project, the domain and the specific objects. Ask:
   what did I do wrong in a way I could also do in a different project? If the user's words
   already state the general version, keep their framing.
2. Check that the list does not already cover it. If an entry is close, sharpen that entry
   instead of adding a near-duplicate.
3. Append an entry to `mistakes.md` in the format of the existing ones:
   - a short title naming the habit;
   - `models:` (`all` unless the user says it is specific to a model);
   - `added:` with today's date;
   - one paragraph describing the habit and why it hurts;
   - two to four check questions that can be answered yes or no against a transcript;
   - two or three made-up examples from domains unlike the one that prompted it. Do not
     use the incident itself as an example.
4. Find the real file path (`~/.claude/skills` is usually a symlink into the user's dotfiles
   repository; use `realpath`), and commit there with `git -C <repo>`. If you are in a
   short-lived checkout, such as a cloud session, push too, or the entry is lost.
5. Show the user the entry you added in a few lines, and say if you merged it into an
   existing one.
