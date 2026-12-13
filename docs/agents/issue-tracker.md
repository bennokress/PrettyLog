# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Make an issue a sub-issue of a parent**: `gh issue create --parent <parent> ...`, or `gh issue edit <parent> --add-sub-issue <child>` afterwards (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>` (database id, as in **Blocking** below). Without sub-issues, put `Part of #<parent>` at the top of the child body.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gh issue create --blocked-by <n>,<n> ...` or `gh issue edit <child> --add-blocked-by <blocker>` (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the blocker's numeric **database id** (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`, _not_ the `#number` or `node_id`). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Count open blockers**: `gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by` (open blockers only; 0 means startable). `gh issue view <n> --json blockedBy` also lists closed blockers, so filter it: `--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`.
- **Comment on an issue**: `gh issue comment <number> --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Close**: post the explanation with `gh issue comment <number> --body "..."`, then `gh issue close <number>`. On an already-closed issue, `gh issue close --comment` drops the comment and still exits 0.

This repo is `bennokress/PrettyLog`. Pass `--repo bennokress/PrettyLog` when more than one remote exists.

Infer the repo from `git remote -v`; `gh` does this automatically when run inside a clone.

File issues only into the user's own repo. Never file into `mattpocock/skills` (the repo these skills come from) unless the user owns it. In a fork, `gh` can default to the upstream parent, so before the first `gh issue create` of a session, check the target with `gh repo view --json nameWithOwner` and confirm it with the user if it is not their repo.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `gh pr view <number>`, then `gh pr view <number> --comments` (off a TTY, `--comments` prints only the comments, not the body), and `gh pr diff <number>` for the diff.
- **List external PRs for triage**: `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.
- **Comment / label / close**: `gh pr comment`, `gh pr edit --add-label`/`--remove-label`, `gh pr close`.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `gh pr view 42` and fall back to `gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gh issue create --label wayfinder:map`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (see **Make an issue a sub-issue of a parent**). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: list the map's open sub-issues with no assignee and no open blocker, in map order; the first wins. `gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`. Without sub-issues, read the children from the map's task list instead, and drop any with an assignee or an open issue in its `Blocked by` line.
- **Claim**: `gh issue edit <n> --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment <n> --body "<answer>"`, then `gh issue close <n>`, then append a context pointer (gist + link) to the map's Decisions-so-far.

## Specs from a map

Used by `/to-spec` when it writes a spec from a finished wayfinder map. A spec is not a ticket: it holds what the map decided, for `/to-tickets` to cut into build tickets.

- **Read every resolution in full first.** The map's Decisions-so-far is an index of one-line gists, too thin to write a spec from. Read the map body, then each closed child ticket with all its comments, and take the decisions from the resolution comments.
- **Closed children**: `gh api repos/bennokress/PrettyLog/issues/<map>/sub_issues --jq '.[] | select(.state == "closed") | .number'`, then `gh issue view <n> --json title,body,comments` for each.
- **Publish the spec as a child of the map**, labelled `wayfinder:spec` next to the `ready-for-agent` that `/to-spec` sets: `gh issue create --parent <map> --label ready-for-agent --label wayfinder:spec --repo bennokress/PrettyLog ...`.
- **A spec stays off the frontier.** The frontier query skips children labelled `wayfinder:spec`, so `/wayfinder` never picks a spec as its next ticket. The map stays open while one of its specs is open; the maintainer closes it after that.
- **Frontier query with specs left out**: the frontier query of `## Wayfinding operations` filters no labels, so on a map use it with one more condition: `gh api --paginate repos/bennokress/PrettyLog/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0 and (any(.labels[]; .name == "wayfinder:spec") | not)) | "#\(.number) \(.title)"'`.
- **One spec per map is the default.** A map may carry several specs. Propose a split only when a single spec would grow too long to read, and agree it with the maintainer before writing.

## Review before publishing

Used by `/to-spec` and `/to-tickets`: a fresh reviewer reads the draft before it goes to the tracker.

- **When**: `/to-spec` once the spec is written, before publishing it. `/to-tickets` once the breakdown is drafted, before quizzing the maintainer on it.
- **Start** a subagent with the `Agent` tool, `subagent_type: Requirements Reviewer`, without `model` and `effort`; when the `Agent` tool does not know that type, use `general-purpose` and tell the maintainer. The brief begins with `Review this spec draft.` or `Review this ticket breakdown.`, then holds the draft in full: the whole spec, or every ticket with title, blocking edges, what it delivers and its acceptance criteria. Add the map's number for a spec from a map, the spec's number for a breakdown.
- **Wait** for its report: the subagent runs in the background, so end your turn until its notification arrives.
- **Act on it**: work every finding under `Vor dem Veröffentlichen klären` into the draft when its `Vorschlag` follows from the sources; put the rest to the maintainer with its `Beleg`, together with the `Hinweise`. For `/to-tickets` that is part of the quiz. Publish once the maintainer agrees.

## Wording before publishing

Used by every skill that publishes prose to the tracker: a map, a spec, a ticket, a resolution comment. Run a text longer than a few sentences through the skill `writer-rules` in embedded mode before it goes out, after the `Requirements Reviewer` where one runs. A short status comment goes out as it is.

## Implementing a spec

Used by `/implement-spec` when it builds the build tickets of one spec in a run.

- **Children of a spec**, in the order the spec lists them, with state, labels and assignees: `gh api --paginate repos/bennokress/PrettyLog/issues/<spec>/sub_issues --jq '.[] | {number, state, labels: [.labels[].name], assignees: [.assignees[].login]}'`.
- **Build tickets** are the open children with `ready-for-agent` and without `wayfinder:spec`. **All build tickets are closed** when every child of the spec with `ready-for-agent` is closed; children with `wayfinder:spec` or `ready-for-human` (such as the collective ticket of an afk period) do not count.
- **Order by blockers**: start from the spec's order and move a ticket behind every open blocker that is itself in the run. A ticket with an open blocker outside the run (in another spec, excluded by the run, or skipped itself) is skipped and named with that blocker.
- **Blockers of a ticket**: `gh api --paginate repos/bennokress/PrettyLog/issues/<n>/dependencies/blocked_by --jq '.[] | "\(.number) \(.state)"'`. Open blockers only, as a count: `gh api repos/bennokress/PrettyLog/issues/<n> --jq .issue_dependencies_summary.blocked_by`; 0 means startable.
- **Marked comments**: `/implement-spec` marks its comments with an HTML comment as the first line, `<!-- implement-spec:<mark> ... -->`. On a build ticket the marks are `question`, `answer`, `blocked` and `judgement`, on the spec `start`, `review` and `verdict`. A round to resume is an open, assigned build ticket with a `question`, `answer` or `blocked` comment. Older comments carry German marks; "German marks in older comments" in `implement-spec` maps them. List them oldest first, with the mark pulled out:
  `gh api --paginate repos/bennokress/PrettyLog/issues/<n>/comments --jq '.[] | select(.body | startswith("<!-- implement-spec:")) | {id, created_at, mark: (.body | capture("^<!-- implement-spec:(?<m>[a-z]+)").m), body}'`.
  To find one mark, put it into the `startswith`, e.g. `"<!-- implement-spec:blocked"`, and once more with the older German mark. The latest comment of a mark counts.
- **Parent of a build ticket**: `gh api repos/bennokress/PrettyLog/issues/<n>/parent --jq '{number, labels: [.labels[].name]}'`. It is the ticket's spec when the labels hold `wayfinder:spec`.
- **Open specs of a map**: `gh api --paginate repos/bennokress/PrettyLog/issues/<map>/sub_issues --jq '.[] | select(.state == "open") | select(any(.labels[]; .name == "wayfinder:spec")) | "\(.number) \(.title)"'`.
