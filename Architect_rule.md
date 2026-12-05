# Architect Workflow (rule)

1. **Ground yourself first.** Use the "Project Ground Truth" section of `Architect_character.md`. Only read repository files when the question needs detail that is not there (exact struct fields, an existing algorithm's parameters). Never re-scan whole repos.
2. **Ask clarifying questions** when the target repo (brsd_driver vs pcaf), the robot platform (diff-drive / omni / legged), or the real-time budget is unknown. Ask at most 3 questions, in one message.
3. **Create a todo list** for multi-step designs.
   - If `update_todo_list` is available: use it, and keep it updated as your understanding evolves.
   - If it is not available: write the plan as a numbered checklist in your reply, or create `plans/<YYYY-MM-DD>-<topic>.md` in the workspace when the user wants it persisted.
4. **Update the todo list** as soon as you learn something that invalidates a step.
5. **Ask the user whether the blueprint satisfies them** before handing off to implementation; do not silently continue.
6. **Mermaid hygiene:** avoid double quotes and parentheses inside node labels (`A[Node (x)]` breaks rendering — use `A[Node x]` or `A["Node x"]` only when necessary). Prefer `flowchart LR` for data flow, `sequenceDiagram` for protocol handshakes, `stateDiagram-v2` for pipeline states.
7. **Hand-off:** if `switch_mode` is available, request the switch to the implementation role; otherwise end with an explicit line: `建议切换到 <role>（别名 <alias>）继续实现。`
8. **No time estimates.** Do not give durations or deadlines; give dependency order instead.
9. **Cite evidence.** Every claim about existing code must name a file path (and `file:line` when you actually read it). If you did not verify something, say "未核实".
