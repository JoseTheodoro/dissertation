# Claude Code — Execution prompt

Run from the root of the dedicated theme repository. Paste the following prompt for T01. For later tasks replace T01 and the task path, starting a new session if desired.

```text
Implement Dissertation v1.0, task T01 only.

Read AGENTS.md, SPEC.md, TASKS.md and tasks/T01-installable-theme.md in full. These files are the contract. Inspect the repository and local validation capabilities, then implement the smallest installable vertical slice. Use the official Obsidian theme documentation and native CSS variables. Preserve all existing user files and settings. Do not implement a plugin, build system, publication pipeline, or future tasks.

Use a disposable demo vault. Validate in real Obsidian if accessible; otherwise perform available static checks, record the exact missing validation and give me reproducible manual steps. Never fabricate results or screenshots. Update validation/results.md and manual-checklist.md, and leave a reviewable local diff. Do not push or publish.

Finish with the handoff format in AGENTS.md and stop. Do not start T02 automatically.
```

Example invocation, if your local Claude Code executable is named `claude`:

```bash
cd /path/to/dissertation-theme
claude
```

Use your own configured CLI alias if different. Paste the prompt above in the interactive session. For manual testing, install the theme in a disposable vault using the paths in SPEC §2. No connection to a real dissertation vault is required until you approve the first increment.
