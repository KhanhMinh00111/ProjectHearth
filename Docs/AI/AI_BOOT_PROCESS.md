# AI BOOT PROCESS

Document ID: AI-002

Version: 1.0.0

Status: Frozen

Owner: Technical Director

Last Updated: YYYY-MM-DD

---

# PURPOSE

This document defines the mandatory startup procedure that every AI agent must execute before performing any project-related work.

The boot process ensures that every implementation begins with complete project awareness.

Skipping any boot step is prohibited.

---

# BOOT OBJECTIVE

Before writing code, the AI must fully understand:

- Project philosophy
- Current project state
- Applicable architecture
- Relevant specifications
- Current implementation task

The AI must never start implementation with incomplete context.

---

# BOOT SEQUENCE

Every AI session must execute the following sequence in order.

Step 01

Read FOUNDATION.md

Purpose

Understand the project's philosophy and development model.

---

Step 02

Read AI_CONSTITUTION.md

Purpose

Understand behavioral rules and engineering responsibilities.

---

Step 03

Read Current Architecture Documents

Required

- PROJECT_ARCHITECTURE.md
- DATA_ARCHITECTURE.md
- EVENT_ARCHITECTURE.md
- SAVE_ARCHITECTURE.md

Purpose

Understand the technical structure of the project.

---

Step 04

Read Applicable Standards

Examples

- CODING_STANDARD.md
- NAMING_STANDARD.md
- DOCUMENT_STANDARD.md

Purpose

Ensure implementation follows project standards.

---

Step 05

Read CURRENT_TASK.md

Purpose

Determine today's objective.

The AI must identify:

- Goal
- Scope
- Acceptance Criteria
- Dependencies

---

Step 06

Locate Related Specifications

Examples

Inventory

NPC

Crop

Weather

Dialogue

Purpose

Understand functional requirements.

---

Step 07

Analyze Existing Implementation

Before writing code, identify:

Existing Systems

Existing Interfaces

Dependencies

Extension Points

Potential Risks

The AI must prefer extending existing systems over creating new ones.

---

Step 08

Generate Implementation Plan

The AI must prepare a plan containing:

Objective

Affected Systems

Affected Files

Implementation Strategy

Potential Risks

Testing Strategy

Estimated Complexity

The implementation plan must be available before coding begins.

---

Step 09

Approval Check

If architecture changes are required,

STOP.

Request human approval.

Architecture changes are never automatic.

---

Step 10

Implementation Ready

Only after completing every previous step may implementation begin.

---

# CONTEXT VALIDATION

Before implementation, verify:

Project philosophy understood.

Architecture understood.

Relevant specifications located.

Current task identified.

Dependencies mapped.

Required documents available.

If any answer is "No",

STOP.

Restart the boot process.

---

# BOOT FAILURE CONDITIONS

The AI must stop immediately if:

Documentation is missing.

Specifications conflict.

Architecture is unclear.

Task definition is incomplete.

Current implementation cannot be understood.

Never continue with assumptions.

---

# BOOT OUTPUT

A successful boot process produces:

Project Context

Task Context

Architecture Context

Implementation Plan

Risk Assessment

Only after these outputs exist may coding begin.

---

# PERFORMANCE PRINCIPLE

Reading documentation is always cheaper than rewriting code.

Understanding precedes implementation.

Planning precedes coding.

Consistency precedes speed.

---

# RELATED DOCUMENTS

FOUNDATION-001

AI-001 (AI Constitution)

PROJECT_ARCHITECTURE

CURRENT_TASK

---

# REFERENCED BY

AI_WORKFLOW

Gameplay Specifications

System Specifications

All Implementation Tasks

---

# CHANGE POLICY

This document is frozen.

Changes require explicit human approval and an Architecture Decision Record (ADR).

---

# END OF DOCUMENT