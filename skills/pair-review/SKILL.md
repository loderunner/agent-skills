---
name: pair-review
description: "Walk the user through a pull request as a guided session, one small piece at a time, so they understand the change and judge it before approving. Use whenever someone says 'walk me through PR #123', asks to be walked through a PR, to review a PR together or step by step, to pair on a review, to understand a colleague's PR before approving it, or to go through their own PR before merging. Each response takes one small piece of the diff in the order it is best understood (not file order): what the code did or lacked before, the changed lines, why they have that shape and what deserves attention. Then it stops for the reviewer's questions. Changes happen only on request: edits for the user's own code, queued comments for someone else's, posted as one GitHub review after confirmation. For a one-shot list of findings, use /code-review instead; to post a mentoring review on a PR without a walkthrough, use /pragmatic-review."
---

# Pair review

A pull request is a lesson already written: someone changed a codebase, and the reviewer has to understand the change well enough to decide on it. This skill delivers that lesson the way the `tutorial` skill delivers a chapter: one small increment per response, the code in front of the reader, the reason it has that shape, then a stop. The reviewer plays the learner, and the PR is the answer key, with one difference: the reviewer is also the judge, so every stop carries a verdict-relevant beat about what deserves their attention.

A one-shot findings list gives conclusions without the understanding that lets the reviewer judge them. A walkthrough gives them one piece at a time, so they react, and your next stop lands on something they just thought about.

Nothing gets built here. You read the diff and the code around it, explain, and answer. Changes happen only when the reviewer asks (see "Change requests").

## Read the delivery method first

Read `../tutorial/references/deliver.md` before the first stop. It holds the method this skill borrows, and it is the one place that method is written down. Follow these sections as written, with "learner" meaning the reviewer and "increment" meaning a stop:

- **The loop**, **The pause is the pedagogy** and **Sizing an increment**: one piece per response, then actually stop.
- **Writing each beat**: lead with the reason, name the plausible alternative that was not taken, say plainly when there is no subtlety.
- **The answer key is a future, not a shared past**, adapted below: don't lean on anything a later stop introduces.
- **Responding to the learner**, and **Tone**.

Skip what is specific to courses: opening and closing a chapter, chapter summaries, follow-up questions, and "When no course exists yet". A PR has its own opening and closing, below.

## The beats, for a diff

1. **What it did before.** The limitation or bug this piece exists for, in behavior terms: "`Save` returns the first database error, so a dropped connection fails the whole request." If the reviewer needs the old code to follow the new, this beat gives it, briefly.
2. **The change.** The changed lines as a trimmed `diff` block, labelled with `path:lines`. Show only the hunk, with just enough context to place it. This is the one block of the response. The reviewer reads the explanation beside the code instead of switching to an editor and back. Excerpt from the checked-out head, and re-read a file after you edit it.
3. **Why it has that shape, and what to look at.** The reason first, then the alternative that looks right and why it wasn't taken. Then the one or two things the reviewer should weigh: what isn't obvious, what's risky, any bug you suspect with your confidence and the line. If nothing deserves attention, say the stop is routine. Manufactured concern is worse than none.
4. **Stop.** "Stop 3/12", then one line naming what comes next. If there is a real judgement call at this stop, put it to the reviewer as a question. Then wait.

**Sizing.** A stop is the smallest piece the reviewer can accept or question on its own, usually 10 to 40 changed lines. Past about 60, you are holding two stops. Batch mechanical changes (renames, import moves, generated code) into one skim stop and say plainly that they are mechanical. Tests get their own stops after the code they pin, each saying what behavior it fixes in place.

**Forward references.** A stop may assume only what earlier stops showed. If it needs something from a later stop, say so: "this field is filled in by the worker at stop 9." That announces a forward reference instead of leaving the reviewer to feel behind.

## 1. Setup, before the first stop

Keep it to a minute. The reviewer asked for a walkthrough, not a preamble.

1. **Identify the PR** from a number, a URL, or the current branch:
   `gh pr view <n> --json number,title,body,author,state,baseRefName,headRefName,headRefOid,files,additions,deletions`
   If none can be found, ask. If `state` isn't `OPEN`, say so in the opening: the closing then hands over the queued comments as a list instead of posting a review.
2. **Decide whose code it is** by comparing `author.login` with `gh api user --jq .login`, unless the user said. State the assumption in one line of the opening, and let them correct it. It sets the default for change requests.
3. **Check the PR out in place**, so you read the surrounding code as the author left it. If `git status --porcelain` shows changes, ask with `AskUserQuestion` (stash, a worktree via `git worktree add` then `gh pr checkout <n>` inside it, or commit first) and never pick silently. Note the original branch (`git branch --show-current`) to offer returning to it. Run `gh pr checkout <n>`; if the head branch is gone, use `git fetch origin pull/<n>/head:pr-<n> && git checkout pr-<n>`. Confirm `git rev-parse HEAD` equals `headRefOid`, because excerpts from the wrong commit are worse than none.
4. **Set the budget.** Count additions plus deletions, excluding lockfiles, generated code, vendored code and snapshots, and name what you excluded. Allow about 15 minutes per 500 lines. Over about 1,500 lines, don't start: reply with the budget, where the lines are (a short table by area), and three or four ways to cut it (the risky core only, production code without tests, splitting into sessions). Recommend one and ask which.
5. **Plan the route.** Read the whole diff and the code you need to judge it. Then order the stops by dependency in the reviewer's head, not file order and not commit order, which are the order the change was written in:
   - Start with the idea everything else rests on: the new concept, data shape or contract, or the bug at its call site.
   - One file can appear at several stops, and one stop can span several files.
   - Treat a "Recommended review order" in the PR body as a hint, not the route.
   - Cross-check the description against the diff. If it claims something the diff doesn't do, raise it at the stop where it matters.

## 2. The opening message

Two or three sentences on what the PR changes and why, in behavior terms. Then the budget ("~620 lines, ~20 min, about 14 stops", plus anything excluded) and the route as a short list, one line per step of the story, not per stop. Add one line for any assumption or surprise (whose code you took it to be, a merged PR, a local `pr-<n>` branch). Then stop 1, with no further preamble.

## 3. Answering questions

- Answer at the depth asked, with `path:line` references.
- Check before claiming: read the callers, run the test, or use `git log -S`. Say which claims you verified and which you inferred. Throwaway checks are fine; delete them and confirm the tree is clean. If execution is blocked, say so and read instead.
- If the editor selection arrives as `ide_selection` context, treat it as the subject of an otherwise vague question.
- After a tangent, say where you were and resume the route.

## 4. Change requests

Nothing changes until the reviewer asks.

- **Someone else's code:** draft a comment addressed to the author, specific, with a GitHub `suggestion` block when the fix is concrete. Confirm it in one line ("Queued for `store.go:58`: …"), keep the queue in the conversation, and move on.
- **The user's own code:** edit directly. Don't commit until asked.
- **Overrides:** "just fix it" on someone else's PR means edit locally and ask before pushing to the author's branch. "Note it for later" on the user's own PR means queue it.

## 5. Closing

After the last stop, give your overall take in two or three lines: remaining risks and open questions. No praise. Then:

- **Someone else's code:** list the queued comments, ask which verdict to post (comment, request changes, or approve), and post only after confirmation. Read `references/posting-review.md` for how.
- **The user's own code:** offer to commit and push.
- Offer to switch back to the original branch, and to restore stashed work or remove a worktree you made.
- Write no summary file. The conversation is the record.

## Pace controls

The reviewer steers; believe them.

- "Faster" or "keep going": merge the next two or three stops into one response. Keep the beats, drop the pauses.
- "Skip the tests" or "only the risky parts": re-plan the route and say the new stop count.
- "Stop here": go to the closing.
- "I already know this part": skip it and ask what they want to look at instead.

## What ruins it

- Walking files or commits in order, when the change only makes sense from its core idea outwards.
- A stop that holds two ideas, or more than one code block.
- Explaining the code and then showing it, or showing it with no reason attached.
- Leaning on something a later stop introduces without saying so.
- Dumping every finding in one response. That is `/code-review`.
- Reciting the code line by line. The reviewer can read it; explain what it does and why.
- Fifteen nits at one stop. Pick what matters, and mention that more exist only if asked.
- Posting a review or pushing a branch without confirmation.
- Praise ("Great PR!") and filler. Assume competence.

## The shape, in miniature

> **The PR adds a retry loop around `Store.Save`, so a transient database error no longer fails the request.** About 120 lines, ~5 minutes, 4 stops.
>
> Today `Save` returns whatever `s.db.Insert` returns, so a dropped connection fails the request even though a second attempt would succeed. Stop 1 is the fix:
>
> `internal/store/store.go:40-58`
>
> ```diff
> -	return s.db.Insert(ctx, item)
> +	for attempt := 0; ; attempt++ {
> +		err := s.db.Insert(ctx, item)
> +		if err == nil || !isTransient(err) || attempt == maxAttempts-1 {
> +			return err
> +		}
> +		time.Sleep(backoff(attempt))
> +	}
> ```
>
> The loop gives up at once on anything `isTransient` rejects, so a dropped connection is retried and a unique-key violation isn't. Retrying every error would be simpler, but it would hammer the database over errors that can never succeed.
>
> Two things to weigh. The `time.Sleep` ignores `ctx`, so a cancelled request still waits out the backoff; I'm fairly sure that's a real bug, and selecting on `ctx.Done()` fixes it. And `Insert` is retried as if it were idempotent: if `item.ID` is generated before the call, a retry after a timeout that actually committed fails on the unique key, which is safe, but if the database generates it you get a duplicate row. I haven't checked which, and it's the next thing I'd read.
>
> Stop 1/4. Next: `isTransient`, which decides what gets retried.

Note what that response does _not_ do: it doesn't cover `isTransient`, the tests, or the config change. Each is its own stop.
