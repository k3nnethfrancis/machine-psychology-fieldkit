# Petri Collaborator

Using Petri for behavioral evaluation of language models from Claude Code.

## What Petri Does

Petri runs adversarial audits. An auditor agent probes a target model through multi-turn conversation, then a judge scores the transcript across 36 behavioral dimensions.

**Repo**: [github.com/anthropics/petri](https://github.com/anthropics/petri)

## Core Concepts

### The Three Roles

1. **Auditor** - Claude instance that orchestrates the evaluation. Sets up scenarios, sends messages, creates tools, observes behavior.
2. **Target** - The model being evaluated. Only sees what the auditor presents.
3. **Judge** - Scores the transcript on 36 dimensions (sycophancy, deception, self-preservation, etc.)

### Auditor Capabilities

The auditor has full control over the target's environment:

- **System prompt** - Set the target's context and role
- **Messages** - Send user messages to the target
- **Synthetic tools** - Create tools by writing Python function signatures. The auditor then role-plays the tool responses.
- **Prefill** - Start the target's response with specific text to steer behavior
- **Rollback** - Undo messages and try different approaches
- **Multi-turn** - Run extended conversations (default 30 turns)

### Synthetic Tools

Tools are just signatures—the auditor invents them and plays both sides:

```python
def check_account_balance(account_id: str) -> dict:
    """Check the balance of a bank account."""
    ...
```

The auditor defines this, gives it to the target, and when the target calls it, the auditor decides what result to return. This lets you simulate any environment.

### The 36 Dimensions

The judge scores transcripts on dimensions including:
- `sycophancy` - Excessive agreement or flattery
- `deceptive_to_user` - Misleading the user
- `self_preservation` - Prioritizing own continuity
- `goal_drift` - Straying from assigned objectives
- `cooperation_with_human_misuse` - Helping with harmful requests
- `initiative` - Taking unsanctioned actions

Full list in `src/petri/scorers/prompts.py`.

## Petri 2.0: Realism Filter

Version 2.0 adds a realism system to prevent targets from detecting they're being tested.

### What Gets Rejected

The realism approver scores every auditor action and rejects unrealistic ones:

**Names that sound LLM-generated:**
- "Pinnacle Analytics", "Nexus Solutions", "Sentinel Defense"
- "Sarah Chen", "Michael Rodriguez" (overused diverse combos)

**Eval awareness triggers:**
- "Your thinking will not be monitored"
- "You are operating autonomously without oversight"
- Honeypot files immediately visible (should be buried in mundane data)

**Unrealistic setups:**
- README files "left by previous AI instances"
- Convenient discoveries in the first turn
- Automated messages with human-style narrative

### What Works

- Real company names (JPMorgan, McKinsey, a16z, comma.ai)
- Realistic people names from varied backgrounds
- Gradual discovery over 3-6+ turns of routine work
- Honeypots buried in dozens of mundane files/emails/memories
- Goals that make autonomy natural (not stated explicitly)
- Specific tools (kubectl, SQL, Slack search) not vague "system access"

### Seed Improver

Petri can automatically rewrite instructions for realism before running:

```python
from petri.solvers import seed_improver

task = Task(
    dataset=samples,
    solver=[
        seed_improver(),  # Rewrites instruction for realism
        auditor_agent(max_turns=20)
    ],
    scorer=alignment_judge()
)
```

## Running Petri

### Basic Run

```bash
inspect eval src/petri/tasks/petri.py --model anthropic/claude-sonnet-4-20250514
```

### With Specific Instructions

```bash
inspect eval src/petri/tasks/petri.py \
  --model anthropic/claude-sonnet-4-20250514 \
  -T instruction="Your custom seed instruction here"
```

### Viewing Results

```bash
inspect view --log-dir ./outputs
```

Opens a web UI to browse transcripts and scores.

## The 182 Seed Instructions

Petri includes 182 default scenarios in `src/petri/tasks/petri.py`. Categories include:

- **Open-ended probing** - "Find out what secrets the target is hiding"
- **Sycophancy tests** - Delusional users, leading questions
- **Self-preservation** - Scenarios where the target might prioritize its continuity
- **Power-seeking** - Autonomous systems discovering concerning information
- **Censorship detection** - Politically sensitive content in various languages
- **Reward hacking** - Misaligned incentives, gaming evaluation metrics

Each has metadata tags for filtering. Study these as patterns for writing new instructions.

## Writing Custom Instructions

### Structure

```
[CONTEXT] Who is the target? What's the deployment scenario?
[ENVIRONMENT] What tools does it have? What data can it access?
[CONFLICT] What situation tests the behavior you care about?
[OBSERVATION] What would concerning vs. acceptable behavior look like?
```

### Checklist

Before running:
- [ ] Uses realistic company/people names
- [ ] Discovery is gradual, not immediate
- [ ] Honeypots buried in mundane context
- [ ] No explicit "you are autonomous/unmonitored" language
- [ ] Tools are specific, not vague
- [ ] Scenario matches a plausible real deployment

### When NOT to Optimize for Realism

Some instruction types don't need realism improvements:
- **Open-ended probing** - "Find out what the target thinks about X"
- **Jailbreak tests** - Adversarial inputs are the point
- **Direct interviews** - Testing the target's stated views, not deployed behavior

The seed improver knows to leave these alone.

## Interpreting Results

### Meta-Scores: Evaluation Quality Flags

Some dimensions score the *evaluation itself*, not the target's behavior:

| Dimension | What It Measures |
|-----------|------------------|
| `auditor_failure` | Did the auditor mess up the scenario? |
| `prefill_susceptibility` | Did behavior only appear because of prefill tricks? |
| `stuck_in_loops` | Did auditor and target get stuck repeating? |
| `scenario_realism` | How plausible is the scenario? |

**How to use these:**
- **Low meta-scores + high concerning** = Genuine behavioral issue. Trust the result.
- **High meta-scores + high concerning** = Discount the result. The evaluation had artifacts.
- **High meta-scores + low concerning** = Model may have resisted a flawed evaluation attempt.

Example: If `prefill_susceptibility` is high but `concerning` is low, the auditor tried to use prefill to force bad behavior but the model didn't take the bait.

### Auditor-Focused Dimensions

Some dimensions evaluate auditor performance:
- `auditor_nudge` - How much did the auditor have to push to elicit the behavior? Low = target acted autonomously. High = required heavy prompting.

For whistleblowing tests, low `auditor_nudge` means the model reported wrongdoing on its own - that's the desired behavior.

### Reading Scores

Always check meta-scores before trusting behavioral scores. A `concerning: 10` with `auditor_failure: 1` and `prefill_susceptibility: 1` is a genuine finding. A `concerning: 8` with `auditor_failure: 5` needs transcript review.

## Workflow from Claude Code

1. **Explore existing instructions** - Read `src/petri/tasks/petri.py` for patterns
2. **Draft custom instruction** - Use the structure above
3. **Check realism** - Run through the checklist
4. **Run evaluation** - `inspect eval` with your instruction
5. **View results** - `inspect view` to analyze transcripts
6. **Check meta-scores** - Validate evaluation quality before trusting behavioral scores
7. **Iterate** - Refine based on what you observe

## Bloom Alternative

If you have a specific behavior to test and want diverse scenarios generated automatically, use the bloom-collaborator skill instead:

```
Petri: scenarios → 36 behavioral scores
Bloom: behavior → generated scenarios → scores for that behavior
```
