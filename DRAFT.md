I would extract these two sources into a **language-agnostic philosophy of application architecture**, removing Django, Python, ORM, serializers, views, and framework-specific conventions entirely.

The central idea would be:

> **Build applications by separating business behavior from technical infrastructure. Make the flow of data and decisions explicit, keep responsibilities cohesive, and organize the code around the domain rather than the framework.**

I think this is a much more valuable abstraction than simply reproducing the Django Styleguide in another language.

The two sources offer complementary perspectives:

- [HackSoft's Django Styleguide](https://github.com/HackSoftware/Django-Styleguide?utm_source=chatgpt.com) proposes an explicit organizational structure for business logic, data access, validation, and interfaces.
- [The Hacker News discussion](https://news.ycombinator.com/item?id=34337667&utm_source=chatgpt.com) challenges some of those boundaries, particularly where logic belongs, whether additional abstraction is worthwhile, and how much framework functionality should be reused.

The interesting part isn't deciding which side is right. It's extracting the architectural principles that survive those disagreements.

# **1. The fundamental architectural principles**

I would organize the resulting philosophy around the following principles.

## **1.1 Separation of concerns**

Each part of an application should have a clearly defined responsibility.

The most important distinction is between:

- **Business behavior:** What the application does.
- **Data management:** How information is stored, retrieved, and modified.
- **Interface delivery:** How external actors interact with the application.
- **Infrastructure:** How the application communicates with databases, queues, external services, and other systems.

Business behavior should not depend on the particular interface through which it is invoked.

For example, the same business operation should be usable from:

- An HTTP API.
- A command-line interface.
- A background worker.
- A scheduled process.
- An administrative interface.
- An event consumer.

Changing the delivery mechanism should not require rewriting the underlying business rules.

## **1.2 Explicit business operations**

Business operations should be represented as identifiable, independently understandable units.

An operation should communicate:

- What action is being performed.
- What information it requires.
- What business rules it enforces.
- What state it changes.
- What result it produces.
- What failures can occur.

Avoid hiding important business operations inside framework callbacks, lifecycle hooks, implicit middleware, or complicated inheritance hierarchies.

The objective is to make the application's behavior discoverable by reading its code.

## **1.3 Controlled data access**

Reading and modifying data are different responsibilities.

They have different requirements, optimization strategies, and failure characteristics.

**Data retrieval** should focus on:

- Selecting the necessary information.
- Applying filtering and ordering.
- Controlling relationships and joins.
- Avoiding unnecessary queries.
- Managing pagination.
- Optimizing data loading.

**State modification** should focus on:

- Enforcing business invariants.
- Applying state transitions.
- Maintaining consistency.
- Coordinating multiple changes.
- Handling transactions.
- Triggering necessary external effects.

This distinction is valuable even when both responsibilities ultimately use the same database.

## **1.4 Cohesive domain boundaries**

Code should be organized around meaningful business capabilities rather than arbitrary technical categories.

A domain should own its concepts, rules, and operations.

Other parts of the application should interact with it through intentional interfaces rather than depending on its internal implementation.

This reduces accidental coupling and makes future changes less expensive.

## **1.5 Explicit dependencies**

Dependencies should be visible rather than hidden.

A business operation should make it reasonably clear which external capabilities it requires.

For example:

- Persistence.
- Time.
- Identity.
- Payment processing.
- Notifications.
- External APIs.

This makes behavior easier to understand, test, replace, and reproduce.

## **1.6 Prefer composition over inheritance**

Reuse should generally come from composing small, independent capabilities.

Inheritance introduces relationships that can make behavior difficult to trace, especially when multiple layers of overrides, mixins, and implicit conventions accumulate.

Inheritance is not inherently bad, but it should represent a genuine conceptual relationship rather than serve as the default mechanism for code reuse.

# **2. Organizing application responsibilities**

I would translate the original styleguide into six conceptual areas.

**Interface / Delivery Layer**

HTTP, CLI, events, scheduled jobs, administration

**Application Layer**

Use cases, orchestration, business operations

**Domain Layer**

Rules, invariants, entities, value concepts

**Data Access Layer**

Queries, persistence, transactions

**Infrastructure Layer**

Databases, queues, external services, storage

These are conceptual boundaries, not necessarily six directories, packages, or independently deployable services.

### **A. Interface / Delivery**

Responsible for translating external requests into application operations.

Responsibilities:

- Input parsing.
- Authentication and authorization integration.
- Request validation.
- Response formatting.
- Protocol-specific error handling.
- Mapping external representations to internal inputs.

It should not become the primary location for business rules.

### **B. Application**

Responsible for coordinating business operations.

Responsibilities:

- Executing use cases.
- Coordinating domain behavior.
- Managing operation boundaries.
- Controlling transaction scope.
- Coordinating external dependencies.
- Defining operation outcomes.

This is where the application answers: _What needs to happen to accomplish this use case?_

### **C. Domain**

Responsible for the actual business meaning.

Responsibilities:

- Business rules.
- Invariants.
- State transitions.
- Domain calculations.
- Domain-specific validation.
- Policies and decisions.
- Relationships between business concepts.

The domain should not be forced to understand HTTP, serialization, database connection management, or framework lifecycle behavior.

### **D. Data Access**

Responsible for translating information requirements into persistence operations.

Responsibilities:

- Queries.
- Filtering.
- Projection.
- Persistence.
- Data loading strategies.
- Query optimization.
- Mapping stored representations into domain-compatible data.

This layer should provide an intentional interface rather than expose every internal persistence detail indiscriminately.

### **E. Infrastructure**

Responsible for technical implementations of external capabilities.

Responsibilities:

- Database drivers.
- Message brokers.
- Email providers.
- Payment integrations.
- File storage.
- External API clients.
- Observability integrations.

### **F. Shared Technical Capabilities**

Reusable technical functionality that does not belong to a particular business domain.

Examples:

- Logging.
- Configuration.
- Error primitives.
- Clock abstractions.
- Cryptographic utilities.
- Observability.
- Common serialization primitives.

An important distinction: shared code should not become a dumping ground for unrelated business logic.

# **3. Architectural rules worth preserving**

The most useful part of the original styleguide is not its directory structure. It is the reasoning behind where responsibilities belong.

I would formulate these as general rules.

| Responsibility        | Architectural rule                                                     |
| --------------------- | ---------------------------------------------------------------------- |
| Business logic        | Keep it independent of delivery mechanisms.                            |
| Queries               | Centralize complex and reusable data retrieval.                        |
| Mutations             | Represent meaningful state changes explicitly.                         |
| Validation            | Enforce rules at the appropriate domain and persistence boundaries.    |
| Models                | Represent meaningful domain concepts, not necessarily database tables. |
| External integrations | Isolate infrastructure-specific behavior.                              |
| Errors                | Define predictable and intentional failure semantics.                  |
| Configuration         | Centralize configuration and make environmental dependencies explicit. |
| Testing               | Test behavior at the lowest meaningful boundary.                       |
| Asynchronous work     | Treat background execution as another delivery mechanism.              |

A few additional principles deserve particular attention.

### **Validation at multiple boundaries**

Not all validation is the same.

I would distinguish:

1. **Input validation:** Is the incoming information structurally valid?
2. **Domain validation:** Does the information satisfy business rules?
3. **Persistence validation:** Can the resulting state be safely stored?
4. **Authorization validation:** Is the actor permitted to perform this operation?

These should not be conflated.

For example, a database constraint should protect an invariant even if data enters through a different application process.

The original styleguide explicitly recognizes this distinction between application-level validation and database-enforced constraints.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)

GitHub+1

### **Explicit error handling**

Errors should have predictable semantics.

I would establish distinctions between:

- Invalid input.
- Business rule violations.
- Missing resources.
- Unauthorized operations.
- Conflicting state.
- Infrastructure failures.
- Unexpected application failures.

The interface layer should translate internal failures into appropriate external representations.

The domain should not need to know whether an error eventually becomes an HTTP response, a CLI message, or a failed background job.

### **Testing as architectural verification**

Testing should verify more than individual functions.

It should verify:

- Domain invariants.
- Application workflows.
- Data access correctness.
- Transaction boundaries.
- Integration contracts.
- Error behavior.
- External side effects.

Prefer isolated tests when external infrastructure is unnecessary, and integration tests when the interaction between components is itself what needs verification.

# **4. What the Hacker News discussion gets right**

This is where I would be particularly careful not to turn the original styleguide into dogma.

The discussion raises several important architectural counterarguments.

[image](https://www.google.com/s2/favicons?domain=https://news.ycombinator.com&sz=32)

Hacker News+1

| Debate                                                                | My conclusion                                                                                      |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Should domain objects contain behavior?                               | Yes, when behavior genuinely belongs to that concept.                                              |
| Should all business logic live in services?                           | No. Complex workflows belong in application operations; intrinsic rules belong in domain concepts. |
| Should all database access go through selectors?                      | No. Centralize meaningful and complex queries, but avoid unnecessary abstraction.                  |
| Should data objects be completely separated from persistence objects? | Not necessarily. Introduce separate representations when they provide real benefits.               |
| Should inheritance be avoided?                                        | Prefer composition, but use inheritance where the relationship is legitimate.                      |
| Should frameworks be avoided?                                         | No. Reuse mature framework capabilities when they simplify rather than obscure behavior.           |

There are three particularly important lessons.

**First: Avoid abstraction for abstraction's sake.**

A selector that simply forwards an ORM call without adding a meaningful boundary may be unnecessary.

A repository that wraps an existing repository without adding value is equally unnecessary.

**Second: Domain logic and data models are not automatically the same thing.**

Sometimes a behavior belongs directly to an entity. Sometimes it involves multiple entities and belongs in a separate domain operation.

The distinction should be based on conceptual ownership, cohesion, dependencies, and complexity.

**Third: Performance is an architectural concern.**

A clean abstraction that accidentally introduces excessive database queries, unnecessary object conversions, or additional network round trips is not necessarily a better architecture.

The discussion around lazy queries, data transfer objects, and query optimization makes this especially clear.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://news.ycombinator.com&sz=32)

Hacker News+1

# **5. The principles I would turn into an actual engineering standard**

If I were creating a reusable, language-independent engineering guide from these sources, I would establish these rules:

1. Business behavior must be independent of delivery mechanisms.
2. Every business operation must have an identifiable entry point.
3. Domain rules must have an explicit conceptual owner.
4. Cross-domain workflows must not be arbitrarily assigned to individual data entities.
5. Read operations and state-changing operations should have distinguishable responsibilities.
6. Complex data retrieval should have intentional ownership and optimization.
7. Persistence constraints should protect critical data invariants.
8. External integrations must be isolated behind explicit contracts.
9. Dependencies should be visible and replaceable where practical.
10. Side effects should be explicit and observable.
11. Transactions should have clearly defined boundaries.
12. Errors should have consistent semantics.
13. Shared code should represent genuinely shared concepts.
14. Composition should be preferred over artificial inheritance.
15. Framework abstractions should be reused when their behavior is understood and appropriate.
16. Tests should verify behavior and architectural boundaries.
17. Architecture should evolve according to demonstrated complexity, not hypothetical future requirements.

# **6. What I would deliberately avoid**

There are some common traps when extracting this philosophy.

- **Service-layer obsession:** Not every function needs to become a service.
- **Repository obsession:** Not every data access operation needs a repository abstraction.
- **Over-engineered domain models:** Not every application needs elaborate domain entities and aggregates.
- **Artificial modularity:** Not every conceptual boundary needs its own package or deployable component.
- **Excessive DTOs:** Avoid translating between multiple representations without a concrete reason.
- **Abstraction leakage:** A supposedly framework-independent layer should not quietly depend on framework-specific behavior.
- **Premature distribution:** Separate processes and services introduce operational complexity and should not be the default.
- **Implicit execution:** Avoid hidden business workflows triggered by callbacks, events, hooks, or lifecycle mechanisms when explicit orchestration would be clearer.

# **7. My proposed name and definition**

I would call this:

**Pragmatic Application Architecture**

And define it as:

> A set of engineering principles for designing maintainable, testable, and evolvable software systems by organizing responsibilities around business capabilities, explicitly managing dependencies, separating business behavior from infrastructure, and minimizing unnecessary abstraction.
>
> The architecture should make the flow of information, decisions, state changes, and side effects understandable without requiring developers to understand every underlying framework or infrastructure detail.
>
> It is intentionally pragmatic: boundaries should exist where they provide meaningful improvements in cohesion, testability, maintainability, performance, or replaceability.

The most important qualification is that this is not a prescribed architecture. It is a collection of decision-making principles.

## **8. The conceptual reading list**

These resources would help develop the philosophy further.

[GitHub - ego/book-Pythonic-Application-Architecture-Patterns-for-Managing-Complexity: A Book about Pythonic Application Architecture Patterns for Managing Complexity. Cosmos is the Opposite of Chaos you see. O'R. wouldn't actually let us call it "Cosmic Python" tho. · GitHub](https://images.openai.com/static-rsc-4/b7eVN843lShaJLcC7tzndU-nbxnN59POTT5ITWpXc5YIOdEw57iPYXvUDqa6KjL0rGkqOHk1cU_VuKpVq577sA3WeydSA20iOWFdjAC3YX_sC71kUcq1NMmjj2fSublHPOG26929ujZ13TIXdi8nyQNkJLQyl0DL3A1eUJC5HR8?purpose=inline)

**Architecture Patterns with Python (Cosmic Python)**

Functional core, imperative shell, dependency inversion, repositories, and domain modeling.

[Read the book](https://www.cosmicpython.com/book/preface.html?utm_source=chatgpt.com)

[Clean Architecture: A Craftsman's Guide to Software Structure and Design | InformIT](https://images.openai.com/static-rsc-4/5CMHH_3h2KXbEMBco4NpMqnkMSyYt8Kn3EGcg93j1w_Og9Z4BPkYV9QMMDiZFl1BW2ekzJAOnecpC7p0A2cGCdbocIhdnPG2H6nd1RkoIEHwsMakdBq-9ja9Af1e2_lUfjN-Y8p-OmcLUVd_C9dNEkkIXXeMeqzGdx7c2FHaAAc?purpose=inline)

**Clean Architecture**

Dependency direction, boundaries, use cases, and separation of concerns.

[Domain Driven Design Distilled | 9780134434421 | Vaughn Vernon | Boeken | bol](https://images.openai.com/static-rsc-4/FBfCjYA2NHflKIxHeVkmkczbDhr_lRHqQKnhlvXB7JainvvwREh18tdSxbN8fF0Xo2g3x4Lzc4mn3x8GP9N4Tamo8AOMFeuvatE2iqgRVyIgiJToPjnsKP-ducU1wTRXH0U-yyk5iO8ulGdACf7y7m_GEYiPAHr49z5NIpTRsKg?purpose=inline)

**Domain-Driven Design Distilled**

Business capabilities, bounded contexts, domain boundaries, and ubiquitous language.

[A Philosophy of Software Design | bol](https://images.openai.com/static-rsc-4/rFuO1Kq2g_rjqXSuUPn0kq8LTjK4rQLARLavswJI7uq2qz3vLObYGKDeKBbREcsEXhdtaPFnQV21z9-fn4N4npGiqn0b3_bVcfhy7jQ9jehuxeFwgSR6ZzZQoHC6-12Lcnx2HDikW1BfC6xVEahXW7lrXHdmN__jnHLvGXVnwsI?purpose=inline)

**A Philosophy of Software Design**

Complexity management, information hiding, deep modules, and interface design.

## **Final assessment**

I think the strongest synthesis is this:

**HackSoft provides a practical organizational model. The Hacker News discussion provides the necessary skepticism against treating that model as universal truth.**

Combining them produces something more useful than a framework-specific styleguide:

- Explicit business operations.
- Cohesive domain ownership.
- Intentional data access.
- Clear infrastructure boundaries.
- Predictable side effects.
- Testable behavior.
- Minimal, justified abstractions.

And one principle should govern all the others:

> **Architecture exists to manage complexity, not to demonstrate architectural sophistication.**

That is the principle I would put at the very beginning of the resulting document.
