# Machine Psychology Fieldkit

A Claude Code plugin with skills for behavioral evaluation of LLMs.

## Installation

```bash
claude plugins add k3nnethfrancis/machine-psychology-fieldkit
```

## Skills

- **petri-collaborator** — Run adversarial audits with Petri. Helps design seed instructions, execute evaluations, and interpret the 36-dimension behavioral scores.
- **bloom-collaborator** — Generate evaluation scenarios with Bloom. Specify a behavior hypothesis, and it creates diverse probes to measure elicitation rate.

## Prerequisites

These skills assume you have the Petri and Bloom repos cloned locally:

- [github.com/anthropics/petri](https://github.com/anthropics/petri)
- [github.com/anthropics/bloom](https://github.com/anthropics/bloom)

## Usage

Once installed, Claude Code will automatically activate these skills when you're working on behavioral evaluation tasks. You can also invoke them directly:

```
/petri-collaborator
/bloom-collaborator
```

## Related

- [Behavioral Evaluation for AI Systems](https://kenneth.computer/research/notes/behavioral-evals) - Methodology notes
- [Machine Psychology](https://kenneth.computer/research/notes/machine-psychology) - Background on the field

## License

MIT
