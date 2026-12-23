# 🛠️ Dev Toolchain

Dev Toolchain is a collection of reusable skills for AI coding agents. Each skill captures how to handle a recurring engineering task, so you can reuse the same review checklist, test conventions, or decision template across projects.

The skills follow the [Agent Skills specification](https://agentskills.io/specification). Open any linked `SKILL.md` to see what information the agent needs, what it checks, and what it produces.

## Available skills

### 📐 Architecture & planning

| Skill | Purpose | Expected Output |
| --- | --- | --- |
| [`plan-gen`](plan-gen/SKILL.md) | Break a feature into sequential pull requests | `PLAN-[TASK].md` |
| [`adr-gen`](adr-gen/SKILL.md) | Document a decision, alternatives, and trade-offs | Architecture decision record |

### 🧪 Quality & testing

| Skill | Purpose | Expected Output |
| --- | --- | --- |
| [`tests-gen`](tests-gen/SKILL.md) | Scaffold table-driven tests for Go, TypeScript, Python, or Rust | Unit test files |
| [`fresh-eye`](fresh-eye/SKILL.md) | Check staged and unstaged changes for bugs and missing tests | Findings in the session |

### 🚀 Delivery & review

| Skill | Purpose | Expected Output |
| --- | --- | --- |
| [`prepare-commit`](prepare-commit/SKILL.md) | Check staging and draft a commit message | `commit.md` |
| [`pr-review`](pr-review/SKILL.md) | Review a branch against its base and run build and test checks | PR review report |
| [`work-log-gen`](work-log-gen/SKILL.md) | Track contributions, pull requests, and decisions | Updated work log |

### 🔍 Operations & incident response

| Skill | Purpose | Expected Output |
| --- | --- | --- |
| [`triage-gen`](triage-gen/SKILL.md) | Track reproduction steps, the fix, and verification | `issue-[num].md` |
| [`rca-gen`](rca-gen/SKILL.md) | Document an incident timeline, causes, and preventive actions | Root cause analysis |

## Example workflow

Suppose issue #42 reports that a password reset link still works after it expires. You can use these prompts at different points in the investigation.

### Reproduce the bug

> Use `triage-gen` for issue #42. Record how to reproduce the failure and what should happen when the link expires.

### Cover the boundary

> Use `tests-gen` on the token validator. Add cases for one second before expiry, exactly at expiry, and one second after. The token should be invalid at expiry.

### Review the fix

> Use `fresh-eye` to check whether the fix matches those cases and whether the tests could fail intermittently because they depend on the system clock.
