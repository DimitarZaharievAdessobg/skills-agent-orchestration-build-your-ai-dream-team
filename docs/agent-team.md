# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard team.

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Research the repository and requirements, identify dependencies and edge cases, and produce an ordered implementation plan with clear file ownership and validation expectations. The Planner does not write code.
- **Definition:** [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Define the dashboard's UI/UX, accessibility, visual hierarchy, responsive behavior, and interaction flow. For Project Pulse, the Designer creates a polished frontend with project cards, status badges, priority treatment, and consistent visual affordances.
- **Definition:** [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implement the approved code and configuration with clear structure, explicit errors, testable behavior, and repository-consistent patterns. The Coder also handles the runnable app setup assigned for Project Pulse, including launch configuration when needed.
- **Definition:** [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md)

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinate the Planner, Designer, and Coder. The Orchestrator converts the implementation plan into phases, assigns non-overlapping file scopes, delegates work, runs tasks in the correct sequence or in parallel when safe, verifies integration, and reports the final result.
- **Definition:** [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md)
