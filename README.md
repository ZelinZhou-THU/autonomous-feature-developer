[![中文版](https://img.shields.io/badge/Language-中文-blue)](README_zh.md)

# Autonomous Feature Developer

An autonomous skill that implements new features in webapp projects with minimal user intervention. Follows a full lifecycle: requirement analysis, planning, implementation, testing, debugging, iteration, and delivery with development report.

## Features

- **Automated Implementation**: From requirement to production-ready code with minimal user intervention
- **Full Testing Pipeline**: Frontend (Playwright), Backend API, and LLM integration testing
- **Intelligent Debugging**: Automatic error diagnosis and iterative fixes
- **Quality Gates**: Code review and verification before delivery
- **Development Report**: Comprehensive documentation of what was built and how

## Architecture

```
User Requirement → Master analyzes & plans → Subagent executes tasks
                  → Master reviews results → Iterate until quality
                  → Final verification → Deliver report
```

## Installation

1. Ensure you have `opencode` installed
2. Install the `superpowers` skill package (this skill depends on it):
   ```
   # Follow instructions at https://github.com/obra/superpowers
   ```
3. Copy this skill to your `.opencode/skills/` directory:
   ```bash
   git clone https://github.com/ZelinZhou-THU/autonomous-feature-developer.git
   mv autonomous-feature-developer ~/.opencode/skills/
   ```

## Usage

When you need to add a new feature to your webapp project, simply describe what you want:

> "I want to add a user profile page with avatar upload and editing capabilities"

The skill will automatically:
1. Clarify requirements if needed
2. Create an implementation plan
3. Execute tasks using subagents
4. Run tests and debug issues
5. Iterate until quality standards are met
6. Deliver a complete feature with development report

## Skill Dependencies

This skill requires the following sub-skills from the `superpowers` package:

- `brainstorming` - Requirement clarification
- `writing-plans` - Implementation planning
- `subagent-driven-development` - Task execution
- `test-driven-development` - Test-first implementation
- `webapp-testing` - Playwright-based frontend testing
- `systematic-debugging` - Error diagnosis and fixes
- `requesting-code-review` - Code quality review
- `verification-before-completion` - Final verification

## Decision Boundaries

**User intervention required for:**
- Architecture decisions (component connections, design patterns)
- System-level operations (file permissions, environment setup)
- Data security decisions (API keys, sensitive data)
- Third-party service configuration

**Automated (no user intervention):**
- Implementation details
- Test scenarios and edge cases
- Bug diagnosis and fixes
- UI/UX refinements within existing patterns

## Supported Project Types

- FastAPI + native JavaScript webapps
- Playwright for frontend testing

Adaptable to other tech stacks with minor configuration.

## License

Apache 2.0