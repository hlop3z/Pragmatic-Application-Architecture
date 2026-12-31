# Pragmatic Application Architecture

Rules for structuring an application and testing its security, in any language or
framework.

- **[ARCHITECTURE.md](ARCHITECTURE.md):** where code goes, and why
- **[SECURITY-GUIDE.md](SECURITY-GUIDE.md):** security-testing practices and tools

| When you're… | Go to |
| --- | --- |
| deciding where code goes | [Cheat sheet](ARCHITECTURE.md#cheat-sheet) |
| checking what a rule says, and when to break it | [Rulebook](ARCHITECTURE.md#rulebook) |
| weighing a trade-off | [Reference](ARCHITECTURE.md#reference) |
| deciding where one module ends | [Finding a module's boundary](ARCHITECTURE.md#finding-a-modules-boundary) |
| dividing modules between teams | [Modules and teams](ARCHITECTURE.md#modules-and-teams) |
| starting from an existing codebase | [Adopting this](ARCHITECTURE.md#adopting-this-in-an-existing-codebase) |
| reviewing a change | [Review checklist](ARCHITECTURE.md#review-checklist) |
| planning security tests | [Order of work](SECURITY-GUIDE.md#order-of-work) |
| choosing a security tool | [Toolbox](SECURITY-GUIDE.md#toolbox) |

## Use it in your project

1. Copy `ARCHITECTURE.md` into your repo, or link to it. Add `SECURITY-GUIDE.md` if you
   want the security practices too.
2. Tell your team and your AI tools about it, for example in `CONTRIBUTING.md`,
   `AGENTS.md` or `CLAUDE.md`:

   ```markdown
   Follow ARCHITECTURE.md. Cite rule IDs in reviews. If you break a **Must** rule,
   say why in a comment or the pull request. When you report a violation, give the file
   and line. Report the checks you ran and their real results. Don't restructure code
   beyond the task without asking.
   ```

3. In an existing codebase, apply it to the code you're already changing. Don't start
   with a rewrite. [Adopting this](ARCHITECTURE.md#adopting-this-in-an-existing-codebase)
   gives the steps.

## Change a rule

Architecture rules (`PAA`) live only in `ARCHITECTURE.md`, and security rules (`SEC`) only
in `SECURITY-GUIDE.md`. Each one needs a level, a reason, an
exception and a check, plus a line in the cheat sheet. Never renumber or reuse an ID.

## License

[MIT](LICENSE)
