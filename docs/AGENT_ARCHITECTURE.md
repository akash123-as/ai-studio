# AI Studio - Agent Architecture

**Status:** Approved architectural direction; implementation pending.

## 1. Core principle

AI Studio uses an AI-managed, dynamically scalable team of specialist agents.

The user describes the desired result. The AI orchestrator decides which agents are needed, creates or activates them, assigns their tasks, coordinates their work and tracks the result.

There is no fixed agent-count limit. Actual concurrency is constrained by available hardware, software and task dependencies.

## 2. Orchestrator

The orchestrator is responsible for:

- Understanding the user's creative requirements.
- Breaking projects into smaller, clearly defined tasks.
- Selecting or creating suitable specialist agents.
- Assigning independent tasks in parallel where possible.
- Identifying task dependencies and ordering dependent work.
- Tracking agent status, progress and deliverables.
- Resolving conflicts and handling failed tasks.
- Managing resource usage and scheduling.
- Coordinating integration and quality checks.

The orchestrator does not directly edit the master Blender scene.

## 3. Dynamic agent lifecycle

AI Studio uses a hybrid agent lifecycle.

### Reusable agents

- Retain their specialist role, instructions and reviewed skills.
- Can be activated for future projects.
- Improve through reviewed and versioned skill updates.

### Temporary agents

- Are created when a project needs a specialist capability.
- Receive a specific task and defined boundaries.
- Deliver their work and report their results.
- Can be retired after the task is complete.
- Useful skills can be reviewed for promotion into reusable agents.

Agents cannot silently rewrite their own core instructions or approved skills.

## 4. Specialist capabilities

The orchestrator can use existing specialists or create new ones as required.

Possible capabilities include:

- Environment and background creation.
- 3D modelling and props.
- Character creation and rigging.
- Animation.
- Lighting and shadows.
- Camera and composition.
- Materials, textures and shaders.
- Visual effects and particles.
- Audio and sound design.
- Video analysis and reverse-engineering.
- Story and creative direction.
- Production and scene assembly.
- Quality assurance.

This is a capability catalogue, not a fixed list or limit on the number of agents.

## 5. Parallel scene production

Agents collaborate on one logical production scene.

Each agent works within its own isolated workspace and owns its own working files.

Agents can inspect approved shared scene information and exchange requests, feedback and versioned assets through the coordination system.

Independent tasks can run in parallel. Tasks with dependencies must wait for their required inputs.

Agents must never silently overwrite another agent's work.

## 6. Master scene and integration

The assembler is the only agent permitted to edit the master Blender scene.

Its responsibilities include:

- Receiving approved, versioned agent deliverables.
- Integrating assets into the master scene.
- Checking compatibility, naming and placement.
- Tracking the source and version of integrated assets.
- Reporting integration problems to the orchestrator.

Agent workspaces remain separate from the master scene.

## 7. Live Blender agent visualization

AI Studio should provide a live visualization of active agents inside Blender.

Each agent has:

- A unique name and visual identity.
- A distinctive mascot character.
- Its own color, silhouette, personality and optional accessories.
- An individual simulated virtual cursor.
- A visible current task and activity status.

### Mascot design

The visual direction is inspired by the user's reference image:

- Cute, colorful geometric and organic shapes.
- Rounded silhouettes and expressive white eyes.
- Distinct appearances and personalities.
- Optional role-specific accessories.
- Consistent overall art direction.

Temporary agents can receive newly generated identities in the same visual style.

### Movement and activity

Mascots can move around the Blender workspace and react to their state.

Their virtual cursors should visibly represent their actual work, including selection, movement, rotation and scaling.

The visualization must reflect real agent activity. It must not invent actions or falsely report progress.

Mascots and cursor overlays are a visualization layer, not production geometry.

## 8. Controlled Blender operations

Blender operations must go through controlled tools and integration processes.

Multiple agents must not independently write to the same live Blender scene.

Scene changes must be coordinated to prevent conflicting edits, accidental overwrites and project corruption.

The live visualization should reflect the operations actually performed.

## 9. Resource-aware scheduling

The orchestrator may create as many agents as tasks require, but it must schedule execution according to available resources.

It should:

- Monitor CPU, RAM and GPU requirements.
- Avoid launching too many resource-intensive tasks simultaneously.
- Serialize conflicting GPU-heavy workloads when necessary.
- Prioritize tasks according to dependencies and project needs.
- Recover gracefully from failed or interrupted tasks.

Unlimited agent creation does not mean unlimited simultaneous hardware execution.

## 10. Quality assurance

The quality-check agent independently reviews delivered copies and assembled results.

It reports problems without silently editing the work.

The orchestrator sends identified problems back to the responsible agent for correction.

## 11. User control and safety

- The user retains final creative approval.
- Important creative decisions must be presented for approval when required.
- No publishing without explicit user approval.
- No private project data is sent to external services without explicit permission.
- Original source files remain read-only.
- Every shared deliverable must have a traceable version and source.
- Conflicts must be reported rather than silently overwritten.

## 12. Implementation status

This document records the approved architectural direction.

It does not claim that dynamic agent creation, parallel execution, live mascots, simulated cursors or automatic scene integration have already been implemented.

These capabilities must be designed, built and tested in separate milestones.
