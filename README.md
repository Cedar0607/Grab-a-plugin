# Grab-a-plugin

A repo trying to test dsh super-agent and sharpen the skills.

## Project Plan

This repository is a hands-on sandbox for the dsh super-agent. Small, realistic
tasks are used to test the agent end to end and to find the rough edges in its
skills.

**Goals**

- Confirm the agent can take a task from issue to reviewable pull request,
  asking for missing context when needed.
- Exercise the workflows the agent relies on most: issue triage, documentation
  updates, small code changes, review replies and CI fixes.
- Turn each failure into a concrete improvement to the agent's instructions or
  skill files.

**Phases**

1. **Baseline** — set up the repository and verify the basic issue → branch →
   pull request loop.
2. **Workflow coverage** — run one task per common workflow and record what
   works.
3. **Hardening** — fix the gaps found in phase 2 and re-run the failed cases.
4. **Reference** — keep the lessons learned in the repository as a starting
   point for future experiments.

**Tracking** — every task starts as a GitHub Issue and is delivered as a
focused pull request for review before merge.
