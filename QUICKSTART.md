# Quick Start Guide

**5 minutes to your first AI-assisted scientific analysis.**

---

## 1. Install (2 min)

```bash
# Install OpenCode CLI (https://opencode.ai/docs)

# Clone this repo
git clone https://github.com/YOUR_USERNAME/scientific-agent-stack.git
cd scientific-agent-stack

# Copy agents
mkdir -p ~/.config/opencode/agent/subagents/
cp -r scientific/* ~/.config/opencode/agent/subagents/
cp -r infrastructure/* ~/.config/opencode/agent/subagents/
```

---

## 2. Start Here: ScientificAgent

**ScientificAgent is your primary entry point.** It understands your request and routes to the right specialized agent.

```bash
opencode --agent ScientificAgent
```

Try saying:
```
"new analysis: I want to test whether neural activity encodes delay duration"

"check my script: Analysis/neurons/run_psth.m"

"review my figures for Nature Neuroscience publication"

"I found that OFC neurons encode choice — critique this"
```

**What happens:**
1. ScientificAgent understands your request
2. Routes to AnalysisBuilder, WorkflowChecker, VizCurator, or Reviewer2
3. Synthesizes results and suggests next steps

---

## 3. Full Analysis Workflow

For a complete analysis, use each agent in sequence:

### Step 1: Plan
```bash
opencode --agent AnalysisBuilder
> "new analysis: decode choice behavior from delay epoch neural activity"
```
Creates: inputs.md with inputs, outputs, three-phase approach, statistical plan

### Step 2: Implement & Review
```bash
opencode --agent WorkflowChecker
> "check my script: Analysis/neurons/30_decoding/run_lda.m"
```
Reviews: Logic verification, convention enforcement, common bugs

### Step 3: Polish Figures
```bash
opencode --agent VizCurator
> "review plots: figures/fig2_decoding.png"
```
Ensures: Journal specs, typography, colorblind-safe palettes

### Step 4: Critique
```bash
opencode --agent Reviewer2
> "critique: I found 70% decoding accuracy in OFC during delay epoch"
```
Attacks: Statistical validity, alternative interpretations, replicability

---

## That's It!

```
ScientificAgent → AnalysisBuilder → WorkflowChecker → VizCurator → Reviewer2
     │                │                 │               │            │
   Route         Plan              Review         Polish        Critique
```

---

## Common Commands Cheatsheet

| What You Want | Agent to Call | Example Phrase |
|--------------|---------------|----------------|
| **Most requests** | `ScientificAgent` | "I want to analyze..." |
| Plan new analysis | `AnalysisBuilder` | "new analysis: decode choice..." |
| Review code | `WorkflowChecker` | "check my script: ..." |
| Review figures | `VizCurator` | "review plots for Nature..." |
| Critique results | `Reviewer2` | "critique: I found that..." |
| Find files | `ContextScout` | "find files matching..." |
| Break down task | `TaskManager` | "break this down" |
| Write docs | `DocWriter` | "document this" |
| Find similar code | `PatternAnalyst` | "find patterns like..." |

---

## Next Steps

- Read the [main README](README.md) for complete documentation
- Customize agents for your project (see CUSTOMIZATION section)
- Add your own context files in `.opencode/context/`

---

*Questions? Open an issue on GitHub.*
