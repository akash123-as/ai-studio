# Agent Workspace Architecture

**Status:** APPROVED design (11 Dec 2026). Not implemented. No folders have been created yet.
**Builds on:** docs/RULES.md, requests/FORMAT.md, docs/AGENT_ARCHITECTURE.md. It does not replace them.
**Pending follow-up:** RULES.md rule 3 (requests/ at the repo root) must later be updated to per-project requests. That is a separate change that needs its own approval.

---

## 1. The idea in one paragraph

Each reusable agent has a permanent home. Inside it, every video gets its own project folder. The agent writes only inside its own project folder. Other agents hand it files by placing copies in its incoming folder. Only the assembler touches the master scene. Agent definitions (role, approved skills) are small text files kept in Git. The heavy working files (.blend, frames, renders, videos) live outside the Git repo so they can never be committed by accident.

## 2. Two locations

### 2.1 In the Git repo (F:\AI\studio-repo): definitions only

Small, reviewed, versioned text.

    agents/
      <agent-id>/
        README.md              one-line purpose
        ROLE.md                role instructions, boundaries, what it may and may not do
        skills/
          <skill-name>/
            v1/SKILL.md        approved skill versions (never edited in place)
            v2/SKILL.md
    docs/

### 2.2 Runtime data (F:\AI\studio-data): working files, outside the repo

    F:\AI\studio-data\
      references\                      source videos, frames, analysis reports (read-only evidence)
      agents\
        <agent-id>\                    permanent home of a reusable agent
          projects\
            <project-id>\              e.g. video-0001-railroad
              workspace\               the ONLY place this agent writes
              incoming\                copies delivered by other agents
              outgoing\                finished, versioned deliverables
              STATUS.md                current task, state, last update
      projects\
        <project-id>\                  control area for one video
          PROJECT.md                   brief, chosen style skill, approvals
          requests\                    one file per request (format in requests/FORMAT.md)
          master\                      master scene (assembler writes, nobody else)
          reviews\                     quality-check reports
          logs\                        what happened and when
          final\                       review copy for the owner's approval
      temp-agents\
        <project-id>\<temp-agent-id>\  temporary agents live only inside one project
      archive\                         finished projects, retired temporary agents

Why outside the repo: a single Blender file or render can be hundreds of MB. Keeping them out of Git avoids huge commits and accidental uploads of private work to a public repo.

## 3. Who may write where

| Who | May write | May read | Must never write |
|---|---|---|---|
| A specialist agent | its own workspace, outgoing, STATUS.md | its incoming, its ROLE.md and approved skills, references | other agents' folders, master, the repo definitions |
| Orchestrator | project control files: PROJECT.md, requests, logs | all STATUS.md files and deliverables | the master scene, any agent's workspace |
| Assembler | master and its own folders | deliverables copied into its incoming | other agents' workspaces |
| Quality-check agent | reviews (reports only) | copies of finished work | the work it reviews |
| Everyone | nothing in references (read-only evidence) | | |
| The owner | everything | everything | |

## 4. How agents exchange work

1. Agent A needs something and writes a request file in projects\<id>\requests\ (format in requests/FORMAT.md).
2. The owner agent B places a versioned copy in A's incoming folder and marks the request delivered.
3. A uses its own copy. B's original is never touched by A.
4. A delivered file is never edited afterwards. Fixes become a new version.

File naming: <item>_v001.<ext>, plus a small <item>_v001.meta.md saying source agent, date, source request and status. Project IDs look like video-0001-railroad.

## 5. Agent lifecycle

**Reusable agent:** has a ROLE.md and approved skills in the repo, plus a permanent home in studio-data\agents\.

**Temporary agent:** the orchestrator creates it for one project when a special capability is needed. It gets an AGENT.md (purpose, boundaries, task, end condition) and lives under temp-agents\<project-id>\. When done it delivers results, is retired, and its folder moves to archive\.

**Promotion:** if a temporary agent's skill looks reusable, the orchestrator writes a proposal. The owner reviews it. Only if approved is a ROLE.md and skill added to the repo as a normal commit.

**Skill changes:** agents never edit their own ROLE.md or approved skills. They may submit a skill proposal into outgoing. After the owner's review it becomes a new version (v2, v3), never an overwrite of v1.

## 6. Recovery and logs

- Each agent keeps STATUS.md (idle, working, blocked, failed, done, plus a timestamp).
- The orchestrator writes events to projects\<id>\logs\.
- Because delivered files are immutable and versioned, an interrupted task can restart from the last delivered version.
- Master scene versions are kept in master\ (never overwritten, so the owner can roll back).

## 7. Honest limits of this design

- Folders alone do not stop an agent from writing elsewhere. Real enforcement needs OpenCode permission rules (path-restricted edit and bash rules per agent) and review of every agent's tool access. This will be designed in a later stage and tested before we rely on it.
- GPU scheduling (one heavy job at a time) is the orchestrator's job and is designed separately.
- Nothing here is tested yet.

## 8. Decisions (approved by the owner, 11 Dec 2026)

1. Runtime data lives outside the repo in F:\AI\studio-data.
2. Requests are kept per project (projects\<id>\requests\). requests/FORMAT.md stays as the format spec.
3. Naming: project IDs like video-0001-railroad, file names like <item>_v001.<ext>.
