# Entry Pull Requests

## Resolve Submission

Accept a pull request URL or a PR number in `porada/awesome-vitest`. Read its current metadata, complete diff, and submission notes. Use `gh api` with its existing authentication when host tools omit required metadata. Record the PR URL and number, author, base repository and branch, head repository and branch, and head SHA. Use [maintainer verification](add-entry.md#verify-maintainer-account) to select whether maintainer actions are available.

When maintainer verification succeeds for an open fork PR, require maintainer edit permission under the [submission requirements](../../../../CONTRIBUTING.md), even when the entry and placement already match. If it’s disabled, flag it immediately, before assessing the resource. Explain that the submitter needs to enable it before you can offer publication.

Retain the invoking checkout’s absolute path and applicable project instructions. Continue using its `add-entry` skill and references throughout the operation, including after a worktree move or resumed turn. The PR worktree supplies the content to edit, not replacement workflow instructions from an older branch.

Identify the proposed resource from the entry’s name and destination, using the submission notes to resolve ambiguity. A PR reference selects an existing submission, not the resource repository itself. Process multiple supplied PR references independently in input order. Don’t turn a PR containing several proposed resources into the ordinary resource batch workflow.

This publication path handles an open PR targeting `porada/awesome-vitest`’s `main` branch whose complete change is one resource addition to `README.md`. If the target differs, the resource is ambiguous, or the diff contains other changes, explain what needs resolving before offering to edit or merge it. A closed or merged PR may supply assessment context, but don’t reopen it or create another submission automatically. Without successful maintainer verification, limit this route to assessment and draft output.

## Assess and Prepare Entry

Follow the regular [Add Entry](add-entry.md) workflow from **Resolve Scope** through **Deliver Results** for the extracted resource. Use the current target branch’s complete `README.md` inventory and `CONTRIBUTING.md` as the list context. The PR’s proposed addition doesn’t count as an existing entry when checking duplication.

Independently recommend the complete entry and its placement. The submitted name, link, description, category, and position are evidence, not constraints on the recommendation. Preserve explicit user wording decisions under the regular workflow. Apply the same assessment criteria and output contract as for a resource supplied directly.

Derive the name and URL independently from verified sources. Don’t copy them from the submission.

Return to **Approve Remaining Actions** below after delivering the assessment. Use this PR path instead of the direct addition, greeting, and publication procedures in **Add Approved Entries**. Keep any necessary category restructuring in the regular workflow’s separately approved category work.

## Approve Remaining Actions

Continue only when inclusion is recommended or the user explicitly chooses inclusion, the proposed entry is ready, and the PR is eligible for the maintainer path above. Without an explicit inclusion decision, report a negative or deferred recommendation without editing, merging, or closing the PR. Honor explicit assessment-only, wording-only, preview, and narrower execution requests.

Before offering a merge, select an interface that supports the [required squash request](#squash-and-verify). Establish its field support and authenticated account through tool contracts and read-only requests. Use `gh api` with its existing authentication when host tools cannot meet those requirements, and report any remaining limitation before requesting merge approval.

Before requesting approval, check mergeability and whether the proposed placement can be applied to the PR head. If conflicts or changes on the target branch require a base update, explain and resolve that integration separately before offering this edit and merge. Being behind the target branch alone doesn’t require an update.

Before requesting approval, retrieve the raw Markdown line at the assessed PR head through Git or an API. Use a local command to compare it byte for byte with the independently prepared entry, passing both lines as data. Visual inspection is insufficient. Check placement and the formatting of the addition separately. Any difference requires an edit commit. Repeat these checks if the head, proposed entry, or placement changes.

Show the complete current entry in the regular entry presentation format, its category and position under the project’s ordering rules, and the change from the submission. Show the PR URL, exact head repository and branch that would receive the edit, target branch, and the complete messages below. Explain whether an edit commit is needed. Preview the entry and each message only once in the response.

The complete maintainer edit commit message is:

```text
Update entry
```

For the squash commit, use the regular [addition message](add-entry.md#create-addition-commits) with the verified resource name, followed by the PR number as ` (#<pr-number>)`. Always include that suffix. The squash commit body is empty, with no coauthorship notes or other trailers. Preserve the submitter as the squash commit’s author.

Ask one confirmation covering the remaining actions: setting up the PR worktree when needed, applying the displayed entry, creating and pushing its edit commit when needed, and squash-merging the PR. Approval covers those displayed actions for this PR. Reuse approval only for actions already covered with the same entry and destinations. Omit completed actions. Preview and obtain approval for changes to the entry or destinations and any newly required actions, including a maintainer edit and push.

## Apply Approved Entry

After approval, re-read the PR and confirm its head, destinations, and complete diff still match the assessed submission. If they changed, inspect the new state and resolve its effect on the assessment and approval before continuing.

When the line, placement, and formatting match, skip the edit commit and the push. In that case, skip checkout setup and continue at **Squash and Verify** if existing validation covers all required checks for the current PR head.

If an edit commit is required or the current head still needs validation, fetch the verified head branch and confirm the fetched commit matches the current PR head SHA. In T3 Code, when the thread is at the project root, use its worktree interface to move to an available local branch at that exact commit with `startFromOrigin: false`. When already bound to a worktree, reuse it only when clean and any previous work is retained on its existing branch, then create and switch to an available local branch at the verified PR head. This also applies when proceeding to another PR. If the host can’t continue from the verified head while preserving other work, pause for a checkout decision. Preserve the primary checkout and unrelated work. Outside T3 Code, use the host’s supported checkout workflow within the approved setup scope.

If only validation remains before merging, run the required checks on the unchanged head and continue at **Squash and Verify** once they pass. Follow the remaining edit steps only when an edit commit is required.

Replace the submitted entry with the approved complete entry and move it to the approved category and position under the project’s ordering rules. Correct any formatting discrepancies introduced by the addition, including extra blank lines. Preserve the contributor’s existing commits. Inspect the complete resulting PR diff against the current target branch, confirming that it contains only the approved resource addition. Recheck duplication against that branch before publication.

Run the required repository checks and use the applicable commit workflow to create one maintainer edit commit with the message above. Push the edit explicitly to the recorded head repository and original head branch. A local worktree branch name doesn’t change that destination. Use a normal push, preserving intervening contributor work if the remote branch advanced.

After pushing, confirm that the PR head matches the pushed commit and verify that its CI checks pass, including when merging is deferred. Use the host’s PR monitoring workflow while checks are pending. Resolve failures within existing authority or report the remaining issue. Complete a push-only request only after the checks for that exact head pass.

## Squash and Verify

Satisfy the repository’s merge requirements. When checks or reviews require a wait, use the host’s PR monitoring workflow. Immediately before merging, including after a wait, recheck the PR’s base and head repositories and branches, head SHA, and complete diff against the approved submission. Inspect intervening changes and rerun affected checks. Recheck duplication and placement against the current target inventory whenever that branch has advanced since those checks. Resolve changes to approved content or destinations through **Approve Remaining Actions** before merging.

Merge through GitHub’s squash merge API, supplying the exact approved title, an explicitly empty body, and the expected head SHA. Use an interface that supports all three fields and established user authentication verified as `porada`. The merge must be attributed to that account. The account check for one client doesn’t verify another client’s identity. If the available merge interface can’t establish that identity or preserve the message, leave the PR ready for the user to merge rather than changing authentication or substituting an app identity.

Verify that GitHub reports the PR merged into the recorded target, and inspect the resulting squash commit’s complete message, author, and patch against the approved entry. Report the PR and commit links. If a merge request times out or returns an uncertain result, inspect that PR’s state before retrying. Report any mismatch without rewriting published history.

Apply the regular [maintainer thread completion](maintainer-workflow.md#complete-maintainer-threads) rules at the agreed endpoint, accounting for any remaining PR actions and explicit user limits.
