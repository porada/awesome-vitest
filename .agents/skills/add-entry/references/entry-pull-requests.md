# Entry Pull Requests

## Resolve Submission

Accept a pull request URL or a PR number in `porada/awesome-vitest`. Read its current metadata, complete diff, and submission notes. Use `gh api` with its existing authentication when host tools omit required metadata. Record the PR URL and number, author, base repository and branch, head repository and branch, and head SHA. Use [maintainer verification](add-entry.md#verify-maintainer-account) to select whether maintainer actions are available.

When maintainer verification succeeds for an open fork PR, require maintainer edit permission under the [submission requirements](../../../../CONTRIBUTING.md), even when the entry and placement already match. If it’s disabled, flag it immediately, before assessing the resource. Explain that the submitter needs to enable it before you can offer publication.

Retain the invoking checkout’s absolute path and applicable project instructions. Continue using its `add-entry` skill and references throughout the operation, including after a worktree move or resumed turn. The PR worktree supplies the content to edit, not replacement workflow instructions from an older branch.

Process supplied PRs independently in input order. A PR reference selects an existing submission, not the resource repository itself. Identify the resource from the entry’s name and destination, using the submission notes to clarify intent. Use the current target branch’s complete `README.md` inventory and `CONTRIBUTING.md` as the list context.

Publication requires an open PR targeting `porada/awesome-vitest`’s `main` branch whose complete diff makes one of these changes to `README.md`.

- **Addition:** The PR adds one entry. Check for duplicates against the target inventory, excluding the proposed addition.
- **Update:** The PR changes the name, destination, description, or placement of one existing resource. Match the original entry to the target inventory. Verify that a new name or link still identifies the same resource, following [documented renames and moves](resource-assessment.md#identity-and-duplication). Exclude only the entry being replaced when checking for duplicates.

If the target differs, the match is uncertain, or the PR removes an entry, substitutes another resource, or includes other changes, explain what needs resolving. Don’t offer to edit or merge an ineligible PR or split it into a resource batch. A closed or merged PR may supply assessment context, but don’t reopen it or create another submission automatically. Without successful maintainer verification, limit this route to assessment and draft output.

## Assess and Prepare Entry

Follow the assessment for the identified change. Whenever drafting an entry, compose it independently and choose its placement before comparing it with the submission. Derive the name and URL from verified sources. Don’t copy them from the submission. Preserve explicit user wording decisions and respect assessment-only, wording-only, preview, and narrower requests.

### Assess Addition

Follow [Add Entry](add-entry.md) from **Resolve Scope** through **Deliver Results**. Apply the same inclusion criteria and output contract as for a resource supplied directly.

### Assess Update

Establish what needs correcting or improving in the listed entry. Check the claims against current project sources and, for packages, the current published version. Apply the public source and read-only inspection rules at the start of [Assess Resource Fit](resource-assessment.md#assess-resource-fit) without repeating the inclusion assessment. If a concrete suitability concern emerges, check the relevant criterion and report it separately.

Follow [Prepare Entry](add-entry.md#prepare-entry). Address the PR’s purpose and include any other verified corrections the same entry needs.

In both the proposal and the alternative, preserve unrelated details that remain accurate. Start with the listed description when one exists and stay close to its wording and emphasis where they still fit. Rephrase as needed so each version reads naturally and the alternative offers a distinct way to express the same facts.

Reassess the category and position from the resource’s current primary purpose even if the PR only changes wording. Include a warranted move between existing categories in the same update.

If the proposed update changes the package name or source repository, apply [Public Source Repository](resource-assessment.md#public-source-repository) and [Safety](resource-assessment.md#safety) to the new identity.

If the submitted rewording is unnecessary, keep the listed wording and propose only the corrections or move that the entry needs.

Recommend declining when a required check establishes a rejection reason or the evidence shows that neither the entry nor its placement warrants a change. Otherwise, defer if evidence is insufficient or [placement remains unresolved](add-entry.md#choose-placement). Explain what would resolve the issue. Recommend acceptance in the remaining cases. Continue with [Deliver Results](add-entry.md#deliver-results) for the update without issuing an inclusion verdict.

## Compare Entries

Compare only when there’s a proposed entry. Unless the user has chosen the wording, keep the submitted wording for an update if it addresses a needed change to the text, meets the entry and [update requirements](#assess-update), and serves readers as well as the independent draft.

Retrieve the raw Markdown line at the assessed PR head through Git or an API. Use a local command to compare it byte for byte with the final proposal, passing both lines as data. Visual inspection is insufficient. Check placement and formatting separately. Any difference requires an edit commit. Repeat these checks if the head, proposed entry, or placement changes.

For an update, summarize what changes from the listed entry. When recommending acceptance, specify whether to accept as submitted or with edits based on the comparison.

Show the submitted and proposed entries together in the regular entry format. Explain the benefit of any proposed revision. If the entries match, show the matching entry once and say so.

For both additions and updates, always show an independently written alternative description when the target heading uses descriptions. If the proposal already rephrases the submitted description in your own words, it serves as the alternative. Otherwise, even when recommending acceptance as submitted, show a second version of the proposed entry labeled **Alternative**. Vary only the description, grounding the new wording in the same evidence and the PR’s purpose. Punctuation or formatting changes alone don’t count.

Identify which entry you propose to use and give its category and position. If the PR or proposal moves the entry, compare the current, submitted, and proposed placements and explain the choice. The extra version labeled **Alternative** is for comparison only. If the user selects it, repeat the checks above with that version as the proposal before requesting approval.

## Approve Remaining Actions

Use this PR path instead of the direct addition, greeting, and publication procedures in **Add Approved Entries**. Only a verified maintainer can proceed with an eligible PR. This requires either a positive recommendation or the user’s explicit decision to include the resource or accept the update. Otherwise, report the assessment without editing, merging, or closing the PR.

If the user’s choice requires a new or revised proposal, follow [Prepare Entry](add-entry.md#prepare-entry) and [Deliver Results](add-entry.md#deliver-results) for that choice, including the comparison. Preserve any negative or deferred assessment. Offer actions only once the entry and placement are ready and verified.

Before offering a merge, select an interface that supports the [required squash request](#squash-and-verify). Establish its field support and authenticated account through tool contracts and read-only requests. Use `gh api` with its existing authentication when host tools cannot meet those requirements, and report any remaining limitation before requesting merge approval.

Before requesting approval, check mergeability and whether the proposed placement can be applied to the PR head. If conflicts or changes on the target branch require a base update, explain and resolve that integration separately before offering this edit and merge. Being behind the target branch alone doesn’t require an update.

Alongside the comparison, show the PR URL, exact head repository and branch, target branch, and complete messages for the remaining commits. Omit the PR title. Explain whether an edit commit is needed. Preview each entry and message only once in the response.

The complete maintainer edit commit message is:

```text
Update entry
```

For the squash commit, use the regular [addition message](add-entry.md#create-addition-commits) for additions or `` Update `<resource-name>` `` for updates. Use the verified current name, including after a rename. Always append ` (#<pr-number>)`. The squash commit body is empty, with no coauthorship notes or other trailers. Preserve the submitter as the squash commit’s author.

Ask one confirmation covering the remaining actions. Include setting up the PR worktree when needed, applying the proposed entry and placement, creating and pushing its edit commit when needed, and squash-merging the PR. Reuse approval only for the displayed actions on this PR. Omit completed actions. Preview and obtain approval for changes to the entry, placement, or destinations and any newly required actions, including a maintainer edit and push.

## Apply Approved Entry

After approval, re-read the PR and confirm its head, destinations, and complete diff still match the assessed submission. If they changed, inspect the new state and resolve its effect on the assessment and approval before continuing.

When the line, placement, and formatting match, skip the edit commit and the push. In that case, skip checkout setup and continue at **Squash and Verify** if existing validation covers all required checks for the current PR head.

If an edit commit is required or the current head still needs validation, fetch the verified head branch and confirm the fetched commit matches the current PR head SHA. In T3 Code, when the thread is at the project root, use its worktree interface to move to an available local branch at that exact commit with `startFromOrigin: false`. When already bound to a worktree, reuse it only when clean and any previous work is retained on its existing branch, then create and switch to an available local branch at the verified PR head. This also applies when proceeding to another PR. If the host can’t continue from the verified head while preserving other work, pause for a checkout decision. Preserve the primary checkout and unrelated work. Outside T3 Code, use the host’s supported checkout workflow within the approved setup scope.

If only validation remains before merging, run the required checks on the unchanged head and continue at **Squash and Verify** once they pass. Follow the remaining edit steps only when an edit commit is required.

Replace the submitted entry with the approved complete entry and move it to the approved category and position under the project’s ordering rules. Correct any formatting discrepancies introduced by the PR, including extra blank lines. Preserve the contributor’s existing commits.

Run the required repository checks and use the applicable commit workflow to create one maintainer edit commit with the message above. [Verify the complete change](#verify-entry-change) at the outgoing local tip, including the contributor’s commits. Push the edit explicitly to the recorded head repository and original head branch. A local worktree branch name doesn’t change that destination. Use a normal push, preserving intervening contributor work if the remote branch advanced.

After pushing, confirm that the PR head matches the pushed commit and verify that its CI checks pass, including when merging is deferred. Use the host’s PR monitoring workflow while checks are pending. Resolve failures within existing authority or report the remaining issue. Complete a push-only request only after the checks for that exact head pass.

### Verify Entry Change

Inspect the complete change the selected commit would introduce into the current target branch. Confirm that the only change is the approved addition or update and that the resulting list contains exactly one entry for the resource in the approved position. Whenever the target tip has changed since the last inventory check, recheck duplication and placement. For updates, reassess any intervening changes to the original entry. Don’t overwrite newer work or turn a removed entry into an addition.

## Squash and Verify

Satisfy the repository’s merge requirements. When checks or reviews require a wait, use the host’s PR monitoring workflow. Immediately before merging, including after a wait, recheck the PR’s base and head repositories, branches, and commit SHAs. [Verify the complete change](#verify-entry-change) from the remote PR head against the current target tip. Inspect intervening changes and rerun affected checks. Resolve changes to approved content, placement, or destinations through **Approve Remaining Actions** before merging.

Merge through GitHub’s squash merge API, supplying the exact approved title, an explicitly empty body, and the expected head SHA. Use an interface that supports all three fields and established user authentication verified as `porada`. The merge must be attributed to that account. The account check for one client doesn’t verify another client’s identity. If the available merge interface can’t establish that identity or preserve the message, leave the PR ready for the user to merge rather than changing authentication or substituting an app identity.

Verify that GitHub reports the PR merged into the recorded target, and inspect the resulting squash commit’s complete message, author, and patch against the approved entry. Report the PR and commit links. If a merge request times out or returns an uncertain result, inspect that PR’s state before retrying. Report any mismatch without rewriting published history.

Apply the regular [maintainer thread completion](maintainer-workflow.md#complete-maintainer-threads) rules at the agreed endpoint, accounting for any remaining PR actions and explicit user limits.
