# Spenux

Spenux is a local voice-to-shell assistant for Linux. It listens for a wake word, transcribes the following utterance entirely on-device, generates a corresponding shell command using a local language model, and requires explicit user confirmation before executing anything. No audio or transcribed text is sent to a remote server at any point in the pipeline.

## Motivation

Voice assistants that execute shell commands introduce two problems at once: they typically depend on cloud services for speech processing, and they risk running destructive commands without adequate review. Spenux is an attempt to address both by keeping the entire pipeline local and by separating command generation from command safety evaluation, so that the correctness of the language model's output is never the only thing standing between a spoken request and a destructive action.

## Architecture

```
microphone (continuous input)
        |
        v
wake word detector  --  idle, low CPU usage while listening
        |
        | wake word detected
        v
rolling audio buffer  --  short duration, overwritten continuously, not persisted to disk
        |
        v
local speech-to-text
        |
        | transcribed text
        v
command generation service  --  local LLM, constrained to structured output
        |
        | { command, explanation, risk }
        v
risk classifier  --  deterministic, rule-based, independent of the LLM
        |
        | final risk tier
        v
confirmation prompt  --  displays the exact command and requires explicit confirmation
        |
        v
execution
```

The central design decision is that the language model proposes a command but does not determine whether it is safe to run. Risk classification is handled by a separate, rule-based module that inspects the literal command string for patterns associated with destructive or irreversible actions (recursive deletion, writes to system paths, permission changes on root-owned files, piping into a shell, and similar). This module makes no calls to the model and is unit-tested independently of it. The reasoning for this separation is that language models, particularly smaller quantized ones, are not reliable at self-reporting the risk of their own output, so that judgment is not delegated to them.

## Repository layout

```
spenux/
  audio/    wake word detection and local speech-to-text
  core/     command generation service (text in, structured command out)
  safety/   deterministic risk classifier
  eval/     test harness and benchmark results
  cli/      confirmation prompt and command execution
```

Each component has a narrow interface and can be developed and tested independently of the others. In particular, the command generation service can be exercised directly with text input during development, without requiring the audio pipeline to be running.

## Command generation

The language model is constrained to return structured output rather than free-form text:

```json
{
  "command": "find ~/Downloads -iname '*.exe'",
  "explanation": "Searches Downloads for files ending in .exe",
  "risk": "low"
}
```

If the model's output does not conform to this schema, the service retries once before falling back to asking the user to rephrase the request. The `risk` field returned by the model is logged but not used for the actual safety decision; that determination is made separately by the classifier described below.

## Risk classification

| Tier | Description | Confirmation |
|------|-------------|--------------|
| Low | Read-only operations (`find`, `ls`, `grep`, and similar) | Single confirmation |
| Medium | File moves, copies, or non-recursive deletions within user directories | Explicit confirmation, with affected paths listed where they can be computed in advance |
| High | Recursive deletion, writes to system paths, permission or ownership changes on root-owned files, piping into a shell interpreter | Explicit typed confirmation, along with a plain-language description of the consequences |

Spenux does not refuse to run high-risk commands outright. The user is the owner of the machine and may have a legitimate reason to run a command that looks destructive out of context. Instead, the confirmation friction scales with risk tier, so that a command with significant consequences cannot be executed by a single accidental keystroke.

## Current scope

This is a portfolio project developed with a deliberately limited scope, on the view that a small number of components implemented carefully is more useful, both as working software and as a subject for technical discussion, than a larger set of components implemented superficially.

Implemented:
- Wake word detection, using an existing open-source library rather than a custom-trained model
- Local speech-to-text
- Command generation service with a structured output contract
- Deterministic risk classifier, tested independently of the language model
- Confirmation prompt and command execution
- Evaluation harness with accuracy and latency measurements (see `eval/results.md`)

Not implemented, and out of scope for the current version:
- Desktop and window manager integration. Under Wayland, this requires working around compositor-level restrictions that exist deliberately for security reasons, and is a substantially different problem from the command-generation work this project focuses on.
- Configurable model size for hardware/accuracy tradeoffs.

## Benchmarks

Results of the evaluation harness are recorded in `eval/results.md`, including command generation accuracy, risk classification accuracy, and latency measurements across the model sizes tested. This section will be populated as the harness is run against each milestone build.

## Design principles

The pipeline does not make network calls for audio capture, transcription, or command generation. A short rolling audio buffer is kept in memory and overwritten continuously; nothing is written to disk unless the user explicitly enables it. Command safety is determined by a rule-based module that does not depend on the language model's own assessment of its output. Higher-risk commands require higher-friction confirmation rather than being blocked outright.

## Setup

```bash
git clone https://github.com/yourusername/spenux.git
cd spenux
# installation steps to be added as each component is implemented
```

## License

MIT
