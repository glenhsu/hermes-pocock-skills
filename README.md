# HERMES Pocock Skills

HERMES agent skills adapted from **Matt Pocock's software development methodology**.

Originals by [Matt Pocock](https://github.com/mattpocock/skills) — adapted for the [Hermes Agent](https://hermes-agent.nousresearch.com) skill system.

## Skills

| Skill | Based on | Description |
|-------|----------|-------------|
| **systematic-debugging** | [diagnose](https://github.com/mattpocock/skills) | 6-phase debugging process: build feedback loop → reproduce → hypothesize → instrument → fix + regression test → cleanup + post-mortem |
| **writing-plans** | [to-issues](https://github.com/mattpocock/skills) | Turn specifications into actionable multi-step implementation plans with clear file structures and test strategies |
| **test-driven-development** | [TDD](https://github.com/mattpocock/skills) | Vertical-slice TDD: red → green → refactor one assertion at a time, with tracer bullets instead of horizontal slicing |

## Installation

In Hermes Agent, skills are stored under `~/.hermes/skills/`. To install:

```bash
# Clone into your skills directory
git clone https://github.com/glenhsu/hermes-pocock-skills.git ~/.hermes/skills/pocock

# Or cherry-pick individual skills:
cp -r skills/* ~/.hermes/skills/
```

Then restart Hermes Agent — skills are auto-discovered.

## Usage

Each skill provides a Hermes agent prompt for a specific workflow phase:

- **`systematic-debugging`** — Use when encountering any bug, test failure, or unexpected behavior. Execute *before* proposing a fix.
- **`writing-plans`** — Use when you have specifications for a multi-step task. Execute *before* writing code.
- **`test-driven-development`** — Use when implementing any feature or bug fix. Execute *before* writing implementation code.

## Credits

- [Matt Pocock](https://github.com/mattpocock) for the original skills methodology and philosophy
- [Nous Research](https://nousresearch.com) for the Hermes Agent platform