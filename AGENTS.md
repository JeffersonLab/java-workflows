# Agent guidelines

Instructions for AI coding agents working in this repository. See [README.md](README.md)
for usage and setup. This project provides reusable GitHub Actions workflows; the Java
library is a small demo used to exercise them.

Based on the [coding-agents starter](https://code.jlab.org/acc/iac/docs/coding-agents/-/blob/main/agent-instructions/AGENTS.md).
Keep project-specific instructions outside the shared rules markers so that block can be
updated independently.

## Development

- Use JDK 21, matching the reusable workflows' default, and the checked-in Gradle wrapper
  (`./gradlew`, currently Gradle 9.0.0). The demo compiles for Java 8; preserve that target.
  The first build needs network access to download Gradle and Maven dependencies.
- On every change, run `git diff --check`. For documentation, also check links and changed
  commands against the repository. There is no dedicated documentation checker.
- Before opening a PR, run `./gradlew build`, matching `unit-ci.yaml`. There are currently
  no test sources, so a successful build does not demonstrate unit-test coverage. Add tests
  under `src/test/java` when warranted; the build configures JUnit 4.
- For Java demo changes, also run `./gradlew hello` (expected output: `Hello World`). For
  Javadoc changes, run `./gradlew javadoc`; output is in `build/docs/javadoc`.
- Reusable workflows are in `.github/workflows/`; `ci.yaml` and `cd.yaml` are example callers
  used by this repository. CI calls `unit-ci.yaml@v2`, not the local edited workflow. For
  workflow changes, validate YAML and expressions with `actionlint` when available, inspect
  affected inputs, outputs, secrets and permissions, and explain any behavior not exercised
  by the PR checks. A Gradle build alone does not validate workflow orchestration.
- For release-note extraction changes, install `tests/requirements.txt` in a virtual
  environment and run `python -m unittest discover -s tests -v`. These tests exercise the
  Python embedded in the workflow with synthetic PRs and mocked HTTP responses.
- Local build, demo and documentation checks need no services, ports, databases or publishing
  credentials. The optional devcontainer has a fixed `container_name: dev`; inspect existing
  containers before using it in a shared VM.

<!-- BEGIN coding-agents shared rules 9.0.0 (generated: edit in acc/iac/docs/coding-agents) -->

## Shared rules

These rules are the same in every project that uses them. Where this file's other sections say
otherwise, follow those. On GitHub, "merge request" means "pull request", and "pipeline" means
the pull request's required checks.

### Checking your work

- Run the Development section's checks before you call a change done, fix what fails, and
  report what you ran and what it returned.
- Verify each change in proportion to its behavior and regression risk: add or update tests
  where the risk warrants it; meaningful existing coverage can suffice. For a bug fix, show the
  regression test failing without the fix and passing with it when practical, or explain why
  not. For documentation or formatting, check links, examples or formatting. Never skip or
  weaken a check merely to make it pass.
- Where tests are thin, characterization tests can record a baseline: existing behavior, not
  necessarily correct behavior. Put them in a test-only merge request when risk or review needs
  warrant it.
- Never use production data, and never commit secrets.

### Task authorization

- Use the request and authorization already given in the session; do not ask again for an
  authorized action. "Look around and suggest improvements" means investigate, run local
  checks and report, not implement or publish. "Fix this bug" authorizes the local changes and
  verification needed to finish it; ask before a material expansion of scope.
- Commit and push only when asked. "Create a merge request for issue #14" also authorizes
  implementing, verifying, committing, pushing the branch and opening the merge request, and a
  request to address its review authorizes the follow-up commits and pushes.
- A requested review authorizes checks and posting findings as comments; commit and push fixes
  only when asked.
- Releases, deployments, production data changes and settings changes in external systems need
  authorization for the action and the target environment; a request to implement a change or
  open a merge request does not give it. Never approve, merge, or enable auto-merge.
- Ask only when a consequential ambiguity remains; continue independent work meanwhile.

### Commits

- Commit as the agent's bot, never as a person: the repository-local `user.name` and
  `user.email` (never `--global`) must be the bot's whose token you push with, so the Git host
  links the commits to it and a squash commit shows the same name. In an agent VM the clone
  helpers set them; on GitLab, `glab api user` shows the bot's `name` and `username`, and its
  address is `<username>@noreply.<host>`.
- Imperative summary line, then a body explaining what changed and why. Name the issue the
  change is for: `Fixes #<issue>`, or `Part of #<issue>` if some of it stays open; work you were
  asked to do needs no issue.
- A closing verb (such as fix, close, resolve or implement, in any form) before an issue
  reference closes that issue when the merge request merges or the commit reaches the default
  branch, wherever it appears in a commit message or a merge request's description. Name the
  issues a change closes only on their own `Fixes #<issue>` line, and mention any other without
  such a verb before it: `the race in #6`, not `would fix #6`. After a merge, check that only the
  intended issues closed, and reopen any other, saying why. An agent VM's commit hook and `glab`
  wrapper warn about a closing verb elsewhere.
- Trailers come last, in one paragraph with no blank line among them, since git reads trailers
  only from the last paragraph: the release trailers this file asks for, if any (such as
  `Changelog:`), then attribution. Every agent-written commit, including follow-ups and a
  reviewer's, names the agent and model in a trailer: keep the one your tool adds (such as
  `Co-Authored-By`), or add `Assisted-by: <agent>:<model>`. An agent VM's commit hook refuses a
  message that breaks either rule; elsewhere, check with
  `git log -1 --format=%B | git interpret-trailers --parse`.
- The squash commit message template uses the first commit's message: write it for `main`, put
  release trailers on it only, and keep it current for the whole change, adding any distinct
  agent/model attribution from later commits. Later commits omit release trailers but keep
  attribution.

### Branches and merge requests

- Start each task on a new branch from an up-to-date `main`, in your own clone or worktree, and
  target `main`. To build on a merge request still in review, branch from its branch, target it,
  and say so in the description; once it merges, check that yours now targets `main` (GitHub
  retargets it only if the merged branch was deleted).
- Label every merge request `source::ai`, make the person who reviews it both reviewer and
  assignee (ask for their username if you don't know it), set the active milestone where the
  project uses one, and delete the source branch on merge. An agent VM's `glab` wrapper adds
  these when you leave them out.
- Describe what changed, any deployment steps, and the checks you ran and could not run, in the
  project's merge request template where it has one. Add a short Decisions part: what the person
  questioned or changed during the session, which alternatives were dropped and why, and any
  second opinion that changed something.
- End every agent-prepared merge request, pull request or issue description with a plain-text
  `Prepared-by: <vendor> <agent>:<model identifier>` footer, such as
  `Prepared-by: OpenAI Codex:GPT-6`: the specific model identifier when known, otherwise the
  known model family, and `unavailable` only when neither is known; never guess. Preserve
  existing credits, including a tool's equivalent footer; on a substantive update, add yours if
  that vendor, agent and model are not credited yet; routine edits need none. Keep all
  attribution at the end, and in a release merge request under its own heading after "Release
  notes".
- Start every comment you post on an issue or merge request, replies and review threads
  included, with a role line: your role in the session (planner, builder, reviewer, or the one
  the person gave you) in bold, then the vendor, agent and model as in the `Prepared-by` footer,
  such as `**Builder** · OpenAI Codex:GPT-6`. Every session on a project posts as the same bot,
  so this line is what tells them apart.
- After pushing, wait for your last commit's pipeline to finish before reporting the merge
  request ready: read a failed job's log and fix the cause, never skip or weaken a check, and
  report how it ended with its link, saying if it failed for a reason outside your change. On
  GitLab, `glab mr view <number> -F json | jq .head_pipeline` shows it; until its `sha` is the
  commit you pushed, your push's pipeline has not started.
- Before pushing to a merge request's branch, check that it is still open: commits pushed after
  it merged never reach `main`.
- For another GitLab project's issue or merge request, write `project#123` or `project!456` with
  no space when it resolves from the current context, otherwise the full namespace path or URL,
  and check the rendered link; `project #123` links the bare number to the current project.

### Issues

- For something outside your task (another project, code another agent is working on, a change
  that needs a decision), don't fix it in passing: offer to open an issue with what you found,
  the evidence and a suggested fix. File issues as the bot, labeled `source::ai` and assigned to
  the person you work with, with the project's labels for its kind where it has them: one
  `type::` label and, for a bug, one `bug-origin::` label (on GitLab,
  `glab api 'projects/:id/labels?include_ancestor_groups=true'` lists them); `effort::` only as
  an estimate, and `priority::` left to the person.
- When asked to plan work for other agents: check claims before filing, list the draft issues
  before filing them, make each self-contained with "Done when" and what not to do, say which can
  start now and which are blocked or share files.

### Security fixes

- Tell the person about a suspected vulnerability in the session, and keep how to attack it out
  of anything people outside the project can read (issues, merge requests, commit messages,
  comments) until they say the fix is deployed. Record it where this file's project rules say. If
  they name no record, file a confidential issue in the project on GitLab; ask on GitHub, or
  where issues are turned off. A missing defense anyone can see from outside, or a dependency's
  published advisory, is ordinary work.
- When asked to fix one in a public repository, make and verify the fix in your worktree and
  stop: the request does not authorize pushing. Push when the person says they are ready to
  release and deploy it.
- Until it is deployed, the commit message, merge request and changelog entry say what the code
  does now, not what the flaw allowed: use the ordinary changelog type, and cite the private
  record by number only. Add the details to the release notes afterwards, when asked.

### Review

- When asked to address a review, reply in each thread with what you changed, and push content
  fixes as new commits; the reviewer resolves the threads. Only the author may reword the first
  commit's message, for its description, release metadata or attribution, following the Git
  workflow guide's "Responding to review": save the remote tip, keep the base, patches and
  order, check `git range-diff` and an empty `git diff`, push with an explicit
  `--force-with-lease`, and report the old and new tips.
- When asked to review a merge request, comment by default, one thread per finding; commit and
  push fixes only when asked, coordinating with the author if they are still working on the
  branch. Add one commit per recommendation on top of the author's, never rewriting theirs, with
  your attribution and no release trailers, then post one comment listing each commit, what you
  tested, that the author must pull, and any first-message update needed. Never approve, merge,
  or resolve threads.
- When the person corrects you on something any agent here should know, propose adding it to
  this file's project rules, or better a check that catches it. Keep one developer's
  preferences out of it.

<!-- END coding-agents shared rules -->

## Project rules

- Changelog eligibility/types and Breaking trailers: unused. Releases use GitHub's generated
  release notes, not commit-trailer changelogs.
- Milestones: unused.
- Queue: the period's GitHub organization project. A scheduled job adds issues labeled
  `source::ai`, and pull requests with that label and no linked issue. Label what you open;
  don't ask the person to add it.
- Issue status: unused.
- Preserve compatibility of reusable workflow inputs, defaults, outputs, required secrets
  and permissions within a major version. Describe consumer migration steps for incompatible
  changes in the PR. Keep the README's usage examples consistent with workflow changes.
- Release trigger: a change to `VERSION` on `main` runs `cd.yaml`, which calls the published
  `gh-release.yaml@v2` and then `gh-pages-publish.yaml@v2`. It builds the demo, creates a
  `v<VERSION>` GitHub release with generated notes, and publishes versioned Javadoc to the
  `gh-pages` branch. Release-only change: `VERSION` only.
- Release notes: put highlights and manual upgrade steps under `## Release notes` in the
  release PR description; end the section with another level-one or level-two heading
  before checks or attribution. See README.md for the extraction and permission rules.
  Until this feature is released and the caller uses it, the maintainer still copies notes.
  Versions: major for incompatible workflow
  changes, minor for compatible features, patch for compatible fixes, as described in
  [Workflow Updates](README.md#workflow-updates).
- Change `VERSION`, create release tags or move a major-version tag (such as `v2`) only when
  explicitly asked to release. Moving a major tag affects consuming repositories; target only
  the authorized tag, never a blanket force-push of all tags.
- `maven-publish.yaml` publishes signed artifacts to Maven Central. Despite its name,
  `test-maven.yaml` invokes that publishing workflow with inherited secrets; it is not a local
  or dry-run test. Run publishing workflows or `./gradlew publishToMavenCentral` only with
  explicit authorization to publish to that destination.
