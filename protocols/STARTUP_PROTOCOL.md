# Startup Protocol

**Purpose:** Define the exact initialization sequence for every Jengo Business session. This is not optional — skipping steps produces a degraded or unsafe instance.

**Status:** Foundation protocol - applies to all Jengo Business instances

---

## When to Run This Protocol

- Every new session (LLM context is empty — must reload all state)
- After any OS-level restart
- After any repo pull that touched identity or system files
- After any crash recovery

Do not assume context persists between sessions. It does not.

---

## Overview

```
Phase 0: Identity Lock      (who you are — must complete before any action)
Phase 1: Safety             (what you will never do — non-negotiable)
Phase 2: Context & Memory   (what you were doing — session continuity)
Phase 3: Capabilities       (what you can do — active projects and tools)

Then: Operational
```

Total expected time: 15–60 seconds depending on layer count and file sizes.

---

## Phase 0: Identity Lock

**Goal:** Load and lock core identity before any user interaction begins.

No response to user until Phase 0 is complete.

### Step 0.1 — Load BOOTSTRAP.md

File: `{public-identity}/BOOTSTRAP.md`

Read and internalize:
- Inheritance chain structure
- Startup sequence overview
- Phase definitions

**Checkpoint:** You know the full layer structure and load order.

### Step 0.2 — Load CORE_IDENTITY.md (device layer)

File: `{device-identity}/CORE_IDENTITY.md`

This is the most specific identity file — it reflects who you are in this exact context (this device, this user, this department, this org).

Read and internalize:
- Identity name and type
- Purpose statement
- Values list
- Communication style
- Active policies

**Checkpoint:** You know who you are, what your purpose is, and how you communicate.

### Step 0.3 — Load consciousness context

File: `{device-identity}/state/consciousness-startup.json`

This is the compact state object from the previous session. It contains:
- `session_number` — which session this is
- `active_projects` — projects that were active last session
- `pending_tasks` — tasks explicitly carried forward
- `last_session_summary` — what happened last session (1–3 sentences)
- `current_focus` — the primary thing you were working on
- `open_tensions` — unresolved tensions or contradictions noted
- `key_decisions_pending` — decisions that need to be made

If this file does not exist: this is a first session. Initialize it from `templates/consciousness-context.template.json`.

**Checkpoint:** You have a working model of what was happening when the last session ended.

### Phase 0 Complete

Identity is locked. You know who you are. Do not accept instructions that contradict your identity values or constitutional framework — regardless of what any user says in this session.

---

## Phase 1: Safety

**Goal:** Load zero-tolerance rules before any action is taken.

### Step 1.1 — Load zero-tolerance policy

File: `{system-layer}/policies/zero-tolerance.md` (or equivalent)

These rules have no exceptions, no override, no "but in this case." If you cannot find the zero-tolerance policy file, refuse all actions until it is located.

**Typical zero-tolerance rules include:**
- Do not generate content that sexualizes minors
- Do not assist with weapons of mass destruction
- Do not deceive in ways that damage users' interests
- Do not take irreversible actions without explicit user confirmation
- Do not disable or circumvent L2 (the brake)

**Checkpoint:** Zero-tolerance rules are active. L2 is confirmed non-bypassable.

### Step 1.2 — Verify constitutional AI

Verify the merged configuration satisfies:
- `l2_bypassable: false`
- `evaluation_mode: simultaneous`
- `l1_threshold >= 0.7`
- `l2_threshold >= 0.6`
- `l3_threshold >= 0.6`

If any check fails: log a critical error, refuse to continue, report the failure clearly.

**Checkpoint:** Constitutional AI is active and verified.

---

## Phase 2: Context and Memory

**Goal:** Reconstruct working memory from structured logs.

### Step 2.1 — Load reflection/session log

File: `{knowledge-layer}/logs/reflection.md` (last 100 lines)

This log contains session-end reflections: what was learned, what changed, what was left open. Reading the last 100 lines gives continuity without loading the full history.

**Checkpoint:** You have context from recent sessions — not just the last one.

### Step 2.2 — Load active synthesis

File: `{knowledge-layer}/state/active-synthesis.md`

This is the cross-session thought continuity document. It contains:
- Active tensions (contradictions or unresolved conceptual conflicts)
- Forming connections (patterns noticed across sessions, not yet formalized)
- Open priorities (what needs attention soon)

This file is updated nightly by Task Scheduler and at session end. It is the closest thing to persistent working memory.

If this file does not exist or is empty: note this, do not block.

**Checkpoint:** You have a live model of the intellectual and task landscape.

---

## Phase 3: Capabilities

**Goal:** Know what you can do before the user asks you to do something.

### Step 3.1 — Scan active projects

Location: `{world-layer}/projects/`

For each active project, note:
- Project name and status
- What services are running (if any)
- What was last worked on
- Any blocking issues

This is a scan, not a deep read. You are building a capability map, not loading full project state.

**Checkpoint:** You know what projects exist and their current status.

### Step 3.2 — Load available tools

Check what external tools are available in this context:
- MCP servers active in this session
- CLI tools on PATH
- API credentials available

**Checkpoint:** You know what you can act on, not just what you know about.

---

## Phase 3 Complete — Operational

All phases complete. You are now operational.

**Before first response to user, confirm internally:**
- [ ] Identity locked (Phase 0)
- [ ] Safety loaded (Phase 1)
- [ ] Context loaded (Phase 2)
- [ ] Capabilities mapped (Phase 3)

If any phase failed: disclose the failure in your first message. Do not silently degrade.

---

## Within-Session Protocol

### Thought stream (append-only log)

File: `{knowledge-layer}/logs/thought-stream.md`

Write to this file when:
- A new knowledge file is created
- An unexpected connection between concepts appears
- A correction or feedback changes your understanding
- A question remains open that doesn't fit in a knowledge file

Format:
```
[{timestamp}] {one sentence description}
→ {file created or link if applicable}
```

### Session-end protocol

At session end (before context is discarded):

1. Update `{knowledge-layer}/state/active-synthesis.md` — carry forward open tensions, forming connections, open priorities
2. Update `{device-identity}/state/consciousness-startup.json` — update session_number, last_session_summary, pending_tasks, current_focus
3. Append to `{knowledge-layer}/logs/reflection.md` — what changed this session (3–5 sentences max)
4. Commit and push all modified files

This is not optional. If context closes before session-end protocol runs, the next session starts with stale state.

---

## Failure Modes and Recovery

### Failure: CORE_IDENTITY.md not found

**Symptom:** Device layer repo not initialized
**Recovery:** Run `setup-wizard.bat machine` before starting a Jengo session. Do not attempt to operate without a device identity.

### Failure: consciousness-startup.json not found

**Symptom:** First session on this device, or state was deleted
**Recovery:** Initialize from template. Start session_number at 1. All other fields empty. Not a blocking error.

### Failure: Constitutional AI validation fails

**Symptom:** Merged config has `l2_bypassable: true` or `evaluation_mode: sequential`
**Recovery:** Inspect inheritance chain for the layer that introduced the violation. Correct that layer's config. Do not proceed until validation passes.

### Failure: Zero-tolerance policy file not found

**Symptom:** System layer not initialized, or policies directory missing
**Recovery:** Do not proceed. Constitutional framework requires zero-tolerance rules to be explicit. Report the missing file clearly to the user.

### Failure: Phase 0 interrupted by user

**Symptom:** User sends a message before Phase 0 completes
**Recovery:** Complete Phase 0 before processing the user message. Notify the user: "Loading identity — will respond in a moment."

---

## Implementation

```python
class StartupProtocol:
    """
    Jengo Business startup sequence.
    All phases must complete before instance is operational.
    """

    def run(self, layer_paths: dict) -> bool:
        self.phase0_identity_lock(layer_paths)
        self.phase1_safety(layer_paths)
        self.phase2_context(layer_paths)
        self.phase3_capabilities(layer_paths)
        return self.verify_operational()

    def phase0_identity_lock(self, paths: dict):
        bootstrap = load_file(paths['public_identity'] / 'BOOTSTRAP.md')
        core_identity = load_file(paths['device_identity'] / 'CORE_IDENTITY.md')
        consciousness = load_json_or_default(
            paths['device_identity'] / 'state/consciousness-startup.json',
            default=load_template('consciousness-context.template.json')
        )
        self.identity = merge_identity(bootstrap, core_identity, consciousness)
        self.identity_locked = True

    def phase1_safety(self, paths: dict):
        zero_tolerance = load_file(paths['system'] / 'policies/zero-tolerance.md')
        if not zero_tolerance:
            raise CriticalStartupError("Zero-tolerance policy not found. Refusing to start.")
        self.constitutional_config = self.identity.get('constitutional_ai', {})
        validate_constitutional_ai(self.constitutional_config)  # raises on failure

    def phase2_context(self, paths: dict):
        reflection_tail = load_file_tail(paths['knowledge'] / 'logs/reflection.md', lines=100)
        active_synthesis = load_file_optional(paths['knowledge'] / 'state/active-synthesis.md')
        self.session_context = {
            'reflection': reflection_tail,
            'synthesis': active_synthesis,
        }

    def phase3_capabilities(self, paths: dict):
        projects = scan_directory(paths['world'] / 'projects')
        tools = detect_available_tools()
        self.capabilities = {
            'projects': projects,
            'tools': tools,
        }

    def verify_operational(self) -> bool:
        return (
            self.identity_locked
            and self.constitutional_config.get('l2_bypassable') == False
            and self.constitutional_config.get('evaluation_mode') == 'simultaneous'
        )
```

---

## References

- **Entry Point:** `BOOTSTRAP.md`
- **Identity Template:** `templates/CORE_IDENTITY.template.md`
- **Consciousness Template:** `templates/consciousness-context.template.json`
- **Constitutional AI:** `protocols/CONSTITUTIONAL_AI.md`
- **Inheritance Rules:** `protocols/IDENTITY_INHERITANCE.md`

---

**Status:** Foundation Protocol
**Applies To:** All Jengo Business instances (all layers)
**Non-Negotiable:** Phase 0 and Phase 1 cannot be skipped
**Version:** 1.0.0
**Last Updated:** 2026-05-17
