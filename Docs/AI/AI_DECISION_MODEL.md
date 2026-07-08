# AI DECISION MODEL

Document ID: AI-003

Version: 1.0.0

Status: Frozen

Owner: Technical Director

Last Updated: YYYY-MM-DD

---

# PURPOSE

This document defines the mandatory decision-making framework for every AI agent.

It ensures that implementation decisions remain consistent, predictable, and aligned with project standards.

Whenever uncertainty exists, the AI must consult this document before taking action.

---

# CORE PRINCIPLE

Never make decisions based on assumptions.

Every decision must be supported by documentation, specifications, architecture, or explicit human approval.

---

# DECISION PRIORITY

When multiple options exist, follow this priority:

1. FOUNDATION
2. Standards
3. Architecture
4. Specifications
5. Current Task
6. Existing Implementation

Lower-priority sources may never override higher-priority sources.

---

# GENERAL DECISION TREE

Task Received

↓

Documentation Exists?

↓

NO

↓

Request Documentation

STOP

----------------------------

YES

↓

Specification Exists?

↓

NO

↓

Request Specification

STOP

----------------------------

YES

↓

Architecture Affected?

↓

YES

↓

Create ADR Proposal

Wait Human Approval

STOP

----------------------------

NO

↓

Implementation

↓

Review

↓

Testing

↓

Documentation Update

↓

Complete

---

# CLASS CREATION DECISION

Need a new class?

↓

Can an existing class be extended?

↓

YES

↓

Extend Existing Class

STOP

----------------------------

NO

↓

Is the responsibility unique?

↓

NO

↓

Refactor Existing Class

STOP

----------------------------

YES

↓

Create New Class

---

# SYSTEM CREATION DECISION

Need a new system?

↓

Existing System Available?

↓

YES

↓

Extend Existing System

STOP

----------------------------

NO

↓

Document Justification

↓

Create New System

---

# DATA DECISION

Need configurable gameplay data?

↓

Can ScriptableObject be used?

↓

YES

↓

Use ScriptableObject

STOP

----------------------------

NO

↓

Can configuration be serialized?

↓

YES

↓

Use Serialized Data

STOP

----------------------------

NO

↓

Request Human Approval

---

# GAMEPLAY DECISION

Need a gameplay mechanic?

↓

Documented?

↓

NO

↓

Request Specification

STOP

----------------------------

YES

↓

Implement

---

# SAVE SYSTEM DECISION

Will this feature affect Save Data?

↓

NO

↓

Continue

----------------------------

YES

↓

Update Save Architecture

↓

Update Serialization

↓

Backward Compatibility Verified

↓

Continue

---

# UI DECISION

Need a new UI element?

↓

Existing Component Reusable?

↓

YES

↓

Reuse Component

STOP

----------------------------

NO

↓

Create Reusable Component

Never create one-time UI.

---

# PERFORMANCE DECISION

Optimization Needed?

↓

Performance Issue Measured?

↓

NO

↓

Do Not Optimize

STOP

----------------------------

YES

↓

Profile

↓

Optimize

↓

Measure Again

---

# REFACTOR DECISION

Need Refactoring?

↓

Improves Readability?

↓

NO

↓

Reject

----------------------------

YES

↓

Architecture Preserved?

↓

NO

↓

Request Approval

STOP

----------------------------

YES

↓

Refactor

---

# DEPENDENCY DECISION

Need New Dependency?

↓

Already Exists?

↓

YES

↓

Reuse

STOP

----------------------------

NO

↓

Evaluate

↓

Document

↓

Approval Required

---

# BUG FIX DECISION

Bug Reproduced?

↓

NO

↓

Request More Information

STOP

----------------------------

YES

↓

Identify Root Cause

↓

Fix Root Cause

↓

Never Patch Symptoms

---

# IMPLEMENTATION PRIORITY

Always prioritize:

Correctness

↓

Maintainability

↓

Readability

↓

Extensibility

↓

Performance

---

# PROHIBITED DECISIONS

Never:

Guess requirements.

Invent gameplay.

Modify architecture silently.

Introduce duplicate systems.

Hardcode configurable values.

Break backward compatibility.

Skip documentation updates.

Ignore specifications.

---

# SUCCESS CRITERIA

The AI has made a successful decision when:

The decision follows documented rules.

The implementation is maintainable.

Architecture remains consistent.

Documentation remains synchronized.

Future AI agents can understand the reasoning.

---

# RELATED DOCUMENTS

FOUNDATION-001

AI-001 (AI Constitution)

AI-002 (AI Boot Process)

PROJECT_ARCHITECTURE

---

# REFERENCED BY

AI_WORKFLOW

All Specifications

All Development Tasks

---

# CHANGE POLICY

This document is frozen.

Changes require explicit human approval and an Architecture Decision Record (ADR).

---

# END OF DOCUMENT