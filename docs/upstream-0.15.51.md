# pstack 0.15.51 update for Codex

Adapter `0.15.51-openai.10` updates the previous candidate, `0.15.46-openai.9`. On December 5, 2026, the official repository’s main branch pointed to `a19705b938adff9da71d626b13e8c7901370f8ef`. Its pstack manifest is 0.15.51. The pstack change that landed that version is `aa9d1dfe` on December 4, 2026. Later main commits add unrelated plugins and do not change `pstack` or `cursor-team-kit`. [Official sources](https://github.com/cursor/plugins/tree/a19705b938adff9da71d626b13e8c7901370f8ef/pstack) · [Previous review](upstream-0.15.46.md)

This repository is an unofficial Codex adaptation. It is not a Cursor, OpenAI, or Lauren Tan release.

## What changed

The three-way update from `7a583913` added 90 upstream files and changed 14. It deleted none. Eighty-eight of the 104 changes are the Lean 4 proof compiler, its passes, and its corpus. The companion cursor-team-kit tree and both MIT licenses were unchanged. The archive holds 672 files and the installed package exposes 84 skills and 22 playbooks. [Upstream comparison](https://github.com/cursor/plugins/compare/7a583913eb1b8d1a0ee76753d1a2cf072e7b54f9...a19705b938adff9da71d626b13e8c7901370f8ef)

| Area | Effect on the Codex port |
| --- | --- |
| Lean 4 charts | `statechart` compiles a Lean v4.34.1 proof into a lemma chart, a proof tree, and a report. The compiler, corpus, and non-live tests ship with the skill. A live elaboration was not run. |
| New skills | `reframe` teaches expert terms from the operator’s own description. `no-prose` audits agent-facing prose and prunes it by blinded ablation. |
| Eval | The playbook adds preregistration, a control arm, ablation, repeated trials, deterministic checks before a judge, and intention-to-treat totals. |
| Guides | The poteto-mode, verify-and-ship, and make-it-yours pages name `reframe`, Lean charts, and `no-prose`. |

Three files needed a manual decision. The plugin README keeps the Codex installation instructions and names the new skills. Help keeps Codex setup, the public repository links, and a loopback-only bot UI, and adds `/no-prose` plus the Lean statechart row. Eval keeps a native-plan seat for dispatch work and reads host-scoped records inside the active workspace. The cross-vendor judge requirement stays in the playbook. The [machine-readable review](../plugins/pstack/UPDATE-REVIEW.json) records those three paths.

## Verification

| Check | Result |
| --- | --- |
| Adapter runtime and installer | 136 tests passed. |
| Release integrity | 11 tests passed. `tools/check_upstream.py` verified 672 archived files, both licenses, executable modes, and adapter version `0.15.51-openai.10` on every package manifest. |
| Fresh helper setup | Unconfigured planning was rejected. Small, then medium, persisted. A real command verified and a fresh process recovered the checkpoint. No daemon or provider was started. |
| PR watcher | 54 tests passed and strict TypeScript checking passed, using Bun 1.2.4. |
| Statechart | With TLC 1.7.4, the suite passed 506 tests and skipped 18. The skips are the live Lean v4.34.1 cases, which run only when `LEAN_SYSROOT` is set. The two CI corpus cases, Counter and CounterDeadlock, passed against the checksum-verified jar. |

The review did not install the candidate through a live Codex profile, run Lean v4.34.1, exercise native Windows, a Codex Cloud scheduler, a cross-provider panel, or live team-automation delivery. Installer rollback and marketplace preservation remain covered by the fixture tests from the 0.15.46 import.
