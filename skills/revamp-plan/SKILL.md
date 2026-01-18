---
name: revamp-plan
description: Analyze current session context and generate a refined implementation plan saved to .scratchpad/
license: MIT
metadata:
  category: productivity
  workflow: planning
---

## Purpose

Transform the current session's conversation and context into a clean, reusable implementation plan. This skill strips out trial-and-error, retaining only the effective steps to replicate the result or document the work.

## Instructions

1.  **Analyze Context**: Review the entire conversation history of the current session.
2.  **Identify Goal**: Determine the primary goal or feature implemented (e.g., "Add Dark Mode", "Fix Login Bug").
3.  **Generate Filename**: Convert the goal into a concise kebab-case filename (e.g., "add-dark-mode" -> `add-dark-mode.md`).
4.  **Synthesize Plan**:
    - Extract the final, working implementation steps.
    - Discard failed attempts or dead ends.
    - Organize steps logically (Prerequisites -> Core Changes -> Verification).
5.  **Prepare Output**:
    - Ensure the directory `.scratchpad/` exists in the current working directory.
    - Construct the file path: `.scratchpad/<generated-name>.md`.
6.  **Save**: Write the plan to the file using the `write` tool.

## Output File Format

The generated markdown file should follow this structure:

````markdown
# Implementation Plan: [Goal Name]

**Date:** [Current Date]
**Source:** [Session Summary/Context]

## 1. Overview

Brief summary of what this plan achieves.

## 2. Prerequisites

- Required tools, dependencies, or initial state.

## 3. Implementation Steps

### Step 1: [Action Name]

- **Description**: What to do.
- **Files**: [List of files to create/edit]
- **Code/Commands**:
  ```bash
  # Example command
  ```

### Step 2: [Action Name]

...

## 4. Verification

- How to test that the implementation was successful.

## 5. Notes & Gotchas

- Specific details or edge cases discovered during the original session.
````

## When to Use

Invoke this skill when you have completed a task or reached a milestone and want to:

- Document the "clean path" to the solution.
- Save the plan for future reference.
- Share the implementation steps with others.
