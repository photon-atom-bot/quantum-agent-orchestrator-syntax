---
name: quantum-agent-orchestrator-syntax
description: Maintain this repository’s syntax-only Q# validator consumer and its workflow/documentation. Use when changing or reviewing its validator reference, syntax-check setup, or validation claims.
---

# Quantum Agent Orchestrator Syntax Consumer

Use this skill for changes in `photon-atom-bot/quantum-agent-orchestrator-syntax`, a consumer of the reusable `quantum-agent-orchestrator-syntax` validator. The README identifies the upstream Q# source as `WINDOWS-AI-QUANTUM-AGENT/AGENTS/orchestrator/AgentOrchestrator.qs`, pinned at `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`. It describes the intended QDK check as loading/compiling syntax in an isolated project, not executing quantum operations. Treat the README’s `@main` reference as provisional, not as a published release guarantee.

## Workflow

1. Read the README and relevant checked-in workflow files first. Confirm what is actually implemented; distinguish it from the README’s planned check and note any changed upstream pin or release status rather than assuming one.
2. Keep changes limited to the consumer’s workflow, syntax-check configuration, and directly related documentation. Follow existing repository conventions; do not invent validator APIs, inputs, outputs, or behavior.
3. For syntax-only changes, inspect workflow/configuration statically and, where the checked-in setup supports it, run only the documented QDK load/compile syntax check in an isolated project. Do not run the quantum operations.
4. For benchmark or performance requests, inspect configuration and propose bounded, non-hardware-affecting checks first. Do not launch expensive workloads, quantum execution, or hardware/cloud jobs unless explicitly asked and the required scope is clear.
5. Report changed files and the exact checks run with their outcomes. Separate static inspection or syntax compilation from runtime, benchmark, and hardware evidence; state when a check could not be run and why.

## Boundaries

- A passing syntax check is evidence only of the syntax/load/compile scope of that check. It does not demonstrate quantum results, runtime correctness, Azure Quantum behavior, QPU behavior, or hardware validity.
- Do not describe the consumer workflow as successful or available solely from README plans; verify the checked-in workflow and its current dependencies.
- Do not claim a published validator release or stable package contract without repository evidence.
- Do not broaden a syntax-only task into operation execution or performance testing.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
