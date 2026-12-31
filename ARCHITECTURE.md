# Pragmatic Application Architecture

> **Architecture exists to manage complexity, not to demonstrate architectural sophistication.**

Rules for structuring an application in any language or framework. Keep business
behavior separate from the technology around it, organize code by what the business
does, and add structure only when it pays for itself.

- **Placing code?** Use the [cheat sheet](#cheat-sheet).
- **Reviewing code?** Use the [review checklist](#review-checklist) and cite rules by ID.
- **Working in an existing codebase?** Start with
  [adopting this](#adopting-this-in-an-existing-codebase).
- **Questioning a rule?** Read it in the [rulebook](#rulebook), then the [reference](#reference).

**Must** means breaking the rule needs a written reason, in a comment or the pull
request. If the exception will outlast the pull request, keep the reason in the repo, next
to the code or in a decision record. **Should** means it's the default, and your judgment
applies.

Snippets are Python-like pseudocode for a small shop with three modules: `orders`,
`inventory` and `payments`.

## Cheat sheet

### Vocabulary

| Term | Meaning | You may know it as |
| --- | --- | --- |
| **Module** | The code for one business capability | app, package, bounded context |
| **Operation** | A named action that changes state | service, use case, command, action |
| **Query** | A named read | selector, finder |
| **Entry point** | Code that receives a request and calls an operation or query | view, controller, handler, job |
| **Adapter** | Code that talks to an external system | client, gateway, backend |

### Where does this code go?

| The code… | Put it in |
| --- | --- |
| parses a request, formats a response, picks a status code | an entry point |
| runs on a schedule or takes a job from a queue | an entry point that calls an operation |
| receives a webhook or event from another system | an entry point that calls an operation |
| carries out something a user or system asked for | an operation |
| coordinates several concepts or modules | an operation |
| is a rule about one concept, using only that concept's data | that concept |
| fetches data in a complex or reused way | a query |
| fetches one record by ID, once | wherever it's needed inside the module |
| must stay true whoever writes the data | a database constraint, as well as the code |
| calls a payment, email or other external service | an adapter |
| reads an environment variable, config file or secret | the configuration loaded at startup |
| is technical, used by several modules, and has no business meaning | shared code |
| is used by several modules and does have business meaning | the module that owns the concept |

### The rules

| ID | Rule | Level |
| --- | --- | --- |
| **Modules** | | |
| [PAA-01](#paa-01-organize-code-by-business-capability) | Organize code by business capability | Must |
| [PAA-02](#paa-02-split-modules-early-inside-one-codebase) | Split modules early, inside one codebase | Should |
| [PAA-03](#paa-03-use-another-module-only-through-its-public-interface) | Use another module only through its public interface | Must |
| [PAA-04](#paa-04-dependencies-between-modules-have-no-cycles) | Dependencies between modules have no cycles | Must |
| [PAA-05](#paa-05-shared-code-contains-no-business-rules) | Shared code contains no business rules | Must |
| [PAA-24](#paa-24-every-module-has-a-named-owner) | Every module has a named owner | Should |
| **Behavior** | | |
| [PAA-06](#paa-06-business-behavior-doesnt-know-how-it-was-called) | Business behavior doesn't know how it was called | Must |
| [PAA-07](#paa-07-every-operation-has-one-named-entry-in-the-code) | Every operation has one named entry in the code | Must |
| [PAA-08](#paa-08-a-rule-lives-with-the-concept-that-owns-it) | A rule lives with the concept that owns it | Must |
| [PAA-09](#paa-09-side-effects-are-visible-in-the-operation-that-causes-them) | Side effects are visible in the operation that causes them | Must |
| **Data** | | |
| [PAA-10](#paa-10-reads-and-writes-are-separate) | Reads and writes are separate | Should |
| [PAA-11](#paa-11-a-complex-or-reused-query-has-one-owner-and-a-known-cost) | A complex or reused query has one owner and a known cost | Should |
| [PAA-12](#paa-12-the-database-enforces-critical-invariants-too) | The database enforces critical invariants too | Must |
| [PAA-13](#paa-13-a-write-operation-owns-its-transaction) | A write operation owns its transaction | Must |
| **Edges** | | |
| [PAA-14](#paa-14-external-systems-sit-behind-an-interface-you-define) | External systems sit behind an interface you define | Must |
| [PAA-15](#paa-15-dependencies-are-passed-in) | Dependencies are passed in | Should |
| [PAA-16](#paa-16-each-boundary-validates-its-own-concern) | Each boundary validates its own concern | Must |
| [PAA-17](#paa-17-errors-have-a-kind-and-entry-points-translate-them) | Errors have a kind, and entry points translate them | Must |
| [PAA-23](#paa-23-configuration-is-read-in-one-place-and-checked-at-startup) | Configuration is read in one place and checked at startup | Must |
| [PAA-25](#paa-25-a-published-contract-changes-without-breaking-its-callers) | A published contract changes without breaking its callers | Must |
| **Restraint** | | |
| [PAA-18](#paa-18-an-abstraction-solves-a-present-problem) | An abstraction solves a present problem | Must |
| [PAA-19](#paa-19-reuse-through-composition-before-inheritance) | Reuse through composition before inheritance | Should |
| [PAA-20](#paa-20-use-the-framework-where-it-keeps-behavior-clear) | Use the framework where it keeps behavior clear | Should |
| [PAA-21](#paa-21-stay-with-one-deployable-until-you-can-prove-the-need) | Stay with one deployable until you can prove the need | Should |
| [PAA-22](#paa-22-test-behavior-at-the-lowest-boundary-that-can-prove-it) | Test behavior at the lowest boundary that can prove it | Should |

## Rulebook

IDs are never renumbered or reused. A withdrawn rule keeps its heading, marked
"Withdrawn".

### Modules

#### PAA-01: Organize code by business capability

**Must.** The top level of the code names what the business does, not the kinds of
files it contains.

```text
Avoid                 Prefer
controllers/          orders/
models/               inventory/
services/             payments/
```

- **Why:** a change to "orders" should touch one folder. Technical folders spread
  every change across the codebase.
- **Exception:** an app small enough to be a single module. Technical file names
  *inside* a module are fine.
- **Check:** can a newcomer tell what the product does from the folder names?

#### PAA-02: Split modules early, inside one codebase

**Should.** When a module starts covering two capabilities, divide it now.

- **Why:** merging two modules is easier than untangling one. A folder costs almost
  nothing, unlike a layer or a service.
- **Exception:** the two halves always change together, or you can't yet name them.
- **Check:** can you describe the module in one sentence without "and"?

If you can't tell where to divide, see [finding a module's boundary](#finding-a-modules-boundary).

#### PAA-03: Use another module only through its public interface

**Must.** Call the operations and queries a module exposes. Don't read its tables,
change its records or import its internals.

```python
# Avoid: orders knows how inventory stores stock
for line in lines:
    db.table("stock").where(sku=line.sku).decrement(line.quantity)

# Prefer
inventory.reserve(lines, db=db)
```

- **Why:** the owner can change its internals, and its rules can't be bypassed.
- **Exception:** reporting code may read across modules when it never writes. Foreign
  keys between modules' tables are also fine.
- **Check:** does any import or query reach inside another module?

#### PAA-04: Dependencies between modules have no cycles

**Must.** If `orders` uses `inventory`, then `inventory` doesn't use `orders`, directly
or through a third module.

- **Why:** modules in a cycle can't be understood, tested or changed separately. Some
  languages, such as Go, won't compile one.
- **Exception:** none. To break a cycle, move the workflow that needs both sides into a
  module above them, and name it after the business process.
- **Check:** can you draw the modules with every arrow pointing down?

#### PAA-05: Shared code contains no business rules

**Must.** Shared code is technical: logging, configuration, clocks, error types.

- **Why:** a shared folder with business logic becomes a module that everyone depends
  on and nobody owns.
- **Exception:** small value types the whole business agrees on, such as `Money`.
- **Check:** would this code make sense in a completely different product?

#### PAA-24: Every module has a named owner

**Should.** One team or person answers for each module: what belongs in it, what its
public interface promises, and who reviews changes. An owner can have several modules.
Record owners in the repo, for example in a `CODEOWNERS` file.

- **Why:** a boundary holds only while someone defends it. Without an owner, each change
  takes the shortcut that suits its author.
- **Exception:** a team small enough that everyone works on everything.
- **Check:** who decides whether this module's public interface can change?

Owning a module doesn't mean being the only one who edits it. Other teams can propose
changes, and the owner reviews them.

### Behavior

#### PAA-06: Business behavior doesn't know how it was called

**Must.** Operations take plain inputs and return plain results. They never see HTTP
requests, command-line arguments or queue messages.

```python
# Avoid
def place_order(request):
    if not request.json.get("lines"):
        return Response(status=400)

# Prefer
def place_order(customer_id, lines) -> Order: ...
```

- **Why:** the same operation serves the API, a CLI, a background job and a test.
- **Exception:** none for operations. A simple create, read, update and delete screen
  with no rules of its own may use the framework directly (PAA-20).
- **Check:** could you call it from a script without faking a request?

#### PAA-07: Every operation has one named entry in the code

**Must.** Each business action is one function, or one class, named for what it does.

- **Why:** you can find the behavior by searching for its name, and it has one place to
  be fixed.
- **Exception:** none. A one-line operation is fine.
- **Check:** can you list what the module can do by reading its public names?

#### PAA-08: A rule lives with the concept that owns it

**Must.** A rule about one concept belongs to that concept. A workflow across several
concepts is an operation.

```python
class Order:
    def can_cancel(self) -> bool:            # one concept, its own data
        return self.status in ("pending", "paid")

def cancel_order(order_id): ...              # several concepts: order, stock, refund
```

- **Why:** the rule is written once and found where people look. Workflows forced onto
  one of their participants create tangled dependencies.
- **Exception:** none, but "belongs to" doesn't have to mean a method. A function beside
  the type is just as good.
- **Check:** is the same condition written in two places? Does an entity load or change
  other entities?

#### PAA-09: Side effects are visible in the operation that causes them

**Must.** Reading an operation shows everything it triggers. Business steps don't hide
in save hooks, signals, triggers or middleware.

```python
# Avoid: saving an order sends an email, somewhere else
@on_save(Order)
def send_confirmation(order): ...

# Prefer
def confirm_order(order_id):
    ...
    queue.send_confirmation(order_id)
```

- **Why:** hidden steps surprise whoever changes the code, and run in tests, imports
  and data fixes where nobody wanted them.
- **Exception:** technical effects such as cache clearing and diagnostic logs. Published
  events are fine when the publisher truly doesn't care who listens; the operation
  still publishes them explicitly.
- **Check:** can you list the effects without searching for listeners?

An audit trail that the business or the law requires is a business step, not a technical
effect. Write it in the operation, in the same transaction as the change it records.

### Data

#### PAA-10: Reads and writes are separate

**Should.** Queries fetch and never change state. Operations change state.

- **Why:** they have different concerns. Reads need filtering, pagination and speed;
  writes need rules, consistency and transactions.
- **Exception:** an operation may return what it created or changed. This rule doesn't
  ask for separate databases or models.
- **Check:** is it safe to call any query twice?

#### PAA-11: A complex or reused query has one owner and a known cost

**Should.** Give it a name in the module that owns the data, and know how many database
calls it makes. Leave simple one-off lookups where they are.

```python
# Avoid: one extra database call per order
for order in orders_for(customer_id):
    print(order.customer.name)

# Prefer: the query loads what the caller needs
orders = orders_with_customer(customer_id)
```

- **Why:** optimization happens in one place, and a clean interface can't hide a slow
  page.
- **Exception:** a wrapper that only renames a library call adds nothing (PAA-18).
- **Check:** does the number of database calls stay the same as the results grow?

#### PAA-12: The database enforces critical invariants too

**Must.** If bad data would cost money or trust, add a constraint: unique, foreign key,
not null or check.

```sql
CHECK (quantity >= 0)
```

- **Why:** scripts, other services and simultaneous requests can all get past a check
  in the application.
- **Exception:** the store can't express the rule. Write down where it's enforced
  instead.
- **Check:** what stops two requests from selling the last item twice?

#### PAA-13: A write operation owns its transaction

**Must.** The outermost operation decides what succeeds or fails together. Operations it
calls join that transaction, and entry points don't manage one.

```python
def place_order(customer_id, lines, *, db, provider):
    with db.transaction():
        inventory.reserve(lines, db=db)
        order = create_pending_order(customer_id, lines, db=db)

    # Outside the transaction: this call can be slow, and can't be rolled back.
    payment = provider.charge(order.total, idempotency_key=order.id)

    with db.transaction():
        if payment.approved:
            mark_paid(order, db=db)
        else:
            mark_declined(order, db=db)
            inventory.release(lines, db=db)
```

- **Why:** the operation knows which changes belong together. A network call inside a
  transaction holds locks while it waits.
- **Exception:** a framework that wraps each request in a transaction, if nothing in the
  request calls an external system.
- **Check:** what is left behind if the process stops on each line? Above, the order
  stays pending, so something must settle old pending orders.

**A timeout is not a decline.** If `charge` times out, the customer may have paid. Leave
the order pending, and let a scheduled job settle it: ask the provider what happened, or
retry with the same idempotency key while the provider still honors it. Limit the retries
and wait longer between them. When they run out, alert a person instead of guessing.

### Edges

#### PAA-14: External systems sit behind an interface you define

**Must.** Describe what the app needs in its own words, and let an adapter translate.

```python
# Defined by the payments module. An adapter implements it for one provider.
class PaymentProvider(Protocol):
    def charge(self, amount: Money, idempotency_key: str) -> Payment: ...
```

- **Why:** a provider's names, errors and quirks stay in one file, and tests don't need
  the network.
- **Exception:** the main database. Hiding all of it behind an interface is rarely worth
  the cost (PAA-18).
- **Check:** how many files change if the provider does?

The interface can be a single function type. It doesn't need a class hierarchy.

#### PAA-15: Dependencies are passed in

**Should.** An operation receives what it needs, including the current time and the
current user.

```python
# Avoid
def is_overdue(order): return order.due < datetime.now()

# Prefer
def is_overdue(order, now): return order.due < now
```

- **Why:** the signature tells the truth, and tests can control everything.
- **Exception:** logging, and frameworks with an established way to provide
  dependencies.
- **Check:** can a test run it without patching globals?

#### PAA-16: Each boundary validates its own concern

**Must.** The four kinds of validation answer different questions in different places.

| Kind | Question | Where |
| --- | --- | --- |
| Input | Is it well formed? | entry point |
| Permission | May this person do this? | operation, or a policy it calls |
| Business rule | Does the business allow it? | operation or concept |
| Storage | Can this state exist at all? | database |

- **Why:** rules enforced only at the API disappear when a job or script calls the
  operation.
- **Exception:** access that depends only on the route, such as "signed in", can be
  checked at the entry point.
- **Check:** does each business rule still hold when you skip the API?

Permission is usually several questions, and passing one doesn't answer the others:

| Question | Example |
| --- | --- |
| Does their role allow the action? | support staff can refund orders |
| Is this record theirs? | customers can cancel only their own orders |
| Is it in their tenant? | one company never sees another company's orders |

Whether an order can still be cancelled is a business rule, not a permission. If you serve
several tenants, also follow SEC-05 and SEC-06 in the
[security guide](https://github.com/hlop3z/Pragmatic-Application-Architecture/blob/main/SECURITY-GUIDE.md).

#### PAA-17: Errors have a kind, and entry points translate them

**Must.** Operations fail with a business meaning. The entry point turns that into a
status code, an exit code or a retry.

```python
# Operation
def reserve(sku, quantity):
    if stock_of(sku) < quantity:
        raise OutOfStock(sku)

# HTTP entry point
try:
    inventory.reserve(sku, quantity)
except OutOfStock as error:
    return Response(409, f"{error.sku} is out of stock")
```

- **Why:** the caller can decide what to do, and details stay out of users' sight.
- **Exception:** none.
- **Check:** can a caller tell "not found" from "database down" without reading the
  message?

#### PAA-23: Configuration is read in one place and checked at startup

**Must.** Load settings and secrets once, validate them, and pass each part of the app
the values it needs. Secrets stay out of the code.

```python
# Avoid: a missing key surfaces on the first customer's payment
def charge(amount):
    key = os.environ["PAYMENT_KEY"]    # KeyError during a checkout
    ...

# Prefer: a missing key stops the deployment before it serves anyone
config = load_config(os.environ)       # raises at startup if a value is missing or invalid
provider = PaymentAdapter(api_key=config.payment_key)
```

- **Why:** a bad setting stops the deployment instead of a customer's request, and one
  file shows everything the app needs from its environment.
- **Exception:** a framework with its own settings system. Use it as the one place
  (PAA-20).
- **Check:** can you list every setting by reading one file? Does a missing one stop
  the app from starting?

#### PAA-25: A published contract changes without breaking its callers

**Must.** A contract is anything used by code you don't deploy at the same moment: a
public API, an event, a queued job. Add optional fields to it. Don't remove a field,
rename it or change its meaning while something still uses it.

```python
# Avoid: jobs queued before the deploy still send order_id, and now fail
def send_confirmation(order_ref): ...

# Prefer: accept both until the old jobs are gone
def send_confirmation(order_ref=None, order_id=None): ...
```

- **Why:** you can't update every caller, or every message already in a queue, at the
  moment you deploy.
- **Exception:** a function called only inside one deployable. Change it and its callers
  together. A security fix may also have to break callers.
- **Check:** does a request or job from the previous release still work?

To replace part of a contract, add the new form beside the old one, move the callers, and
remove the old form once nothing uses it. Deploy code that reads a new field before code
that sends it. If a breaking change can't be avoided, publish a new version and give
callers a date for the old one to end.

### Restraint

#### PAA-18: An abstraction solves a present problem

**Must.** A layer, interface, repository or extra data type exists because something is
hard today, not because it might be later.

```python
# Avoid: a longer name for the same call
def get_order_by_id(order_id):
    return db.orders.get(order_id)
```

- **Why:** each one is something to read, maintain and work around. Adding it later is
  usually cheaper than living with the wrong one.
- **Exception:** decisions that are truly expensive to reverse, such as public APIs and
  stored data formats.
- **Check:** what gets worse if you delete it? If nothing does, delete it.

#### PAA-19: Reuse through composition before inheritance

**Should.** Share behavior by calling functions and combining small parts.

- **Why:** with layers of base classes and mixins, you have to read them all to learn
  what one method does.
- **Exception:** a genuine "is a" relationship, or a framework that extends through base
  classes. Keep it shallow.
- **Check:** can you follow the behavior without opening a parent class?

#### PAA-20: Use the framework where it keeps behavior clear

**Should.** Use its routing, forms, admin and data tools. Stop where its magic would
hide a business rule.

- **Why:** the framework is tested, documented and known to new teammates. Your
  replacement isn't.
- **Exception:** a feature nobody on the team can explain.
- **Check:** are you rebuilding something the framework already does well?

#### PAA-21: Stay with one deployable until you can prove the need

**Should.** Use modules for separation. Use separate services only for a measured need,
such as different scaling, isolation or team ownership.

- **Why:** a function call becomes a network call that can be slow, fail or be out of
  date.
- **Exception:** the web server and workers may run as separate processes from the same
  codebase.
- **Check:** what number or incident shows that you need the split?

#### PAA-22: Test behavior at the lowest boundary that can prove it

**Should.** Test pure rules without a database. Test operations and queries against a
real one. Keep full end-to-end tests for a few critical paths.

- **Why:** fast tests get run, and mocks can't tell you whether a constraint or a
  transaction works.
- **Exception:** code with no logic in it.
- **Check:** could you restructure the module without rewriting its tests?

## Reference

### How the parts fit together

```text
HTTP    CLI    worker    schedule        entry points: translate
   \      \      /        /
    operations and queries               what the app does
        |              |
   concepts        adapters              what is true / how to reach the outside
        \              /
         database, external systems
```

These are responsibilities, not required folders. A small module can be one file; a
larger one might look like this:

```text
orders/
├── operations     place_order, cancel_order
├── queries        orders_for_customer
├── order          the concept and its rules
└── http           entry point
```

Split a file when it's hard to read, not to complete the set.

### Growing without over-building

PAA-02 says to split early, and PAA-18 says not to add structure early. The difference
is the cost of being wrong:

| Step | Cost to undo | So |
| --- | --- | --- |
| A new module | Low: merge two folders | Do it early |
| A new layer or abstraction | Medium: every caller uses it | Wait for a real problem |
| A new service | High: network, data and deployment | Wait for evidence |

### Finding a module's boundary

Start with what the business does, then look for these signs:

| What you see | What it suggests |
| --- | --- |
| The same word means different things: a "product" has a price to sales and a shelf to the warehouse | two modules, each with its own version of the concept |
| Two things start, change and end at different times: an order ships while its payment is refunded | two modules |
| Different people in the business decide the rules | two modules |
| Data must be correct together at every moment, such as an order and its lines | one module, changed in one transaction |
| Most changes to one part need a change to the other | one module |

Each piece of data belongs to one module, and only that module writes it (PAA-03). If the
signs disagree, keep one module until you can name both halves.

### Modules and teams

Code tends to take the shape of the teams that write it, so a boundary that cuts across
how people work is hard to keep. Start from what the business does (PAA-01), then give
each module to one team (PAA-24). When the two don't fit, look at what keeps happening:

| What you see | Likely cause | Try |
| --- | --- | --- |
| Two teams keep changing the same module | it covers two capabilities | split it (PAA-02); if it's really one, pick one owner |
| Most features need changes from several teams | one capability is spread over several modules, or teams are divided by technology | move the code together, or give one team the whole capability |
| Everyone changes the shared code | business rules have moved into it | return each rule to the module that owns it (PAA-05) |
| Only one person can change a module | knowledge isn't shared | have a second person review and make changes there |

When teams are reorganized, reassign the modules before you redraw them. What the
business does usually changes more slowly than who does it.

Two teams don't need two services. Modules with separate owners can ship together until
you have evidence that they can't (PAA-21).

### Adopting this in an existing codebase

Don't start with a rewrite, or by moving files into the right folders. Stop the code from
getting worse, then improve what you're already changing.

1. **Map what's there.** List the modules and what each one imports. Trust the imports
   over the folder names.
2. **Record the violations you have.** This list is the baseline. It's work still to do,
   not a set of approved exceptions.
3. **Block new ones.** Fail the build on a violation that isn't in the baseline. Start
   with cycles (PAA-04) and imports that reach inside a module (PAA-03).
4. **Shrink the list.** Fix violations in code you're already changing. Give separate
   time only to code that is risky and changes often. Code that works and rarely changes
   can wait.

If a check often flags code that's fine, make it a warning until you've fixed the check.
People learn to ignore a check that's often wrong.

### Checks a tool can run

| Rule | What a tool can catch | What it misses |
| --- | --- | --- |
| PAA-03 | imports of another module's internals | queries on another module's tables |
| PAA-04 | import cycles | cycles through events, shared tables or network calls |
| PAA-06 | HTTP or framework imports in business code | business rules inside an entry point |
| PAA-14 | a provider's library imported outside its adapter | provider details that leak through your interface |
| PAA-24 | files with no owner | an owner who has moved on |
| PAA-25 | fields removed or changed in an API or event schema | a field that keeps its name but changes its meaning |

The other rules need a reviewer. These tools check imports and can skip violations you
already have:

| Language | Tool | Existing violations |
| --- | --- | --- |
| Python | [Import Linter](https://github.com/import-linter/import-linter) | list them under `ignored_imports` |
| JavaScript, TypeScript | [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) | save them with `--baseline`, skip them with `--ignore-known` |
| Java | [ArchUnit](https://github.com/TNG/ArchUnit) | wrap the rule in `FreezingArchRule` |
| Go | the compiler, plus `depguard` in [golangci-lint](https://github.com/golangci/golangci-lint) | report only new issues with `new-from-merge-base` |

Go already rejects import cycles between packages, and imports of another module's
`internal` directory. The options were checked against each tool's documentation on
2026-12-31. The tools weren't run for this guide, so add a violation on purpose and check
that yours catches it.

### Methods or functions?

People disagree about whether `course.has_finished()` or `course_has_finished(course)`
is better. Either satisfies PAA-08. What matters is what the rule needs:

- only the concept's own data: keep it with the concept
- other records, or a database call: use a query or an operation
- an external system: use an operation

A property that quietly loads data is the worst of both, because it looks free.

### What a query returns

| Return | Good for | Watch for |
| --- | --- | --- |
| Lazy query object | combining filters efficiently inside a module | runs later, in code that doesn't expect it |
| Database-backed record | simple code inside a module | hidden loads; callers can change and save it |
| Plain data | crossing a module boundary | conversion code |

Start with whatever the framework gives you inside a module. Use plain data between
modules when callers start depending on storage details.

### Kinds of errors

| Kind | Example | Usual response | HTTP |
| --- | --- | --- | --- |
| Invalid input | malformed email | say what to fix | 400 / 422 |
| Not permitted | another customer's order | refuse | 403 / 404 |
| Missing | no such order | let the caller decide | 404 |
| Business rule or conflict | out of stock, already shipped | explain the rule | 409 / 422 |
| Infrastructure | database or provider unavailable | retry if repeatable; alert | 503 |
| Bug | an impossible state | fail loudly; fix the code | 500 |

### Background work

A job is another entry point. It loads what it needs and calls an operation. Four
habits prevent most problems:

- **Queue work after the transaction commits,** or the job may run before its data
  exists.
- **Pass IDs, not whole records,** so the job reads current data.
- **Make jobs safe to run twice,** because sooner or later one will.
- **Pass the request ID along,** so the logs of a request and its jobs can be read together.
  Entry points set it in the logging context, and operations don't need to know about it.
  The [observability guide](https://github.com/hlop3z/Pragmatic-Application-Architecture/blob/main/OBSERVABILITY-GUIDE.md)
  covers logs, metrics and alerts.

A process can still stop between the commit and the queue call. When losing the job is
unacceptable, save it in the same transaction and send it from there. This
is called a transactional outbox.

Webhooks and events from other systems can also arrive twice. Save the event's ID under a
unique constraint, in the same transaction as the change it causes. If the ID is already
there, report success and do nothing.

### Organizing tests

Group tests by behavior, such as "placing an order", rather than one file per class.
Tests that mirror the code's structure must change whenever the structure does, so they
can't show that a restructure was safe.

## Anti-patterns

| Pattern | What it looks like | Rule |
| --- | --- | --- |
| Fat entry point | business rules in a controller, form or job | PAA-06 |
| Hidden workflow | saving a record sends email or charges a card | PAA-09 |
| Junk drawer | `utils`, `common` or `helpers` with business logic | PAA-05 |
| Reaching in | one module edits another module's tables | PAA-03 |
| Pass-through layer | functions that only call the next function | PAA-18 |
| Repository everywhere | a wrapper around every simple lookup | PAA-18 |
| Conversion chain | the same fields copied through four types | PAA-18 |
| Leaky independence | a "framework-free" layer that relies on framework behavior | PAA-06 |
| Inheritance maze | behavior spread over base classes and mixins | PAA-19 |
| Early services | network calls between parts that change together | PAA-21 |

## Review checklist

**Modules**
- [ ] The change sits in the module that owns the concept. (PAA-01, PAA-05)
- [ ] It uses other modules only through their public interfaces. (PAA-03)
- [ ] It adds no dependency cycle. (PAA-04)
- [ ] A new module has an owner, and a changed public interface has its owner's agreement. (PAA-24)

**Behavior**
- [ ] The operation has a clear name and can run without HTTP. (PAA-06, PAA-07)
- [ ] Each rule is written once, with its concept. (PAA-08)
- [ ] Every side effect is visible. (PAA-09)

**Data**
- [ ] Queries change nothing, and don't slow down as results grow. (PAA-10, PAA-11)
- [ ] The database protects anything critical. (PAA-12)
- [ ] The transaction covers what belongs together, with no external calls inside. (PAA-13)
- [ ] An external call that times out is settled later, not treated as a failure. (PAA-13)

**Edges**
- [ ] Provider details stay in the adapter. (PAA-14)
- [ ] Time, user and other dependencies are passed in. (PAA-15)
- [ ] Business rules hold without the API. (PAA-16)
- [ ] Permission covers the role, the record and the tenant, where they apply. (PAA-16)
- [ ] Failures have a kind the caller can act on. (PAA-17)
- [ ] New settings are loaded and checked at startup, with no secrets in the code. (PAA-23)
- [ ] Callers and queued jobs from the previous release still work. (PAA-25)

**Restraint**
- [ ] Every new abstraction solves a problem that exists today. (PAA-18)
- [ ] Tests describe behavior and would survive a restructure. (PAA-22)

Not on this list: PAA-02 (splitting modules), PAA-19 (composition), PAA-20 (framework use)
and PAA-21 (deployables). They are judgment calls that a reviewer weighs in context
rather than checks line by line. Raise them in the review when a change touches them.

## Sources

The rules are this guide's own judgment, informed by:

- [HackSoft's Django Styleguide](https://github.com/HackSoftware/Django-Styleguide):
  separating the core from its interfaces, services and selectors, database
  constraints, and treating background tasks as an interface. PAA-06 and PAA-09 to
  PAA-12 owe it the most.
- [Hacker News discussion of the styleguide](https://news.ycombinator.com/item?id=34337667)
  (2023): the case against too many concepts, methods versus functions, breaking
  cycles with a module named after the process, what queries should return, and testing
  behavior instead of structure.
- Dan Palmer, [Scaling Django Codebases](https://speakerdeck.com/danpalmer/scaling-django-codebases)
  (2017 slides): "Divide now. It's easier to merge than to separate." This is the basis
  for PAA-02. PAA-04 is stricter than the slides, which call circular imports "Not much
  of a problem in practice."
- Dan Palmer, [Scaling Django to 500 apps](https://2021.djangocon.us/talks/scaling-django-to-500-apps/)
  (DjangoCon US 2021, [video](https://youtu.be/NsHo-kThlqI)): an inspiration for this
  guide. No specific advice here is taken from it.
- Melvin Conway, [How Do Committees Invent?](https://www.melconway.com/Home/Committees_Paper.html)
  (1968): systems copy the communication structure of the organizations that design
  them. This is the basis for PAA-24 and "Modules and teams".

Further reading:

- [Architecture Patterns with Python](https://www.cosmicpython.com/book/preface.html),
  Harry Percival and Bob Gregory
- *Clean Architecture*, Robert C. Martin
- *Domain-Driven Design Distilled*, Vaughn Vernon
- *A Philosophy of Software Design*, John Ousterhout
