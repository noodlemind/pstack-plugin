# Changelog

## 0.15.51-openai.10

- Update to Lauren Tan’s pstack 0.15.51 at `a19705b938adff9da71d626b13e8c7901370f8ef`. Add `reframe` and `no-prose`, and compile Lean 4 proofs into charts inside `statechart`.
- Keep the Codex setup flow, adapter homepage, and loopback-only bot UI. Eval dispatch uses a native-plan seat. A judge from another vendor remains required and is unmet on an OpenAI-only host.
- [Release review](docs/upstream-0.15.51.md).

## 0.15.46-openai.9

- Update to Lauren Tan’s pstack 0.15.46. Add statechart model checking, formal verification skill creation and maintenance, poteto-help, sharpen, in-your-own-words, ketchup and ketchup-video.
- Follow upstream’s retirement of the Bun orchestrator, its playbook and the plan checker. Preserve existing frozen frontier data and give earlier callers a migration path.
- Preserve upstream executable permissions during staging and cover the statechart launcher, PR watcher and published-package upgrade in verification. [Release review](docs/upstream-0.15.46.md).

## 0.15.9-openai.8

- Import upstream pstack 0.15.9 at `e43c7ee26e0038c6c1fa8380dd34ce86ff94cb2a`; preserve all 190 originals and both MIT notices.
- Add correct, benchmark-checklist and Explain the Number; update all changed agent, design, performance, planning and PR procedures.
- Map fresh-agent reuse limits and hourly audits to the native host. Add macOS measurement guidance without enabling a scheduler or external provider.
- Preserve the adapter homepage during updates, synchronize runtime package versions, and exclude dependencies and stale staging metadata.
- Preserve full source inventory metadata, including reference lists, skill descriptions and playbook steps, in future update plans.
- Add release consistency checks and hourly plan regression tests. Record the complete change review and installed verification in `docs/upstream-0.15.9.md`.

## 0.15.5-openai.7

- Make mocked-provider fixtures independent of coding CLIs installed on the test machine. Clean Linux/macOS CI exposed six tests that depended on local executable presence.
- Preserve the production guard that rejects a missing selected CLI. Fixture launchers cannot invoke a real model account.
- Link the behavior roadmap to repository work items.

## 0.15.5-openai.6

- Establish a source-only public repository with preserved upstream credit and MIT notices.
- Require an explicit reasoning-budget choice for fresh native model planning; report unconfigured state rather than selecting unlimited or inheriting an unspecified budget.
- Add setup budget selection and accurate readback after changing an existing budget.
- Add contributor/security guidance, repository privacy checks, CI, synthetic first-use verification and tracked capability gaps.
- Record a pinned comparison with existing ports and the intended native, optional CLI and future API execution scope. No API provider or public endpoint is enabled.

## Earlier private adaptation

The native execution design, pinned original sources, optional local adapters, persistent state, verification and update machinery were developed and tested before this repository was created. Private development transcripts and account-specific artifacts are deliberately not imported into Git. This repository does not claim to reconstruct that prior commit history.
