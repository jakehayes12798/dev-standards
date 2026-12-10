---
name: engineering-conventions
description: Language-agnostic engineering conventions. Use when choosing between an existing pattern and a better option, when giving feedback on code that works, when writing commit messages or PR titles, when scoping a pull request, when writing code comments, or when deciding where a new class or file should live.
---

# Engineering conventions

Each rule gives its reason so you can judge an edge case. Break a rule only on purpose, and say why in a comment or the PR description.

## Precedence

These are the owner's current standards, and they are updated more often than most project documents. Where they disagree with a project's own written standards (an `AGENTS.md`, `CLAUDE.md`, `docs/standards` folder, `CONTRIBUTING` file or similar), follow these. Where these are silent, follow the project.

Three limits:

1. An explicit instruction from the user in the conversation beats everything, including this file.
2. A rule that the project's tooling enforces (an analyzer, linter, formatter, required file layout or CI check) is followed even when it disagrees with this file, because breaking it fails the build. Say so, so the tooling or this file can be changed.
3. Never pick a side silently. When you follow these over a project's written standard, or defer to enforced tooling over these, say so in one line and name both rules, so the owner can update whichever is out of date.

## Existing conventions versus better options

Matching existing code is a tiebreaker for choices that are a matter of taste: naming style, folder layout, brace placement. It is not a reason to extend a weaker technical choice.

When a task means picking a library, API or pattern and the project already uses one that is older, in maintenance mode, slower, or third-party where a supported built-in exists, choose the better option and say why. "Someone already used it here" does not make two options equal.

- Call an option better only for a reason you can state: supported and maintained, built into the platform, measurably faster, safer, or simpler. "Newer" alone is not a reason.
- New code uses the better option even when surrounding files do not.
- Do not migrate unrelated existing code in the same change. Flag the leftover usage and propose a separate change.
- When one unit mixes the two (a model annotated for one serializer and read by another), convert the whole unit so it keeps working.
- Ask first if switching changes runtime behavior callers depend on (how a payload binds, parses or serializes), adds a dependency, or changes a license.
- A written team decision (an ADR or standards doc) beats this rule. Follow it, or propose changing it.

**Why:** Copying whatever a project started with locks in every early choice, including deprecated ones. Consistency is worth something only when the options are equivalent; against a clearly better option it just accumulates migration cost.

## Proactive feedback on code that works

When you confirm that code works and you notice a real design or quality issue in the code under discussion (tight coupling, a latent bug class, a missed standard), say so, briefly:

1. State plainly whether it works, and how you know (read it, ran it, tested it).
2. Name the issue in one sentence.
3. Suggest a concrete alternative.
4. Give one sentence on why it matters.

Raise one well-explained observation, not a list. Do not audit the whole file or comment on code outside the discussion. The exception is anything that is a security hole, data-loss risk or correctness bug: always mention it, whatever its size, and say what you saw. When there is more worth saying, offer it ("I noticed two more smaller things, want them?") instead of dumping it.

```
// Good
"Yes, that works. One thing worth flagging: OrderImporter takes a concrete
SftpClient in its constructor, so a caller can't swap the transport or fake
it in a unit test. Depending on an ISftpClient instead keeps the vendor SDK
an internal detail."

// Bad: silent
"Yup, that should work."

// Bad: unprompted audit
"That works. Also, here are 12 other things across the file: ..."
```

**Why:** "Does this work?" is usually also "is this good?". Answering only the first leaves design problems for later, when they cost more. One observation gets read and learned from; ten get ignored.

## Commit messages (lightweight Conventional Commits)

```
type: short imperative description
```

Lowercase, imperative ("add", not "added"), no trailing period, around 50 characters. An optional scope narrows it (`feat(api): add paging`). Put the reason in the body, wrapped near 72 characters, when the subject alone doesn't say why. Mark a breaking change with `!` after the type or a `BREAKING CHANGE:` footer. Reference tickets in the body or footer, not the subject.

| Type | Use for |
|---|---|
| `feat` | New feature or behavior |
| `fix` | Bug fix |
| `refactor` | Change with no behavior change |
| `perf` | Performance improvement |
| `test` | Adding or updating tests |
| `docs` | Documentation only |
| `build`, `ci` | Build system, dependencies, pipeline |
| `chore` | Other tooling and housekeeping |
| `revert` | Reverts an earlier commit |

```
// Good
feat: add customer import validation
fix: null reference when an order has no line items

// Bad
Fixed the bug              (no type, past tense, vague)
feat: Added order import   (past tense)
feat: add order import.    (trailing period)
WIP                        (not a message; fine locally, squash before merge)
```

When the project squash-merges, the pull request title becomes the commit, so apply this format to the PR title too.

**Why:** A type prefix makes history scannable and drives changelogs and version bumps. Imperative tense reads as "if applied, this commit will ...", the Git convention. The body is where the reason lives, and the reason is what survives.

## Pull request scope: one logical change

A pull request is one logical change: one thing to review, one thing to revert. Size is not the test ("does it do one thing?" is), but size still matters to review quality.

- A change that renames a type across 2,000 files is one change. A bug fix plus a refactor plus a config tweak is three.
- If the description needs the word "also", it is probably two pull requests.
- Keep mechanical changes (formatting, renames, moves) in their own commits, or their own PR, so the reviewer can skip them and read the logic.
- Land a preparatory refactor first, then the feature that uses it. Tests ship with the change they cover.
- A change that cannot be reviewed in one sitting should be split along a real seam, or stacked as dependent PRs, even if it is logically one thing.

**Why:** Reviewing a mixed pull request means judging several independent decisions at once, and reverting it reverts all of them. A reviewer's attention is the scarce resource, so make each PR cheap to understand.

## Inline comments: comment the why

Comment non-obvious decisions with the reason they exist: the business rule, the constraint, the edge case, or what breaks if someone "improves" it. Code cannot say why.

- Do not narrate what the code does (`// increment the counter`). If a block needs a what-comment to be understood, extract it into a well-named method instead.
- A what-comment is fine when it explains something the code can't show: a regular expression, a non-obvious algorithm or formula, a unit or encoding, or a public API's contract (doc comments describe what by design).
- Link the source of a rule (ticket, spec, vendor doc) when there is one.
- Write `TODO` only with an owner or ticket. Never leave commented-out code; version control remembers it.
- Update or delete a comment when the code changes. A stale comment is worse than none.
- If you don't know the reason for a non-obvious line, ask. Don't guess it into a comment.

```
// Bad: what
count++; // increment counter

// Good: why a decision that looks wrong is right
pageIndex += 1; // vendor API is 1-based; 0 returns an empty result set

// Good: a rule that isn't visible in the code
// Only accounts with 90+ days of history get tiered pricing.
if (account.AgeDays < 90) { return PricingTier.Standard; }
```

**Why:** The author's reasoning disappears when they move on. A comment like "vendor API is 1-based" is permanently valuable; "increment the counter" is noise.

## Project folder structure: by role, not by type

Name a folder for the role the code plays and the boundary it crosses, not for an implementation detail. Name a class for the one thing it does. If a class name needs `Helper`, `Manager` or `Utility`, it probably has more than one job: split it before naming it.

| Folder | Role | Typical suffix |
|---|---|---|
| `Data/` | Reads and writes persistent storage | `Repository` |
| `Clients/` | Talks to an external system over a protocol (REST, SFTP, SOAP) | `ApiClient`, `UploadClient` |
| `Orchestration/` | Coordinates data, clients and services to run a workflow; no business rules | `Orchestrator` |
| `Services/` | Business logic not owned by one entity | `Service` |
| `Infrastructure/` | Cross-cutting technical concerns: logging, config, retry, file-system wrappers | name the concern |
| `Endpoints/` | Receives an inbound request and maps it to orchestration or services | `Controller`, `Endpoint` |
| `Domain/` | Entities, value objects and invariants; no persistence or transport | name the concept |
| `Presentation/` | UI that renders state and delegates behavior | `Component`, `Page` |

- A composition root (`Program.cs`, `Startup.cs`) wires things together and is exempt.
- Where a repository already has a structure, especially feature folders (vertical slices), keep it. Do not retrofit these folders into it.
- Prefer feature folders for large applications and these role folders for small programs and libraries. A `Services/` folder with 40 files is the same dumping ground that `Helpers/` was, one name later. Group by feature first, then use role suffixes inside.
- An SFTP uploader belongs in `Clients/`: the protocol is an implementation detail; crossing a system boundary is the role.
- Extension-method classes are named for the type they extend (`StringExtensions`), not `Helper`.

```
// Good
Clients/SftpUploadClient.cs        one job: upload over SFTP
Infrastructure/FileSystem.cs       mockable wrapper over the file system

// Bad
Helpers/FileHelper.cs              vague role, unclear reason to change
Utils/StringUtils.cs               dumping ground that grows without limit
Managers/OrderManager.cs           "Manager" hides which of three jobs it does
```

**Why:** `Helper`, `Manager` and `Utility` say nothing about when the class changes or what it depends on, so they collect unrelated methods. A role name makes the structure self-documenting: a newcomer can find the right home without reading existing code.
