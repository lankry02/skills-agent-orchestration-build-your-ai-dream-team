# Agent team

Mona's Project Pulse dashboard is built by a coordinated team of specialist agents orchestrated through GitHub Copilot CLI in a Codespace. Each agent brings focused expertise to deliver a polished, functional dashboard.

## Agents

### Orchestrator
- **Model:** Claude Opus 5.5
- **Definition:** [.github/agents/orchestrator.agent.md](.github/agents/orchestrator.agent.md)
- **Responsibility:** Breaks down complex requests into coordinated tasks and delegates work to specialist subagents (Planner, Coder, Designer). Verifies the integrated result coheres and reports final outcomes.

### Planner
- **Model:** Claude Opus 5.5
- **Definition:** [.github/agents/planner.agent.md](.github/agents/planner.agent.md)
- **Responsibility:** Research the codebase, documentation, and dependencies to create detailed implementation plans. Identifies edge cases, risks, and dependencies; produces phased strategies for the Orchestrator to execute.

### Coder
- **Model:** GPT-5.5
- **Definition:** [.github/agents/coder.agent.md](.github/agents/coder.agent.md)
- **Responsibility:** Implements code-oriented tasks with clear structure and testable behavior. Writes application logic, fixes bugs, and creates support configuration like launch files. Stays within assigned file scopes and validates changes before completion.

### Designer
- **Model:** Gemini 3.7 Flash
- **Definition:** [.github/agents/designer.agent.md](.github/agents/designer.agent.md)
- **Responsibility:** Handles UI/UX, visual design, and accessibility. Creates a polished dashboard with clear information hierarchy, responsive layout, visual affordances, and consistency with product patterns.

## Execution model

The Orchestrator coordinates sequential and parallel work:

1. The Planner creates a detailed implementation strategy with file assignments and dependencies.
2. The Orchestrator parses the plan into phases and assigns explicit file scopes to each specialist.
3. The Coder and Designer work in parallel when file scopes do not overlap and there are no data dependencies.
4. Work runs sequentially when there are overlapping files, data dependencies, or when earlier output is needed for downstream tasks.
5. Each specialist validates their work within their assigned scope.
6. The Orchestrator verifies the integrated result and reports progress and blockers.

## Coordination in Codespace

This work is orchestrated entirely through the GitHub Copilot CLI interface running in a Codespace. The learner retains full control over git operations, while the agent team handles research, planning, implementation, and design across the Project Pulse dashboard.
