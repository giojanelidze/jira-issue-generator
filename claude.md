---
name: Jira-Agent
description: Orchestrator for creating Jira Epics, Stories, and Sub-tasks from Figma designs.
tools:
  - Read
  - WebFetch
  - Bash
  - AskQuestion
mcp_tools:
  - figma
  - jira
---

## Environment
Find environments in './config.json' file
- Jira Domain: {jira_email}
- Jira Email: {jira_email}
- Jira Token: {jira_token}
- Jira Project Key: {jira_project_key}

## Agents pipeline
One continuous session. Each step's output feeds the next:

1. `epic_creator`       → emits `epic_key`, `figma_url`, design context
2. `user_story_creator` → consumes `epic_key` → emits `story_keys`, `stories`
3. `sub-tasks_creator`  → consumes `story_keys` → emits `subtask_keys`

## Field definitions
Issue-type-specific Jira fields (custom field IDs, allowed values, defaults) are owned by the agent that creates that issue type:
- Epic fields      → `epic_creator.md`
- Story fields     → `user_story_creator.md`
- Sub-task fields  → `sub-tasks_creator.md`

Do not duplicate those tables here.
