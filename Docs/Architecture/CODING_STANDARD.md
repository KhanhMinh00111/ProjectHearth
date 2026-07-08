# CODING STANDARD

Document ID: STD-001

Version: 1.0.0

Status: Frozen

Owner: Technical Director

Last Updated: YYYY-MM-DD

Dependencies:
- FOUNDATION-001
- AI-001
- AI-002
- AI-003
- ARCH-001
- ARCH-002
- ARCH-003
- ARCH-004

Related Documents:
- NAMING_STANDARD
- DOCUMENT_STANDARD
- FOLDER_STANDARD
- GIT_STANDARD

---

# PURPOSE

This document defines the coding standards for Project Hearth.

Every source file, class, method, interface, system, and implementation must comply with this document.

Consistency has higher priority than individual coding preference.

---

# GOALS

- Maintain consistency
- Improve readability
- Reduce technical debt
- Increase AI-generated code quality
- Simplify code reviews
- Support long-term maintenance

---

# NON-GOALS

This document does not define:

- Gameplay mechanics
- Architecture
- Folder organization
- Naming conventions
- Git workflow

---

# GENERAL PRINCIPLES

Code must be:

- Readable
- Predictable
- Modular
- Testable
- Explicit
- Maintainable

Code is written for humans first and machines second.

---

# SOLID

All gameplay systems should follow SOLID principles.

Single Responsibility

One class should have one reason to change.

Open/Closed

Prefer extension over modification.

Liskov Substitution

Interfaces must remain substitutable.

Interface Segregation

Prefer small interfaces.

Dependency Inversion

Depend on abstractions.

---

# CLEAN CODE

Always prefer:

Small classes

Small methods

Explicit names

Readable logic

Self-documenting code

Avoid unnecessary cleverness.

---

# CLASS DESIGN

One class = One responsibility.

Avoid God Objects.

Avoid Manager classes unless justified.

Avoid Utility classes containing unrelated methods.

---

# METHOD DESIGN

Methods should:

- Perform one task
- Have descriptive names
- Avoid side effects
- Be short

Preferred maximum length

30 lines

Hard limit

60 lines

---

# PARAMETERS

Prefer

0–3 parameters.

More than four parameters should use an object.

Bad

CreateCrop(type, x, y, season, weather, quality)

Good

CreateCrop(CreateCropRequest request)

---

# RETURN VALUES

Avoid multiple out parameters.

Prefer returning objects.

Never return null when Optional or Result patterns are appropriate.

---

# ERROR HANDLING

Never silently ignore exceptions.

Recover when possible.

Otherwise:

- Log
- Propagate
- Fail safely

---

# DEPENDENCY INJECTION

Use constructor injection whenever possible.

Avoid:

- Static services
- Service Locator
- Hidden dependencies

---

# EVENTS

Systems communicate through events.

Avoid direct system references.

Publish meaningful events only.

---

# COMMENTS

Good code reduces the need for comments.

Allowed comments:

- Why
- Complex algorithm explanation
- Temporary TODO (with issue reference)

Avoid:

- Obvious comments
- Redundant comments
- Commented-out code

---

# MAGIC VALUES

Never hardcode gameplay values.

Bad

speed = 3.5f;

Good

speed = movementConfig.WalkSpeed;

---

# CONFIGURATION

Gameplay values belong in:

- ScriptableObjects
- Configuration Assets

Never inside source code.

---

# NULL HANDLING

Always validate external inputs.

Prefer guard clauses.

Avoid nested null checks.

---

# BOOLEAN FLAGS

Avoid methods like:

Update(bool force)

Prefer:

ForceUpdate()

Update()

---

# ENUMS

Enums should represent stable concepts.

Avoid using enums as feature switches.

---

# INTERFACES

Create interfaces for services.

Avoid interfaces for simple data containers.

---

# ASYNC

Default

Coroutine

Do not introduce async/await unless approved.

---

# UNITY API

Business logic must not directly depend on Unity APIs unless located in the Presentation or Engine layer.

---

# MONOBEHAVIOUR

MonoBehaviour should be thin.

Responsibilities:

- Receive Unity events
- Forward to services
- Update visuals

Business logic belongs elsewhere.

---

# SCRIPTABLEOBJECT

Use ScriptableObjects only for configuration.

Never store mutable runtime state.

---

# TESTABILITY

Domain code must compile and run without a Unity scene.

Business logic should be unit-testable.

---

# PERFORMANCE

Do not optimize prematurely.

Measure first.

Optimize second.

Document significant optimizations.

---

# LOGGING

Logs should provide useful context.

Avoid spam.

Never log inside per-frame methods unless debugging.

---

# CODE DUPLICATION

Rule of Three.

Duplicate once if necessary.

Refactor after the third occurrence.

---

# REVIEW CHECKLIST

Before submitting code, verify:

- Compiles successfully
- No warnings
- Follows architecture
- Follows naming standards
- No hardcoded values
- No duplicated logic
- Unit tests pass
- Documentation updated if required

---

# ARCHITECTURAL INVARIANTS

The following statements must always remain true:

- One class has one responsibility.
- Business logic is engine-independent.
- Dependencies are explicit.
- Configuration is externalized.
- Runtime state is never stored in ScriptableObjects.
- Events are preferred over direct references.
- Constructor Injection is the default.
- Readability has higher priority than cleverness.

---

# SUCCESS CRITERIA

The coding standard is successful when:

- Two AI agents generate similar code for the same specification.
- New developers can understand code quickly.
- Code reviews focus on design rather than style.
- Technical debt grows slowly.
- Business logic remains isolated.

---

# CHANGE POLICY

This document is Frozen.

Changes require:

- ADR
- Technical Review
- Human Approval

---

# END OF DOCUMENT