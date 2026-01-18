# Revamp Plan Skill

A productivity skill for automatically generating clean, reusable implementation plans from your current coding session.

## Overview

`revamp-plan` analyzes your active conversation history to extract the "golden path" of an implementation. It strips away trial-and-error, dead ends, and debugging chatter to produce a concise, step-by-step guide.

## Features

- **Automated Summarization**: Converts chat history into structured markdown.
- **Smart Naming**: Auto-generates kebab-case filenames based on the session goal (e.g., `add-auth-feature.md`).
- **Organized Storage**: Saves all plans to a local `.scratchpad/` directory in your project root.
- **Clean Format**: Produces plans with Prerequisites, Steps, and Verification sections.

## Usage

You can invoke this skill at any point during or after a session:

```bash
/revamp-plan
```

Or simply ask the agent:

> "Save this implementation plan."
> "Generate a revamp plan for what we just did."

## Output

The skill creates files in:

```
<project-root>/.scratchpad/<feature-name>.md
```

### Example Output

If you spent a session building a login form, the output might look like `.scratchpad/implement-login-form.md`:

```markdown
# Implementation Plan: Implement Login Form

**Date:** 2026-01-18

## 1. Overview

Create a responsive login component with validation.

## 2. Prerequisites

- React installed
- Tailwind CSS configured

## 3. Implementation Steps

### Step 1: Create Component

...
```

## Installation

```bash
npx add-skill hoaxduong/ai-tooling -s revamp-plan
```
