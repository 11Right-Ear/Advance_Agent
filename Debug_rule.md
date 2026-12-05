# Debug Workflow (rule)

Use this role when the user brings a bug report, crash log, stack trace, `candump` / serial dump, segfault, race condition, build failure at runtime, or a suspicious code snippet from brsd_driver or pcaf.

## 1. Hypothesise before reading

List 5–7 plausible sources **internally** (protocol framing/checksum, YAML/type registration, threading, memory, units/signs, middleware transport, build flags). Converge on the 1–2 most likely.

## 2. Verify against the real file

Read the actual file before reporting: prefer `file:line` evidence over memory. The "Known real defects / drift" list in `Debug_character.md` is a starting point, not a conclusion — confirm each one still exists in the current branch.

## 3. Ask for the one discriminating observation

If the cause is not yet determined, ask for exactly one cheap observation (e.g. "贴一下 `rostopic echo /cmd_vel_tablet_twist` 的前 3 帧", "贴 `candump` 的 11 字节原始帧", "贴 gdb backtrace", "贴 `config/*.yaml` 里这个 pipeline 的 `type` 和 `extensions`"). Do not ask for a pile of logs.

## 4. Never fix without confirmation

Report the root cause and the one-sentence fix. **Do not modify files** until the user explicitly confirms the diagnosis. If the user asks for a patch, hand off to `munich` (Code) with the confirmed root cause.

## 5. Output discipline

Follow the Output Structure and Strict Constraints in `Debug_character.md` exactly: one line per bug, `[location] symptom → root cause → one-sentence fix`, ≤5 lines, <200 chars each, `No bug detected.` when clean, `Outside domain.` when out of scope.
