---
name: review-loop
description: Review a change, fix what's found, and re-review until clean, ending with one list of decisions for the user. Use when asked for a review loop.
---

# Review Loop

## Principle

Fix on your own; never dismiss on your own. A wrong fix shows in the diff and the next round checks it. A wrong dismissal is invisible. Every real finding you don't fix goes to the user.

## Roles

- **You** run the loop. You verify and sort findings, decide when to stop, and write the final list, even when someone else does the fixing.
- **Reviewer**: independent. Use a fresh context each round, never the agent that wrote or fixed the change. Use whichever reviewer the user names or the environment provides. Give it only the target, and ask it to list what it covered and what it didn't; filter its findings afterwards.
- **Fixer**: whoever the session's setup or the user says.

Target: the change to review; ask if unclear. Round cap: 3 unless the user says otherwise.

## Each round

1. **Review** the whole change. If a reviewer fails, report it; don't retry silently.
2. **Verify** each finding against the code and merge duplicates. Drop findings that don't hold up, with a one-line reason. Skip items the user already declined this session.
3. **Sort** what's left:
   - **Fix now**: caused or worsened by this change, and either a real user would hit it in normal use and lose something or get stuck, or it breaks something that worked before, including regressions from earlier fixes.
   - **User's call**: everything else, including pre-existing issues, rare triggers, cosmetic issues, speculation, and fixes that need a design choice. If you can't state the user-facing trigger in one plain sentence, it goes here.
4. **Fix** the fix-now items. Logic fixes get a regression test that fails first, where the project has tests.

## Stop when

- **Clean**: a round has no fix-now items and the reviewer covered the whole change. If that's round 1, run one more round, asking the fresh reviewer to start from the callers and related code instead of the diff.
- **Design signal**: an earlier fix breaks the same area again, or most new fix-now items come from earlier fixes. Stop patching. Tell the user what the rounds revealed about the design and recommend what to replan.
- **Cap**: the round cap is reached. Report the last fixes as unreviewed, and say whether the findings were tapering off or point to a design problem.

## Final list

1. Rounds run, why the loop stopped, and whether the last fixes were reviewed.
2. **Fixed**: one line each.
3. **Needs your call**, numbered: trigger, impact, how often a user would hit it, whether it's pre-existing, and your recommendation.
4. **Dropped**: one line each, with the reason. Also list any reviewer failures.

The user's reply resumes the loop: their picks become fix-now items, and the round count resets. Don't show declined items again. The user can end the loop or skip the re-review at any time.
