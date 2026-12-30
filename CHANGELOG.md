# Changelog

All notable changes to this plugin are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
While pre-1.0, `minor` (`0.X.0`) covers new skills, features, and breaking changes;
`patch` (`0.0.X`) covers fixes and docs.

## [0.11.1] - 2026-12-30

### Changed

- `review-pr` lists test gaps in their own section, so you can skip them the way
  you can skip edge cases.
- `review-pr` uses Opus for the checks where a missed bug costs the most: whether
  the PR solves the problem, correctness, and security.
- `research` scans with Haiku by default, and Sonnet where the reading takes
  judgment.
- `autopilot` no longer suggests an outdated Codex model.

## [0.11.0] - 2026-11-25

### Changed

- `review-pr` judges a PR against the problem it links to (an issue or ticket),
  and asks you for the problem when nothing is linked, instead of trusting the
  PR's own description.
- Orientation flags the mechanical changes you can skip and lists the author's
  real decisions, so you can weigh in before the review runs.
- Only blocking comments are labeled now. Edge cases come back as a separate
  batch you pick from, and questions the code could answer never reach you.
- Each comment opens with one plain line for people, with a collapsed
  "For agents" section underneath holding the details.
- Everything that needs you arrives in one report after the review finishes.

## [0.10.3] - 2026-11-14

### Changed

- `visual-qa` copies each run's demo video and screenshots into a dated folder
  under `~/Documents/__recordings__/`, so they're easy to find and share.
- `pr-watch` points at that folder when it shows the visual QA result.

## [0.10.2] - 2026-11-11

### Added

- `visual-qa` scenarios can add a `record` step that films the page as it moves
  (a loader finishing, a preview appearing) instead of showing it as one still.

## [0.10.1] - 2026-11-10

### Changed

- `visual-qa` draws its demo video from screenshots instead of filming a hidden
  browser: a visible cursor, a pulse on each click, smooth fades and scrolling,
  a window frame, and sharp text.
- Scenarios can add captions and a `scroll` step to the demo.
- `render-demo` redraws a run's demo with a new look or pacing without visiting
  the site again.
- `visual-qa` now needs ffmpeg, and `setup --check` says so.

## [0.10.0] - 2026-11-10

### Added

- `visual-qa` screenshots a PR's deploy preview next to production, gets real
  breakage fixed, and records a short demo. When the preview needs a signed-in
  user, a dedicated test account signs in only after a safety check passes on
  the PR's latest commit.
- Unit tests run in CI on every PR.

### Changed

- `pr-watch` tells you when a deploy preview goes live, and runs `visual-qa`
  before your gut-check.
- `pr-watch` fetches only the comments an event names, and `autopilot-iterate`
  works only from the comments you answered about.

## [0.9.1] - 2026-11-08

### Changed

- `preflight` starts from your `grill-me` log when one exists, and suggests
  running `grill-me` first when what to build is still open.
- `preflight` draws the plan as a map in chat before you sign off: steps,
  parallel tracks, decisions, and unknowns, each with its check. Say "go
  deeper" on any step to split it.
- `preflight` won't hand off with an open decision or unknown, and the spec
  records rejected options so the build doesn't drift back into them.

## [0.9.0] - 2026-11-02

### Added

- `pr-watch` stays with your open PRs until they merge or close. It fixes
  failing CI and CodeRabbit comments before you look, asks you about everything
  else in a dialog, and tells you when a PR is ready for you to merge.

### Changed

- `autopilot` always opens a draft PR and hands it to `pr-watch` instead of
  stopping.
- `autopilot` ends every run with a table of which model each subagent ran on.
- `grill-me` loads when you ask for it in words, and writes the session log
  itself.
- The plugin is down to 14 skills. The 20 web-dev skills are gone, since
  Netlify's official skills cover the platform, and so are `paper-trail`,
  `decision-log`, and `operating-principles`.

## [0.8.0] - 2026-10-22

### Added

- `review-pr` works on your own PRs. When you're the author, or you run
  `/review-pr mine`, it skips the plain-language explainer, runs the same
  review, and prints the findings in the session instead of drafting anything on
  GitHub.

### Changed

- `review-pr` labels every comment `[fix]`, `[consider]`, or `[nit]` — must,
  should, could. `[blocking]` is now `[fix]`, and `[follow-up]` is gone.
- `review-pr` hands you a numbered list of every finding, most important first,
  and you pick which ones get posted. Considers and nits no longer collapse into
  a count.

## [0.7.2] - 2026-10-03

### Fixed

- `review-pr` no longer re-runs the test suite in every review pass. It pulls
  the PR's CI results once, hands them to each pass as a file, and tells both
  the Codex and Claude reviewers not to run tests, builds, installs, or scripts.

## [0.7.1] - 2026-09-16

### Changed

- `open-pr` bodies now lead with a plain-language paragraph — the problem, then
  what the PR does about it — written so someone who has never opened the repo
  can follow it. The technical bullets stay below, and a new "How it was
  verified" section says what was actually checked.
- `open-pr` never signs the PR: no attribution, no session link, no mention of a
  model. Set `attribution.pr` to an empty string in settings to stop the harness
  appending one.
- `review-pr` now reviews from two independent sides at once — Claude subagents
  taking one angle each, and read-only Codex passes on three of the same angles
  — and judges the disagreement between them rather than trusting either. Its
  orientation step hands the reading to a cheaper subagent and retells it
  plainly.

### Added

- `skills/review-pr/scripts/codex-review.mjs` — a read-only Codex review pass
  per angle (claims, correctness, security), runnable as one allowlistable
  command.

## [0.7.0] - 2026-09-11

### Added

- `/dumb-it-down` skill — redoes the last answer in plain, literal terms at the
  same length, for when it assumed background you don't have. It also triggers
  on "simplify" about an explanation, and stays at that level for the rest of
  the session.

### Changed

- The Concise output style assumes you don't remember how the system works: it
  says what a thing does before naming its parts, and says the concrete thing
  instead of a stand-in word like "floor." The reminder hook carries the same
  rules.

## [0.6.6] - 2026-09-09

### Changed

- `review-pr` now writes its GitHub inline comments with lowercase bracketed severity tags — `[blocking]`, `[follow-up]`, `[consider]`, `[nit]` — running straight into the sentence, the way someone leaving review comments all day actually types them. The terminal report keeps the bold labels.
- Review comments ban bold entirely, since rendered emphasis is the clearest tell that a comment was generated rather than typed. Backticks on identifiers are still fine.

## [0.6.5] - 2026-09-06

### Changed

- `preflight` now fetches and fast-forwards the default branch before cutting the issue branch, so an unattended run isn't built on a stale base. It skips only for a stated reason — a project convention that bases branches elsewhere, a dirty tree, or a fast-forward that isn't clean.
- `autopilot` refreshes the base the same way before it starts, and fast-forwards an existing work branch that has fallen behind. If that isn't a clean fast-forward it records "stale base" and carries on, rather than attempting a merge with nobody there to resolve it.

## [0.6.4] - 2026-08-28

### Changed

- `/release` now pushes and cuts the GitHub release on its own instead of stopping to confirm — the skill is user-invocable only, so invoking it is the authorization. Pass `--no-publish` to stop at the local commit and tag.
- The guardrails are unchanged: releasing off `main`, a dirty tree, or manifest drift still stop and ask, since those are questions about what gets released rather than whether to ship it.

## [0.6.3] - 2026-08-28

### Added

- `autopilot` gains a third audit lens, `spec`, which walks the settled spec requirement by requirement and reports what is missing or half-built. It requires `--spec <path>` and errors without one, so it can never quietly degrade into a generic review.

### Changed

- The `simplicity` lens now owns comments too, flagging narration, dated stories, and ticket references a future reader can't resolve — while naming the comments it must protect, like constraints the code can't show and "do not simplify this back" warnings.
- `autopilot`'s Phase 5 spells out the division of labor between the spec lens and the completeness gate: the lens reads the code and reports what it judges missing, the gate runs the done-signal and measures. Both feed triage, and neither substitutes for the other.
- `autopilot-iterate` re-audits with the same three lenses, run selectively against whatever the review feedback actually touched rather than all three by reflex.

## [0.6.2] - 2026-08-26

### Changed

- `review-pr` treats the review body as the leftovers rather than a summary — it carries only what has no line to attach to, so findings aren't read twice.
- Every body sentence now faces one test: could this have been an inline comment? If yes it goes inline and never appears up top. Most bodies should be a single line.
- Loading the author's voice profile moves to the first thing step 3 does, aimed at the terse end of that voice — a review comment reads closer to chat than to a blog post.
- The skill carries a worked before-and-after of a real review body, since the rules alone weren't holding the register.
- The recommended-verdict line is gone for good, along with any lean or comment tally. The verdict is the button the human presses.

## [0.6.1] - 2026-08-25

### Changed

- `review-pr` gives the review body its own contract — two to four sentences in the reviewer's own voice, saying what you concluded and what the author does next. It previously had none, so the body fell back to Claude's default register while the inline comments held their shape.
- The body contract names what kept leaking in: process narration, the verification trail meant for the human triaging, labeled sections, a written-out verdict, and a count of the comments.
- The verdict moves out of the review body entirely — the skill recommends a button in the terminal and lets the human press it.
- `human-readable` is now a required load before writing the review, not a suggestion at the end of the comment section.
- `release` pins the GitHub release-notes format: bullets go out unwrapped and one sentence each, via `--notes-file`. The release page re-wraps on top of Prettier's 80 columns, which shreds a pasted changelog section.

## [0.6.0] - 2026-08-25

### Added

- `/review-pr` skill — adversarial review of a pull request you didn't write, built for a reviewer who hasn't read the code and an author who was probably an agent.
- Runs in three gated steps — orient, review, draft — stopping between each so the human triages before anything reaches GitHub.
- Reads the branch locally after checkout and treats CI output as the evidence, instead of pulling files over the network or re-running the suite.
- Ends by leaving a _pending_ GitHub review whose inline comments name the problem without prescribing the fix; it never submits, pushes, or merges.

### Changed

- `README.md` and `CLAUDE.md` gain a Code Review section covering `open-pr` and `review-pr`.

## [0.5.0] - 2026-08-22

### Added

- `output-styles/` — the **Concise** output style, with an idempotent
  installer and a README. Leads with the answer, teaches in passing, then
  stops. Carries a worked exemplar of the target register, formatting rules
  (bold-lead paragraphs of two or three sentences), and a code section
  requiring every identifier to be glossed inline the first time it appears.
- `hooks/concise-reminder.sh` — a `UserPromptSubmit` hook that re-injects a few
  of the style's rules at the recency end of context, plus an installer. Left
  uninstalled by default: it is the fallback for when Claude Code's built-in
  reminder of the active style stops holding.

### Changed

- `open-pr` opens a **ready-for-review** PR by default; `--draft` becomes the
  opt-in. The old default lived in the skill's _description_, which loads into
  every session whether or not the skill is invoked — so it was quietly
  drafting PRs in sessions that never called it. Draft is now reserved for work
  that is measurably unfinished and nameable.
- `autopilot` Phase 6 inverts to match: pass nothing to `open-pr` when the
  completeness gate is clean, hand `--draft` when the run bounded out.

## [0.4.0] - 2026-07-28

### Added

- `/autopilot-iterate` skill — picks an autopilot PR back up after Sean's
  review, treating his comments as the next control signal: triage the
  feedback, fix, re-audit, and reply on the PR comment by comment.

### Changed

- Preflight and autopilot now follow an explicit control-loop structure,
  and the PR's draft/ready state is derived from the completeness gate.

## [0.3.0] - 2026-07-23

### Added

- `/human-readable` skill — writing mode for public-facing prose; loads a
  personal voice profile and applies anti-AI-tell rules where the profile
  is silent.
- `/update-voice` skill — builds or refreshes the voice profile from the
  author's actual published writing (project- or user-level file).
- `/preflight` and `autopilot` skills — interactive setup, then an unattended
  build-and-audit run (Claude developer subagent + read-only Codex auditor)
  that ends by opening a draft PR.
- `/open-pr` skill — push the branch and open a concise, human-first draft PR;
  also autopilot's closing handoff.
- `/research` skill — broad, token-heavy investigation delegated to cheaper
  focused models, synthesized by the orchestrator.
- `/roster` skill — after-the-fact table of which model each subagent ran on,
  with token and tool-call volume.

### Changed

- Autopilot's Codex audit runs as a single allowlistable command, and its
  unattended permission posture is documented.
- Preflight now ensures a backing issue and branch before handoff, and
  hardens specs against under-scoped deletions and renames.

### Fixed

- `.claude/settings.local.json` is no longer tracked.

## [0.2.0] - 2026-06-30

Baseline release. Resets versioning to the `0.x` line and reconciles the
version across both manifests (previously `plugin.json` and `marketplace.json`
disagreed). Going forward, use the `/release` skill to cut versions.

### Added

- `/release` skill — bumps the version in both manifests, updates this
  changelog, commits, and tags in one consistent step.
- `/clip` skill — copy conversation output to the system clipboard as raw Markdown.

### Changed

- Repository URLs updated from `seancdavis/claude-skills` to
  `seancdavis/agent-skills` in both manifests.

### Fixed

- `/clip` (formerly `/copy`) treats the text after the command as a description
  of _what_ to copy, rather than misreading a bare argument as a message count.
  Renamed from `/copy` to avoid collision with the built-in `/copy` command.
