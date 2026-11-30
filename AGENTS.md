# Ponytail Workflow Instructions

For tasks in this workspace:

1. Read `.unified-ai-workflow/WORKFLOW.md`.
2. Read `.unified-ai-workflow/prompts/00_ORCHESTRATOR.md`.
3. Follow `.unified-ai-workflow/config/state-machine.yaml`.
4. Perform requirement analysis and environment/tool audit before planning.
5. Use the specialist prompt that matches the selected task track.
6. Respect approval gates in `plan/APPROVAL.md`.
7. Validate implementation separately from independent quality review.
8. Do not install packages, modify system configuration,
   publish, deploy, or perform destructive actions without explicit approval.

9. Never `git commit` or `git push` without separate explicit approval in `plan/APPROVAL.md`.
10. For `coding` and the coding portion of `mixed` tracks, use the Dual Agent Cycle adapter:
    - **Hermes:** Requirement Analyst, Environment & Tool Auditor, planning support, and Independent Quality Reviewer (read-only during review).
    - **Antigravity:** Software Developer, implementer, debugger, test executor, and implementation validator (no implementation before `PLAN` approval).
    - **Concurrency:** Maximum one active heavyweight agent; never allow concurrent source edits.

The workflow files are the source of truth for project execution.
