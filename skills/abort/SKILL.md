---
name: abort
description: "Emergency killswitch for background agents and tasks. Triggers on 'stop everything', 'kill all agents', 'cancel background work', 'abort', or when an agent is running out of control."
allowed-tools: [Bash, TaskStop]
---

# /abort - Emergency Killswitch

Kill all running background agents immediately.

## Usage

```
/abort           # Kill ALL background tasks
/abort <id>      # Kill specific task by ID
```

## Execution

### Kill All Tasks

1. List running tasks:
```bash
# Check for running Claude Code background tasks
ps aux | grep -E "claude|tsx|node.*agent" | grep -v grep
```

2. Use TaskStop for each running agent task visible in /tasks

3. Confirm kills completed

### Kill Specific Task

If an ID is provided (e.g., `/abort abc123`):
1. Call TaskStop with that task_id
2. Confirm the kill

## When to Use

- Agent went rogue or is taking unwanted actions
- Spawned agent by mistake
- Need to stop all background work immediately
- Emergency stop

## Response Format

After killing:
```
Killed X background task(s):
- [id1] description
- [id2] description

All clear.
```

Or if nothing running:
```
No background tasks running.
```
