# README Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a concise Chinese README for the `agent-app-delivery` Codex skill.

**Architecture:** The repository remains a single-skill package. `README.md` is reader-facing documentation, while `SKILL.md` remains the machine-readable skill entrypoint.

**Tech Stack:** Markdown, Git, GitHub.

## Global Constraints

- README uses Chinese only.
- Include purpose, scope, core workflow, acceptance standards, installation/use, and file description.
- Do not add a license, contributor guide, English copy, or dependencies.

---

### Task 1: Publish repository README

**Files:**
- Create: `README.md`
- Inspect: `SKILL.md`

**Interfaces:**
- Consumes: The task-contract, delivery-loop, and acceptance rules in `SKILL.md`.
- Produces: A GitHub-rendered Chinese landing page for repository visitors.

- [ ] **Step 1: Define the README content contract**

The document must include headings `简介`、`适用范围`、`核心流程`、`验收标准`、`安装与使用` and `文件说明`, and identify `SKILL.md` as the core file.

- [ ] **Step 2: Verify README.md does not yet exist**

Run: `Test-Path -LiteralPath README.md`

Expected: `False`.

- [ ] **Step 3: Create README.md with the approved Chinese structure**

Explain the skill's purpose, supported and excluded use cases, five-step delivery workflow, acceptance expectations for websites/programs/Agent workflows, Codex installation and invocation, and the role of `SKILL.md`. Do not alter `SKILL.md`.

- [ ] **Step 4: Verify the content contract and Markdown quality**

Run: `rg -n '^## (简介|适用范围|核心流程|验收标准|安装与使用|文件说明)$|SKILL.md' README.md; git diff --check`

Expected: Every heading and `SKILL.md` reference appears, with no whitespace errors or unfinished placeholders.

- [ ] **Step 5: Commit and push**

Run: `git add README.md && git commit -m "Add Chinese README" && git push`

Expected: `main` and `origin/main` point to the new commit.
