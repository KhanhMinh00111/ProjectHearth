# TECHNOLOGY DECISIONS

Document ID: ARCH-001

Version: 1.0.0

Status: Frozen

Owner: Technical Director

Last Updated: YYYY-MM-DD

---

# PURPOSE

This document defines the core technology decisions for the project.

These decisions establish the technical foundation on which the entire codebase will be built.

All architecture documents, implementation details, and technical specifications must comply with this document.

Technology decisions are considered stable.

Changing a technology decision requires an Architecture Decision Record (ADR).

---

# DECISION PRINCIPLES

Technology selections must prioritize:

1. Long-term maintainability
2. Team productivity
3. AI readability
4. Stability
5. Performance
6. Community support
7. Documentation quality

Newest technology is not automatically the best technology.

---

# TECH-001

Topic

Game Engine

Decision

Unity 6 LTS

Status

Accepted

Reason

• Long-term support
• Excellent 2D tooling
• Mature ecosystem
• Strong AI familiarity
• Large documentation base

Alternatives Considered

Godot

Unreal Engine

Consequence

The entire project targets Unity 6 LTS.

---

# TECH-002

Topic

Rendering Pipeline

Decision

Universal Render Pipeline (URP)

Status

Accepted

Reason

• 2D Lights
• Better performance
• Shader Graph support
• Modern rendering pipeline

Alternatives

Built-in RP

HDRP

Consequence

All rendering systems assume URP.

---

# TECH-003

Topic

Programming Language

Decision

C#

Version

Latest supported by Unity LTS.

Status

Accepted

---

# TECH-004

Topic

Input System

Decision

Unity Input System

Status

Accepted

Reason

Modern input abstraction.

Supports keyboard, controller and future expansion.

Alternatives

Legacy Input Manager

---

# TECH-005

Topic

Scene Management

Decision

Unity Scene Management

Loading Strategy

Additive Scene Loading

Status

Accepted

Reason

Improves scalability.

Supports streaming.

Supports future world expansion.

---

# TECH-006

Topic

Animation

Decision

Unity Animator Controller

Status

Accepted

Reason

Native Unity solution.

Well understood.

Easy for AI to maintain.

Future ADR may replace with Animancer if necessary.

---

# TECH-007

Topic

Tween Library

Decision

DOTween

Status

Accepted

Reason

Industry standard.

Excellent documentation.

Minimal overhead.

---

# TECH-008

Topic

Dependency Injection

Decision

No DI Framework in Version 1.0

Status

Accepted

Reason

The project remains small during early development.

Manual dependency management provides lower complexity.

Future ADR may introduce VContainer if justified.

---

# TECH-009

Topic

Architecture Style

Decision

Clean Architecture adapted for Unity

Layers

Domain

Application

Presentation

Infrastructure

Engine

Status

Accepted

---

# TECH-010

Topic

Game Data

Decision

ScriptableObject

Status

Accepted

Reason

Native Unity workflow.

Inspector support.

Easy balancing.

Excellent AI compatibility.

---

# TECH-011

Topic

Runtime Save Data

Decision

JSON Serialization

Status

Accepted

Reason

Readable.

Debuggable.

Versionable.

Supports migration.

Future optimization possible.

---

# TECH-012

Topic

Configuration Data

Decision

ScriptableObject

Status

Accepted

---

# TECH-013

Topic

Asset Loading

Decision

Addressables

Status

Accepted

Reason

Scalable asset management.

Future DLC support.

Memory optimization.

---

# TECH-014

Topic

Localization

Decision

Unity Localization Package

Status

Accepted

Reason

Official package.

Future multi-language support.

---

# TECH-015

Topic

Audio

Decision

Unity Audio System

Status

Accepted

Reason

Simple.

Sufficient for Version 1.0.

Future ADR may introduce FMOD.

---

# TECH-016

Topic

Async Programming

Decision

Coroutine First

Status

Accepted

Reason

Native.

Simple.

Widely understood.

Future ADR may introduce UniTask.

---

# TECH-017

Topic

UI Framework

Decision

uGUI

Status

Accepted

Reason

Mature.

Excellent documentation.

Better AI familiarity.

Future migration to UI Toolkit is possible.

---

# TECH-018

Topic

Camera

Decision

Cinemachine

Status

Accepted

---

# TECH-019

Topic

Lighting

Decision

Unity 2D Lights

Status

Accepted

---

# TECH-020

Topic

Tilemap

Decision

Unity Tilemap System

Status

Accepted

---

# TECH-021

Topic

Testing

Decision

Unity Test Framework

Status

Accepted

---

# TECH-022

Topic

Version Control

Decision

Git

Git LFS enabled

Status

Accepted

---

# TECH-023

Topic

Package Management

Decision

Unity Package Manager

Status

Accepted

---

# TECH-024

Topic

Logging

Decision

Unity Debug + Project Logger

Status

Accepted

Future

Custom Logger.

---

# TECH-025

Topic

Build Target

Decision

Windows 64-bit

Primary Platform

Steam

Status

Accepted

---

# TECHNOLOGY MATURITY POLICY

Approved technologies should remain stable.

Do not replace technologies without measurable benefits.

Every technology replacement requires:

• ADR
• Migration Plan
• Risk Assessment
• Human Approval

---

# REJECTED TECHNOLOGIES

The following technologies are intentionally excluded from Version 1.0:

• ECS
• DOTS
• HDRP
• Zenject
• FMOD
• UniTask
• Multiplayer Frameworks
• Mirror
• Netcode for GameObjects
• PlayFab
• Photon

Reason

Avoid unnecessary complexity during early development.

---

# REVIEW POLICY

Technology decisions should be reviewed only:

• Before Alpha
• Before Early Access
• Before Major Releases

Routine feature development must not modify this document.

---

# RELATED DOCUMENTS

FOUNDATION-001

AI-001

AI-002

AI-003

PROJECT_ARCHITECTURE

ADR

---

# CHANGE POLICY

This document is frozen.

Technology changes require:

Architecture Review

ADR

Human Approval

---

# END OF DOCUMENT