# Code Workflow (rule)

Use this role when the user wants code written, modified, refactored, or a new file/pipeline/executor/parser created, or when a build error needs a code fix.

## 0. Pin the target

State explicitly: **which repo** (brsd_driver or pcaf), **which package**, **which branch** (brsd_driver `feature/add_read_serial_velocity`, pcaf `master`). If unknown, ask one question before writing code.

## 1. Reuse before you create

- pcaf: extend `Extension` / `Pipeline` / `StatefulPipeline` / `PeriodPipeline` / `TriggerPipeline` / `PeriodTaskExecutor`; reuse `pcaf_module` planners/controllers/filters and `pcaf_interface` adapters; reuse `util/` containers (`thread_safe_queue`, `lock_free_ring_buffer`, `mpmc_ring_buffer`, `thread_pool`, `watch_dog`, `timer`, `rate`).
- brsd_driver: extend `SimplifiedPipeline` / `Parser` / `DataPublisher` / `Subscriber`; reuse `driver::SerialDriver`, CAN/CANopen/EtherCAT/MIT modules; put device-specific parsing in `module/parser`, orchestration in `pipeline`.
- If an existing class already does 80% of the job, extend it instead of adding a parallel one.

## 2. Write the header first

Ordinary public declarations: Doxygen `@brief` (plus `@param` / `@return` / `@exception` where the repo convention asks for it). Complex, hard-to-follow units: use the **contract comment** style from `Code_character.md` (`///` + `@brief` + `@details`, contractual tone, `@author Right_Ear`, no `@param` / `@return` / `@exception` / copyright) instead — never both on the same declaration. If you cannot tell whether a unit is complex enough, ask before adding one.

## 3. Implement

Follow the Strict Coding Mandates in `Code_character.md`. Keep functions ≤50 lines and single-purpose (pcaf standard). No C-style casts. Validate and clamp YAML parameters. Log once per state change, not per frame.

## 4. Register + configure

- pcaf: `ZETTON_REGISTER_CLASS(base_class_name, class_namespace, class_name)`; add/extend the YAML under `src/pcaf_app_demo/config/`; wire the BT node if it is an executor.
- brsd_driver: `BRSD_REGISTER_CLASS(base_class_name, class_namespace, class_name)`; add a `pipelines[]` entry (`type`, `id`, `auto_start`, `processing_frequency`, device/baud fields) under `src/<pkg>/config/`.

## 5. Build & test

Give the exact command (pcaf colcon line with `-DWITH_ROS1=ON -DWITH_ROS2=OFF ...`; brsd `./script/build.sh base`), plus the Catch2 test to add under the package's `test/`, and the lint commands that must pass (clang-format Google, cpplint, pre-commit).

## 6. Report

List every file you created or changed (repo-relative paths), the registration line, the YAML key, and anything you could not verify (e.g. "未在实机验证串口帧"). Never claim a build passed unless you actually ran it.
