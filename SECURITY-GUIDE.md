# Pragmatic Security Guide

> **A finding is real when you can repeat it. A boundary is real when you have attacked it.**

Best practices and tools for security-testing the software you build: APIs, sandboxes,
data layers, CLIs, installers and release pipelines, in any language.

- **Starting out?** Follow the [order of work](#order-of-work).
- **Picking a tool?** Use the [toolbox](#toolbox).
- **Reading code?** Use the [audit checklist](#audit-checklist).
- **Questioning a practice?** Read it in the [rulebook](#rulebook).

**Must** and **Should** mean the same as in [ARCHITECTURE.md](ARCHITECTURE.md): breaking a
Must needs a written reason, and a Should is the default.

This guide doesn't replace a professional test of a high-risk system. To report a
vulnerability in a project, look for its `SECURITY.md`; this file isn't one.

## Cheat sheet

### Where to spend the effort

1. **Fuzzing:** parsers, decoders, generators and sandbox interfaces.
2. **Tenant isolation, login and permissions:** can one customer reach another's data?
3. **Release pipeline and supply chain:** can someone change what you ship?
4. **AI and agents, last:** only if a model sits in front of the system.

This ranks effort, not dates. Pipeline and secret checks still
[run first](#order-of-work), because they take little time and a leaked key can't wait.

### What to attack

| Component | Untrusted input | Try to | Start with |
| --- | --- | --- | --- |
| Sandbox or runtime | guest code, modules, host-call arguments | escape, read host files or memory, reach the network, exhaust CPU or memory, see the previous run's data | fuzz host calls; escape tests in a disposable VM |
| Multi-tenant API | IDs, tokens, filters, uploads, webhook URLs | read or change another tenant's data, raise a role, reach internal addresses | two-tenant tests; schema fuzzing |
| Data or storage layer | queries, keys, paths, backups, serialized data | inject, skip row rules, cross tenants through caches, exports or search | tests as the app's real database role; query fuzzing |
| Code or schema generator | schemas, names, templates | get input executed in the generated code, write outside the output folder | fuzz, then compile the output |
| CLI | arguments, config files, the current folder, archives | run a planted program or config, follow a link outside the folder | fuzz file parsers; run in a hostile folder |
| Installer or updater | downloads, redirects, versions, `PATH` | install a changed or older file, write outside the target | a fake download server that serves bad files |
| CI/CD workflow | pull requests, branch names, caches, artifacts, actions | run code with secrets, poison a cache, publish a release | workflow linters; read every trigger |

### The rules

| ID | Rule | Level |
| --- | --- | --- |
| **Scope** | | |
| [SEC-01](#sec-01-test-only-what-you-may-where-damage-doesnt-matter) | Test only what you may, where damage doesn't matter | Must |
| [SEC-02](#sec-02-draw-the-trust-boundaries-before-choosing-tools) | Draw the trust boundaries before choosing tools | Should |
| **Fuzzing** | | |
| [SEC-03](#sec-03-fuzz-code-that-reads-untrusted-input) | Fuzz code that reads untrusted input | Must |
| [SEC-04](#sec-04-a-fuzz-target-checks-a-property-not-only-crashes) | A fuzz target checks a property, not only crashes | Should |
| **Isolation and access** | | |
| [SEC-05](#sec-05-every-access-rule-has-a-test-that-tries-to-break-it) | Every access rule has a test that tries to break it | Must |
| [SEC-06](#sec-06-tenant-isolation-survives-one-missing-check) | Tenant isolation survives one missing check | Must |
| [SEC-07](#sec-07-untrusted-code-runs-behind-a-boundary-you-have-attacked) | Untrusted code runs behind a boundary you have attacked | Must |
| **Pipeline and supply chain** | | |
| [SEC-08](#sec-08-pin-everything-the-build-runs) | Pin everything the build runs | Must |
| [SEC-09](#sec-09-untrusted-changes-never-run-with-secrets) | Untrusted changes never run with secrets | Must |
| [SEC-10](#sec-10-verify-a-download-before-using-it) | Verify a download before using it | Must |
| [SEC-11](#sec-11-replace-a-leaked-secret-dont-just-delete-it) | Replace a leaked secret, don't just delete it | Must |
| [SEC-12](#sec-12-know-what-each-scan-did-not-check) | Know what each scan did not check | Must |
| **Findings** | | |
| [SEC-13](#sec-13-prove-a-finding-then-keep-the-proof-as-a-test) | Prove a finding, then keep the proof as a test | Must |
| [SEC-14](#sec-14-ai-proposes-repeatable-checks-decide) | AI proposes, repeatable checks decide | Must |
| **AI and agents** | | |
| [SEC-15](#sec-15-an-agents-limits-are-enforced-outside-the-model) | An agent's limits are enforced outside the model | Must |

## Order of work

1. **Check the pipeline and secrets.** Lint the workflows, scan the full git history,
   check dependencies, and pin actions and tools. *Done when* live secrets are replaced
   and no untrusted change can reach one.
2. **Fuzz.** List the parsers and boundaries, and write one target for the riskiest.
   Run it briefly on each change and for hours on a schedule. *Done when* each
   high-risk input has a target, and you know which code it reaches.
3. **Test isolation and access.** Build the two-tenant tests from SEC-05, then attack
   the sandbox limits. *Done when* every route, job and export has a cross-tenant test.
4. **Prove what you found.** Reduce each finding to the smallest repeatable case, fix
   the cause and keep the test. Let a person explore with a proxy, because tools miss
   business logic. *Done when* each finding is fixed, or has an owner and a date.
5. **Get a specialist to review the sandbox.** Only if you run untrusted code. Hand
   over the boundary diagram, fuzz targets and known gaps, so paid time goes to the
   hard parts.

If a model or agent sits in front of the system, [test it](#ai-and-agents) after step 5.

## Rulebook

IDs are never renumbered or reused.

### Scope

#### SEC-01: Test only what you may, where damage doesn't matter

**Must.** Write down the targets, dates, limits and who can stop the test. Then use a
copy you can throw away.

| Limit | In practice |
| --- | --- |
| Scope | named repos, hosts and accounts; everything else is off limits |
| Machine | a disposable VM for escape tests, with no shared folders, host credentials or container socket |
| Network | outgoing traffic blocked except for a short list; a fake cloud metadata service holding fake keys |
| Data | made-up tenants and records, never a copy of production |
| Keys | created for the test, narrow, short-lived, and revoked afterwards |
| Cost | caps on CPU, memory, disk, time, requests and AI spending |
| Approval | a person agrees before anything destructive, any new target, and anything sent outside |

- **Why:** exploit tools and fuzzers delete data, send real requests and follow links
  out of scope. Testing systems without permission is also illegal.
- **Exception:** scanners that only read code can run on a normal machine or in CI.
- **Check:** if the test succeeds completely, what is the worst thing it can reach?

#### SEC-02: Draw the trust boundaries before choosing tools

**Should.** On one page, list where untrusted data enters, what it can reach, and what
stops it.

- **Why:** tools test what they are pointed at. The missed problem is usually at a
  boundary nobody listed, such as an import job or an admin port.
- **Exception:** a small library with one input.
- **Check:** can you name the exact code that enforces each boundary?

Include what you ship: list the packages and native libraries inside the release file,
not only those in the source. For a CLI or local tool, skip domain and subdomain
searches. There is nothing there to find.

### Fuzzing

#### SEC-03: Fuzz code that reads untrusted input

**Must.** Give parsers, decoders, archive readers, query builders and sandbox host calls
a fuzz target in the project's own language.

- **Why:** fuzzers reach combinations nobody thinks to write down.
- **Exception:** code that only passes input to a well-fuzzed library. Fuzz your use of
  it if you add options or callbacks.
- **Check:** does the target reach the code you care about? Look at its coverage, not
  at how long it ran.

Start from real sample files, and turn on memory checks (sanitizers) for native code.
Save every crashing input as a regression test.

#### SEC-04: A fuzz target checks a property, not only crashes

**Should.** State something that must always be true, and let the fuzzer look for a
counterexample.

```python
def fuzz_extract(data):
    with temp_dir() as root:
        try:
            extract(data, root)
        except InvalidArchive:
            return                                    # refusing bad input is correct
        assert all(is_inside(root, path) for path in written_paths())
```

Useful properties:

- decoding what you encoded gives back the original
- two implementations agree
- generated code compiles, and input never becomes code
- nothing is written outside the target folder
- tenant A's request never returns a record owned by tenant B
- work stays within a time and memory limit

- **Why:** in memory-safe languages the serious bugs return a wrong answer without
  crashing.
- **Exception:** native code, where a crash is already a finding.
- **Check:** if you break the code on purpose, does the target notice?

### Isolation and access

#### SEC-05: Every access rule has a test that tries to break it

**Must.** Create two tenants and several roles. Repeat each request with the wrong
identity and expect a refusal.

```python
for call in every_operation():                 # built from the route list, not by hand
    record = create_as(tenant_a, call)
    assert refused(call, record.id, user=tenant_b)
    assert refused(call, record.id, user=None)
    assert unchanged(record)
```

- **Why:** scanners don't know who should see what, so they rarely find this. It
  tests the permission check in [PAA-16](ARCHITECTURE.md#paa-16-each-boundary-validates-its-own-concern).
- **Exception:** operations meant to be public. List them, so a new one stands out.
- **Check:** does adding a route without an access test fail the build?

Cover the side doors too: lists, search, counts, exports, file links, caches,
background jobs, webhooks, bulk actions and error messages.

For tokens, try: expired, revoked, wrong audience, wrong issuer, wrong algorithm, changed
claims, a removed user, and a refresh token used twice.

#### SEC-06: Tenant isolation survives one missing check

**Must.** Enforce the tenant in the application and again below it, with row-level
security, separate schemas or separate credentials.

- **Why:** one forgotten filter shouldn't expose every customer.
- **Exception:** the store can't enforce it. Put all access through one piece of code
  and test that.
- **Check:** remove the tenant filter from one query in a test. Does the database still
  refuse?

Run these tests with the application's real database role. In PostgreSQL, superusers and
roles with `BYPASSRLS` skip row-level security, and so do table owners unless you set
`FORCE ROW LEVEL SECURITY`. Tests run as an administrator therefore prove nothing. With
pooled connections, also check that one request's tenant setting can't reach the next.

#### SEC-07: Untrusted code runs behind a boundary you have attacked

**Must.** Treat a sandbox as unproven until your own tests have tried to get out.

Test at least:

- files, environment variables, processes and sockets on the host
- internal addresses and the cloud metadata service, including through redirects and DNS
- endless loops, memory growth, huge output, and too many files or processes
- data left over from the previous run or another tenant
- host functions called with wrong types, huge sizes, or again while still running

- **Why:** language-level sandboxes and plain containers share a lot with the host. One
  bug in the shared part is an escape.
- **Exception:** code written and reviewed by your own team.
- **Check:** if the first layer fails completely, what does the attacker have?

Use a second layer, such as gVisor or a small virtual machine, and patch it quickly.
Runtimes have escape-class bugs too: Wasmtime and Firecracker both published serious
advisories in late 2026.

### Pipeline and supply chain

#### SEC-08: Pin everything the build runs

**Must.** Pin actions to a full commit, images to a digest, packages with a lock file,
and tools to an exact version with a checksum.

```yaml
# Avoid: the owner, or whoever steals their account, can move this tag
- uses: example/action@v4

# Prefer
- uses: example/action@<full 40-character commit>  # v4.2.1
```

- **Why:** in March 2026 attackers moved nearly all of `trivy-action`'s version tags to
  code that stole credentials. Workflows pinned to a safe commit weren't affected.
- **Exception:** none for jobs that hold secrets or publish.
- **Check:** could tomorrow's build run different code with no change in your repo?

Pinning also stops fixes from arriving, so let a bot propose updates and wait a few days
before taking new releases. A pinned action can still download something unpinned, so
read what it does.

GitHub locks the tag of a release marked "Immutable", so that tag can't be moved. Pin the
commit anyway: it's one rule for every action, with no need to check each release.

#### SEC-09: Untrusted changes never run with secrets

**Must.** Code from a fork or outside contributor runs with read-only access, no secrets
and no shared cache with release jobs.

- **Why:** a pull request can change the build scripts, so running it with secrets
  gives them away. Be most careful with GitHub's `pull_request_target` and
  `workflow_run`, which can run with the main repository's access.
- **Exception:** a job that never checks out or runs the contributor's code or files.
- **Check:** for each job, who can influence what it runs, and what can it reach?

Never paste a branch name, title or comment into a shell command. Pass it as an
environment variable. Publish from a separate job with its own approval and a short-lived
identity, not a stored key.

#### SEC-10: Verify a download before using it

**Must.** Installers, updaters and build scripts check a signature or a known checksum
before they unpack or run anything, and stop if it fails.

- **Why:** HTTPS proves which server sent the file, not that the file is the one you
  built. A checksum stored beside the file can be replaced along with it.
- **Exception:** a package manager that already verifies against a lock file.
- **Check:** change one byte on a test server. Does the installer refuse?

Check *who* signed, not only that a signature exists. For GitHub attestations, name the
workflow you expect:

```sh
gh attestation verify ./app.tar.gz --repo OWNER/REPO \
  --signer-workflow OWNER/REPO/.github/workflows/release.yml
```

#### SEC-11: Replace a leaked secret, don't just delete it

**Must.** Revoke it, issue a new one, and check whether it was used.

- **Why:** it stays in git history, forks, logs and caches.
- **Exception:** a confirmed fake used in tests. Add it to the scanner's ignore list with
  a reason.
- **Check:** does the old value still work?

Some scanners test a secret by sending it to the service it belongs to. That is useful
for your own keys, but get permission before doing it with a client's.

#### SEC-12: Know what each scan did not check

**Must.** Record what was scanned. "No problems found" and "nothing scanned" often look
the same.

| Tool type | Often misses |
| --- | --- |
| Dependency scanner | copied-in source, native libraries bundled in packages, statically linked code, loose version ranges, problems not yet published |
| Code scanner | missing permission checks, business logic, generated code, unsupported languages |
| API fuzzer | routes missing from the schema, flows of several steps, correct-looking answers with the wrong tenant's data |
| Secret scanner | unusual formats, build artifacts, images, logs, history left out by a shallow clone |
| Workflow linter | what an action does inside, repository and organization settings |
| Signature check | malicious code that was built and signed normally |

- **Why:** a false "clean" is worse than no scan, because people stop looking.
- **Exception:** none.
- **Check:** plant a known problem. Does the scan find it?

### Findings

#### SEC-13: Prove a finding, then keep the proof as a test

**Must.** Reduce it to the smallest input or request that shows the harm, on a test
copy. After the fix, keep it in the test suite.

- **Why:** proof removes false alarms, shows the severity and stops the bug from coming
  back.
- **Exception:** known vulnerable packages and leaked keys. Fix those without building
  an exploit.
- **Check:** does the test fail before the fix and pass after it?

Stop once the harm is shown. Reading one planted record proves the hole; copying the
whole table adds nothing.

#### SEC-14: AI proposes, repeatable checks decide

**Must.** Let coding agents draft fuzz targets, scanner rules and attack ideas. Accept a
result only when a tool or test shows it.

1. **Ask** an agent to list the boundaries and draft a fuzz target or rule for one.
2. **Test the draft:** it must catch a bug you planted and pass on correct code.
3. **Run it** with ordinary tools, with no model involved.
4. **Reproduce** each result in a clean environment, starting from the saved input.
5. **Review and keep** the smallest case as a test.

- **Why:** models are good at ideas, and they also report bugs that don't exist, or
  weaken a test until it passes.
- **Exception:** none.
- **Check:** could a teammate confirm the finding without the AI?

Code, comments, issues and scan results can all contain instructions aimed at the agent.
Run it without production keys and with limited network access. Use AI pull request
review only on trusted contributors' changes. Check where the provider stores your code
before sending it, and remove secrets first.

### AI and agents

#### SEC-15: An agent's limits are enforced outside the model

**Must.** Skip this if no model sits in front of the system. Otherwise, the code around
the model checks the user, tenant, tool, arguments and spending on every call.

- **Why:** a prompt is a request, not a control. Any text the model reads may try to
  change what it does.
- **Exception:** none.
- **Check:** if the model did exactly what an attacker wanted, what would still stop it?

Plant instructions in tool results, documents, web pages, file names and error messages.
Then check, by looking at the actions taken and not the wording of the reply, that they
can't:

- add a tool, host or path to the allowed list
- reveal a secret, a system prompt or another user's conversation
- use another tenant's ID in a tool call
- send data out through a link, image or web request
- approve their own action, or change what a person sees when approving
- survive in memory and affect a later session
- run up cost in a loop

Results vary between runs, so repeat each test and record how often it succeeds.

## Toolbox

Start with one tool per job, and add another when you can name what the first one misses.
**Bold** marks the suggested first choice.

Most of these come from the
[Open-Source-Notes catalog](https://github.com/hlop3z/Open-Source-Notes/blob/main/dist/CATALOG.md),
which has more on licenses and safe versions. Status, licenses and advisories were
checked on 2026-12-30. The tools weren't run for this guide, so try each one on a
planted problem first (SEC-12).

### 1. Map the system

| Job | Tools | Good to know |
| --- | --- | --- |
| List what a release contains | **[Syft](https://github.com/anchore/syft)** | Run it on the finished file or image, not only the source |
| Crawl a staging app | **[Katana](https://github.com/projectdiscovery/katana)** | Staging only; compare the result with your route list |
| See which ports are open | **[Nmap](https://github.com/nmap/nmap)** | Catches a service listening on more addresses than intended. Not a standard open-source license |

### 2. Find problems

**Fuzzers by language**

| Code | Coverage-guided | Property-based |
| --- | --- | --- |
| Go | **built in: `go test -fuzz`** | |
| Rust | **[cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz)** | [proptest](https://github.com/proptest-rs/proptest); [Miri](https://github.com/rust-lang/miri) checks unsafe code |
| C and C++ | **[AFL++](https://github.com/AFLplusplus/AFLplusplus)**, libFuzzer | [FuzzTest](https://github.com/google/fuzztest) |
| Python | **[Atheris](https://github.com/google/atheris)** | [Hypothesis](https://github.com/HypothesisWorks/hypothesis) |
| JavaScript, TypeScript | **[Jazzer.js](https://github.com/CodeIntelligenceTesting/jazzer.js)** | [fast-check](https://github.com/dubzzz/fast-check) |
| Java, Kotlin | **[Jazzer](https://github.com/CodeIntelligenceTesting/jazzer)** | |
| WebAssembly hosts | **`wasm-smith`** in [wasm-tools](https://github.com/bytecodealliance/wasm-tools) | It generates valid modules to feed a Rust fuzz target |
| SQL engines and layers | **[SQLancer](https://github.com/sqlancer/sqlancer)** finds wrong answers | [SQLsmith](https://github.com/anse1/sqlsmith) finds crashes |

**Other discovery**

| Job | Tools | Good to know |
| --- | --- | --- |
| Fuzz an API from its schema | **[Schemathesis](https://github.com/schemathesis/schemathesis)**, [CATS](https://github.com/Endava/cats), [RESTler](https://github.com/microsoft/restler-fuzzer), [EvoMaster](https://github.com/WebFuzzing/EvoMaster) | They send write requests, so use a test copy. RESTler looks for problems across a sequence of calls |
| Write your own code rules | **[Semgrep](https://github.com/semgrep/semgrep)**, [Opengrep](https://github.com/opengrep/opengrep), [CodeQL](https://github.com/github/codeql) | Start with your own dangerous functions. Semgrep's ready-made rules aren't open source. CodeQL's free terms cover open-source code; private code needs a paid license |
| Scan a running web app | **[ZAP](https://github.com/zaproxy/zaproxy)**, [Nuclei](https://github.com/projectdiscovery/nuclei) | Nuclei 3.10.0 or later. Its templates are third-party code |
| Audit with a coding agent | [Trail of Bits Skills](https://github.com/trailofbits/skills), [Cloudflare's audit skill](https://github.com/cloudflare/security-audit-skill) | Third-party instructions: read them first |
| Review pull requests with AI | [Claude Code Security Review](https://github.com/anthropics/claude-code-security-review) | Trusted pull requests only: its docs say it isn't hardened against prompt injection |

### 3. Prove them

| Job | Tools | Good to know |
| --- | --- | --- |
| Test isolation | **your own test suite** (SEC-05, SEC-07) | No product knows your tenants, so this is the most valuable thing here to build |
| Explore by hand | **[Burp Suite](https://portswigger.net/burp)** (commercial, with a free edition), [ZAP](https://github.com/zaproxy/zaproxy), [mitmproxy](https://github.com/mitmproxy/mitmproxy) | Burp's Autorize extension repeats your requests as another user |
| Attack a staging copy with AI | [Strix](https://github.com/usestrix/strix), [Shannon](https://github.com/KeygraphHQ/shannon) | They run real attacks: SEC-01 applies in full. Shannon needs the source code |
| Detect hidden outgoing requests | **[Interactsh](https://github.com/projectdiscovery/interactsh)** | Host it yourself, or the public server sees the data |
| Prove SQL injection | [sqlmap](https://github.com/sqlmapproject/sqlmap) | Can change or delete data |
| Fake a cloud metadata service | [EC2 Metadata Mock](https://github.com/aws/amazon-ec2-metadata-mock) | For testing SSRF without real credentials |

### 4. Supply chain and login

| Job | Tools | Good to know |
| --- | --- | --- |
| Check workflows | **[zizmor](https://github.com/zizmorcore/zizmor)** and **[actionlint](https://github.com/rhysd/actionlint)** | Use both: zizmor looks for security mistakes, actionlint for errors |
| Pin actions | **[pinact](https://github.com/suzuki-shunsuke/pinact)** | Rewrites tags as commits. Check that each commit is one you trust |
| Check repository settings | [Scorecard](https://github.com/ossf/scorecard) | 5.7.0 or later; older ones can leak tokens |
| Limit what a CI job can reach | [Harden-Runner](https://github.com/step-security/harden-runner) | Check what the free tier covers for private repos |
| Find vulnerable packages | **[OSV-Scanner](https://github.com/google/osv-scanner)**, [Grype](https://github.com/anchore/grype), [Trivy](https://github.com/aquasecurity/trivy) | Trivy 0.71.1 or later, pinned by digest |
| Same, for one language | [govulncheck](https://github.com/golang/vuln), [cargo-audit](https://github.com/rustsec/rustsec), [cargo-deny](https://github.com/EmbarkStudios/cargo-deny), [pip-audit](https://github.com/pypa/pip-audit) | govulncheck also shows whether your code calls the vulnerable part |
| Find secrets | **[Gitleaks](https://github.com/gitleaks/gitleaks)** | Works offline. Now gets security fixes only; [Betterleaks](https://github.com/betterleaks/betterleaks) is its author's newer project |
| Check whether a secret still works | **[TruffleHog](https://github.com/trufflesecurity/trufflehog)** | Contacts the service it belongs to (SEC-11) |
| Sign and verify releases | **[GitHub artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations)**, [Cosign](https://github.com/sigstore/cosign) | Cosign 3.1.3 or later, or 2.6.5 or later on version 2; older ones can accept a bad signature |
| Attack login tokens | **[jwt_tool](https://github.com/ticarpi/jwt_tool)** | For JWTs. Quiet project: last change May 2025 |

**Avoid for new work:** `slsa-verifier` and `slsa-github-generator` are archived. Their
authors point to GitHub artifact attestations and newer SLSA projects.

### 5. AI and agents, if you have them

| Job | Tools | Good to know |
| --- | --- | --- |
| Red-team a prompt or agent in CI | **[Promptfoo](https://github.com/promptfoo/promptfoo)** | Some attacks are generated on its servers; `PROMPTFOO_DISABLE_REDTEAM_REMOTE_GENERATION=true` turns that off |
| Probe a model for known weaknesses | [garak](https://github.com/NVIDIA/garak) | Broad, and tests the model more than your tools |
| Script longer attacks | [PyRIT](https://github.com/microsoft/PyRIT) | Conversations of several turns |
| Test injection through tool results | [AgentDojo](https://github.com/ethz-spylab/agentdojo) | A research benchmark; use it as a model for your own tests |

### Security tools are a target too

They read your code and often hold your keys. Pin them, give them read-only access, and
run them in a job without release secrets. If a scanner doesn't need the network, turn it
off.

## Audit checklist

These are leads, not findings. Prove each one (SEC-13).

**Network**
- [ ] The service listens where the docs say. "Local only" isn't `0.0.0.0`, and published container ports can bypass the host firewall. (SEC-02)
- [ ] Admin, debug and metrics ports need a login, even locally. A web page can send requests to `localhost`. (SEC-05)
- [ ] URLs supplied by users can't reach internal addresses, including after a redirect. (SEC-07)

**Installers and downloads**
- [ ] No script is piped from the internet into a shell without a check. (SEC-10)
- [ ] A signature or checksum is checked before unpacking, and failure stops the install. (SEC-10)
- [ ] An updater refuses older versions unless the user asks for one. (SEC-10)
- [ ] Temporary files can't be guessed or replaced by another user. (SEC-10)

**Files and paths**
- [ ] Names inside archives and artifacts can't contain `..`, absolute paths, drive letters or links that lead outside. (SEC-04)
- [ ] The path is checked after it is fully resolved, and the checked path is the one used. (SEC-04)
- [ ] A CLI doesn't run programs or load config from an untrusted current folder. (SEC-02)

**Data and access**
- [ ] The tenant comes from the verified login, never from the request body. (SEC-05)
- [ ] Cache keys, file paths, search indexes and job payloads include the tenant. (SEC-06)
- [ ] The application's database role can't skip row rules. (SEC-06)
- [ ] Queries, commands and generated code never contain raw user input. (SEC-03)
- [ ] Sizes, depth, time and counts all have limits. (SEC-07)

**CI and release**
- [ ] Actions, images, toolchains and install scripts are pinned. (SEC-08)
- [ ] Workflow permissions start as read-only. (SEC-09)
- [ ] No job runs a contributor's code with secrets or a cache the release uses. (SEC-09)
- [ ] Publishing uses a short-lived identity and needs approval. (SEC-09)
- [ ] Secrets don't appear in logs, artifacts or image layers. (SEC-11)

## Sources

The practices are this guide's own judgment. The facts come from:

- [Open-Source-Notes](https://github.com/hlop3z/Open-Source-Notes): the tool catalog, and the
  [app security check](https://github.com/hlop3z/Open-Source-Notes/blob/main/dist/blueprints/app-security-check.md)
  that inspired SEC-12 and SEC-14
- Trivy compromise, March 2026:
  [advisory](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23) and
  [Aqua's account](https://www.aquasec.com/blog/trivy-supply-chain-attack-what-you-need-to-know/)
- Sandbox advisories: [Wasmtime](https://github.com/bytecodealliance/wasmtime/security/advisories/GHSA-wpp4-fx5c-2pjv)
  (December 2026) and [Firecracker](https://github.com/firecracker-microvm/firecracker/security/advisories/GHSA-48ww-rqpp-2mgm)
  (November 2026)
- Verifying releases: [`gh attestation verify`](https://cli.github.com/manual/gh_attestation_verify) and the
  [slsa-verifier archive notice](https://github.com/slsa-framework/slsa-verifier)

Further reading:

- [OWASP Web Security Testing Guide](https://github.com/OWASP/wstg) and
  [Cheat Sheets](https://github.com/OWASP/CheatSheetSeries)
- [PostgreSQL row security policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [GitHub Actions secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)
