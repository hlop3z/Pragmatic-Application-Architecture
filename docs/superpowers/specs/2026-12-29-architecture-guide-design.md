# Design: Pragmatic Application Architecture

Status: approved as docs only (2026-12-29)

Items marked *(proposed)* are the writer's calls, not decisions the owner made.

## Intent

One file, `ARCHITECTURE.md`, holds every rule for structuring an application, in
any language. It works as a cheat sheet, a strict rulebook and a reference guide.
Everything else in the repo explains, demonstrates or checks that file.

It draws on [HackSoft's Django Styleguide](https://github.com/HackSoftware/Django-Styleguide)
(where logic goes inside an app) and Dan Palmer's talks on Django codebases with
hundreds of apps (how to divide the apps), with the Django removed.

**Reader** *(proposed)*: a developer or AI agent deciding where code goes, or
reviewing someone else's code.

## Goals

- Answer "where does this code go?" from the cheat sheet alone.
- Let a reviewer cite a rule by ID, such as `PAA-07`.
- Give each rule a reason, an exception and a way to check it.
- Illustrate rules with short pseudocode, only where it helps.

## Non-goals

- Example apps, a check script, CI or a documentation site. They can be added later without restructuring.
- A framework, library, project template or linter for other people's code.

## It has failed if

- A rule exists anywhere other than `ARCHITECTURE.md`.
- A rule only makes sense in one language or framework.
- The guide pushes small apps into layers they don't need.

## Approaches

| Approach | Trade-off | Decision |
| --- | --- | --- |
| A. The file alone | Quickest, can't drift; nothing proves the rules work | **Chosen by the owner** |
| B. The file plus tested examples | Proves the rules; three codebases to maintain | Chosen first, then dropped: the rules are the product, and the examples would be most of the work |
| C. B plus a Docusaurus site | Easier to browse; more upkeep and a second place to read rules | Deferred |

## Repository

```text
README.md            what this is, how to adopt it
ARCHITECTURE.md      the only place rules live
LICENSE              unchanged
docs/superpowers/    this design document
```

`DRAFT.md` is committed, then deleted once its content has moved, so it stays in the
history.

## ARCHITECTURE.md

Sections, in order:

1. **Principle:** "Architecture exists to manage complexity, not to demonstrate
   architectural sophistication."
2. **Cheat sheet:** a "where does this code go?" table, then every rule in one line.
3. **Rulebook:** the rules, in the format below.
4. **Reference:** the reasoning that spans several rules: boundaries, splitting
   modules, reads and writes, validation, errors, testing.
5. **Anti-patterns**
6. **Review checklist:** questions that each point to a rule ID.
7. **Sources**

### Rule format

```markdown
### PAA-13: A write operation owns its transaction

**Must.** One sentence stating the rule.

- **Why:** the problem it prevents.
- **Exception:** when to break it, or "None."
- **Check:** what a reviewer looks for.
```

**Must** means breaking the rule needs a written reason. **Should** means it is the
default and judgment applies. IDs are never reused or renumbered; a withdrawn rule
keeps its heading, marked "Withdrawn".

### Vocabulary *(proposed)*

| Term | Meaning | HackSoft's term |
| --- | --- | --- |
| Module | the code for one business capability | app |
| Operation | a named action that changes state | service |
| Query | a named read | selector |
| Entry point | HTTP, CLI, worker or schedule code that calls operations | API / view |
| Adapter | code that talks to an external system | none |

### Rules *(proposed)*

| ID | Rule | Level |
| --- | --- | --- |
| **Modules** | | |
| PAA-01 | Organize code by business capability, not technical type | Must |
| PAA-02 | Split modules early, inside one codebase | Should |
| PAA-03 | Use another module only through its public interface | Must |
| PAA-04 | Dependencies between modules have no cycles | Must |
| PAA-05 | Shared code contains no business rules | Must |
| **Behavior** | | |
| PAA-06 | Business behavior doesn't know how it was called | Must |
| PAA-07 | Every operation has one named entry in the code | Must |
| PAA-08 | A rule lives with the concept that owns it; a workflow across concepts is an operation | Must |
| PAA-09 | Side effects are visible in the operation that causes them | Must |
| **Data** | | |
| PAA-10 | Reads and writes are separate and look different | Should |
| PAA-11 | A complex or reused query has one owner and a known cost | Should |
| PAA-12 | The database enforces critical invariants too | Must |
| PAA-13 | A write operation owns its transaction | Must |
| **Edges** | | |
| PAA-14 | External systems sit behind an interface the app defines | Must |
| PAA-15 | Dependencies are passed in, including time and identity | Should |
| PAA-16 | Each boundary validates its own concern: input, permission, business rule, storage | Must |
| PAA-17 | Errors have a kind; entry points translate them | Must |
| PAA-23 | Configuration is read in one place and checked at startup | Must |
| **Restraint** | | |
| PAA-18 | A layer or abstraction exists only when it solves a present problem | Must |
| PAA-19 | Reuse through composition before inheritance | Should |
| PAA-20 | Use the framework's features when they keep behavior clear | Should |
| PAA-21 | Stay with one deployable until there is a proven need to split it | Should |
| PAA-22 | Test behavior at the lowest boundary that can prove it | Should |

These cover all 17 rules in the draft. Three points needed settling:

- **PAA-02 and PAA-18 pull in different directions.** Splitting modules is cheap to
  undo; layers and services are not. So divide modules early and add layers late.
  Palmer's 2017 slides say "Divide now. It's easier to merge than to separate."
- **PAA-04 is stricter than Palmer,** whose 2017 slides call circular imports "Not
  much of a problem in practice". Go rejects import cycles, so a language-neutral
  guide can't allow them.
- **PAA-14 and PAA-18 can conflict.** The interface can be as small as one function
  type. It doesn't require a class hierarchy.

## Running example

A small shop with modules `orders`, `inventory` and `payments`, used in the snippets.
Snippets are Python-like pseudocode, labeled as such.

## Sources

- Quote only what has been read. The Palmer quotes come from his
  [2017 slides](https://speakerdeck.com/danpalmer/scaling-django-codebases).
- List the [2021 talk](https://2021.djangocon.us/talks/scaling-django-to-500-apps/) as
  an inspiration, and attribute no specific advice to it until someone has worked
  from the video or a transcript.
- Read the Hacker News thread before citing it; the draft only summarizes it.
- Remove the draft's tracking parameters, favicon images and book-cover links.

## Left to the builder

Exact wording and the reference section's length.
