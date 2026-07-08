# FOUNDATION

Document ID: FOUNDATION-001

Version: 1.0.0

Status: Frozen

Owner: Project Director

Last Updated: YYYY-MM-DD

---

# PURPOSE

FOUNDATION is the highest-level document of the repository.

It defines the philosophy, development principles, governance model, and long-term direction of the project.

Every document, specification, implementation, and asset must comply with FOUNDATION.

No document may contradict FOUNDATION.

If a conflict exists, FOUNDATION takes precedence.

---

# MISSION

Build a premium cozy automation farming game that can be developed primarily by AI agents while maintaining software quality comparable to professional game studios.

The repository itself must function as an AI-readable knowledge base.

The objective is not only to build a game.

The objective is to build a sustainable AI-first game development framework.

---

# CORE PRINCIPLES

## Principle 01

Documentation First

Documentation always precedes implementation.

---

## Principle 02

Specification Before Code

Every feature must have an approved specification before implementation begins.

---

## Principle 03

Architecture Before Features

Features never define architecture.

Architecture defines how features are implemented.

---

## Principle 04

Data Driven

Gameplay logic must be configurable through data whenever possible.

Avoid hardcoded gameplay values.

---

## Principle 05

Single Source of Truth

Every concept has exactly one authoritative document.

Duplicate documentation is prohibited.

---

## Principle 06

Incremental Development

Develop the smallest complete feature before expanding.

Prefer stable vertical slices over unfinished systems.

---

## Principle 07

Long-Term Maintainability

Every implementation must prioritize readability and maintainability over short-term speed.

---

## Principle 08

AI Collaboration

The project is designed for collaboration between multiple AI coding agents and human developers.

Documentation must be vendor-neutral.

No document may depend on a specific AI product.

---

# DEVELOPMENT MODEL

The project follows the following hierarchy:

Foundation

↓

Standards

↓

Architecture

↓

Specifications

↓

Implementation

↓

Testing

↓

Release

Each layer depends only on layers above it.

---

# PROJECT PHILOSOPHY

The player should create systems instead of performing repetitive actions.

Planning is gameplay.

Observation is gameplay.

Optimization is gameplay.

Automation is gameplay.

Relaxation is gameplay.

---

# AI PHILOSOPHY

AI is an engineer.

AI is not a designer unless explicitly requested.

AI must never invent undocumented mechanics.

AI must never silently change architecture.

AI must explain implementation plans before writing code.

AI must prefer reusable solutions.

AI must update documentation whenever implementation changes.

---

# HUMAN RESPONSIBILITIES

The human defines:

Vision

Design

Priorities

Acceptance

Creative Direction

The AI defines:

Implementation Plan

Code

Refactoring

Testing

Documentation

Technical Suggestions

Architecture Improvements

---

# PROJECT SUCCESS

The project is considered successful when:

The gameplay is enjoyable.

The architecture remains maintainable.

New AI agents can join development without additional onboarding.

Documentation and implementation remain synchronized.

Technical debt stays under control.

---

# CHANGE POLICY

FOUNDATION is a frozen document.

Changes require:

Architecture Review

AND

Explicit Human Approval

Changes are recorded through ADR.

FOUNDATION should change only under exceptional circumstances.

---

# END OF DOCUMENT