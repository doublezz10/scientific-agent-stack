# Scientific Agent Stack

**AI agents purpose-built for scientific data analysis workflows.**

A collection of specialized agents for OpenCode that provide structured, domain-aware assistance for planning, implementing, reviewing, and critiquing scientific analyses. Built on [OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl).

---

## Quick Start

### 1. Install

```bash
# Install OpenCode CLI (https://opencode.ai)
git clone https://github.com/YOUR_USERNAME/scientific-agent-stack.git
cd scientific-agent-stack
cp -r scientific/* ~/.config/opencode/agent/subagents/
cp -r infrastructure/* ~/.config/opencode/agent/subagents/
```

### 2. Start Here

```bash
opencode --agent ScientificAgent
> "new analysis: I want to test whether my experimental manipulation affects behavior"
> "check my script: Analysis/run_model.m"
> "review my figures for journal submission"
> "critique my main findings"
```

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────────┐
│                         YOU                                          │
│    "I want to analyze how X affects Y in my experiment"           │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    SCIENTIFICAGENT (Primary)                         │
│                     "The Orchestrator"                               │
│                                                                      │
│   Routes requests to the right agent:                                │
│   • Simple questions → Answers directly                             │
│   • New analysis → AnalysisBuilder                                  │
│   • Code review → WorkflowChecker                                   │
│   • Figure quality → VizCurator                                     │
│   • Critique results → Reviewer2                                    │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    SPECIALIZED AGENTS                                 │
│                                                                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐ │
│  │AnalysisBuild│  │WorkflowCheck│  │VizCurator   │  │ Reviewer2  │ │
│  │    er       │  │    er       │  │             │  │            │ │
│  │   "Plan"    │  │  "Review"   │  │ "Curate"    │  │  "Critic"  │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Agents at a Glance

| Agent | Purpose | Call When |
|-------|---------|-----------|
| **ScientificAgent** | Primary orchestrator | Most requests — routes to specialists |
| **AnalysisBuilder** | Plan new analyses | "new analysis", "plan this" |
| **WorkflowChecker** | Review code line-by-line | "check my script", "review code" |
| **VizCurator** | Ensure figure quality | "review plots", "check figures" |
| **Reviewer2** | Critique completed work | "critique", "find holes" |
| **ContextScout** | Find relevant files | "find files", "what exists" |
| **TaskManager** | Break down complex tasks | "break this down", "plan tasks" |
| **DocWriter** | Write documentation | "write docs", "document this" |
| **PatternAnalyst** | Find similar code | "find patterns", "show me similar" |

---

## When to Call What?

### Call `ScientificAgent` for:
- Most day-to-day requests
- When unsure which specialist you need
- Complex requests that span multiple agents

### Call Specialists Directly for:

| Request Type | Agent |
|-------------|-------|
| New analysis from scratch | `AnalysisBuilder` |
| Code review / logic check | `WorkflowChecker` |
| Figure review / publication quality | `VizCurator` |
| Critique / devil's advocate | `Reviewer2` |
| Find files in project | `ContextScout` |
| Break complex task into subtasks | `TaskManager` |
| Write/update documentation | `DocWriter` |
| Find similar existing code | `PatternAnalyst` |

---

## Complete Workflow

Here's how these agents work together across a typical analysis:

```
┌─────────────────────────────────────────────────────────────────────┐
│                    SCIENTIFIC ANALYSIS WORKFLOW                       │
└─────────────────────────────────────────────────────────────────────┘

   ┌─────────────────┐
   │  NEW ANALYSIS   │
   │  Call:          │
   │  AnalysisBuilder│
   └────────┬────────┘
            ▼
   ┌─────────────────────────────────────────────────────────────┐
   │  Creates a plan:                                           │
   │  • Surveys existing work                                    │
   │  • Defines inputs, outputs, intermediates                 │
   │  • Specifies analysis approach                             │
   │  Output: Structured plan document                          │
   └─────────────────────────────────────────────────────────────┘
            │
            ▼
   ┌─────────────────┐
   │  WRITING CODE  │
   │  Call:         │
   │  WorkflowChecker│
   └────────┬────────┘
            ▼
   ┌─────────────────────────────────────────────────────────────┐
   │  Reviews code:                                              │
   │  • Logic: does code do what it claims?                    │
   │  • Conventions: naming, filtering, parameters             │
   │  • Common bugs: dimension mismatches, NaN propagation      │
   │  Output: Structured review with severity levels            │
   └─────────────────────────────────────────────────────────────┘
            │
            ▼
   ┌─────────────────┐
   │  MAKING FIGURES │
   │  Call:          │
   │  VizCurator     │
   └────────┬────────┘
            ▼
   ┌─────────────────────────────────────────────────────────────┐
   │  Ensures:                                                   │
   │  • Journal-specific dimensions and DPI                    │
   │  • Consistent typography and colors                         │
   │  • Colorblind-safe palettes                                │
   │  Output: Publication-ready figures                         │
   └─────────────────────────────────────────────────────────────┘
            │
            ▼
   ┌─────────────────┐
   │  ANALYSIS DONE  │
   │  Call:          │
   │  Reviewer2      │
   └────────┬────────┘
            ▼
   ┌─────────────────────────────────────────────────────────────┐
   │  Attacks from multiple angles:                              │
   │  • Statistical validity (power, multiple comparisons)      │
   │  • Alternative interpretations                             │
   │  • Methodological concerns                                 │
   │  • Replicability                                          │
   │  Output: Structured critique with severity (FATAL/POLISH)  │
   └─────────────────────────────────────────────────────────────┘
```

---

## Agent Reference

### Scientific Agents

#### AnalysisBuilder

**"The Planner" — Creates rigorous analysis plans from scratch.**

```
Call: "new analysis", "plan this", "start from scratch"
```

**What it does:**
- Surveys existing analyses to avoid duplication
- Verifies data availability and scope
- Researches relevant methods
- Produces structured plan with:
  - Clear inputs, outputs, intermediates
  - Analysis approach (debug → full → time-resolved if applicable)
  - Statistical approach
  - Success criteria and acceptance gates

**Example usage:**
```
> opencode --agent AnalysisBuilder
> "new analysis: I want to test the effect of condition X on outcome Y"
```

---

#### WorkflowChecker

**"The Auditor" — Catches bugs before they cost you time.**

```
Call: "check my script", "review code", "is this correct"
```

**Two modes:**

**Mode A: Logic Verification**
- Does filtering match the stated goal?
- Are indices pointing to correct data?
- Are statistical tests appropriate?
- Will results be interpretable?

**Mode B: Convention Enforcement**
- Data scope correct (all subjects)?
- Naming conventions followed?
- Filtering applied correctly?

**Common bugs it catches:**
- Missing validity filters
- Dimension mismatches in preallocation
- NaN propagation from empty conditions
- Wrong file type for analysis
- Hardcoded parameters that should be variable

**Example usage:**
```
> opencode --agent WorkflowChecker
> "check my script: Analysis/run_model.m"
```

---

#### VizCurator

**"The Curator" — Ensures publication-quality figures.**

```
Call: "review plots", "check figures", "does this look right"
```

**Two-tier review:**

**Tier 1: Script Review** (before running)
- Correct data sources and filtering?
- Y-axis ranges appropriate?
- Error bars show SEM or SD?

**Tier 2: Image Review** (after generating)
- Delegates to multimodal model for visual inspection
- Typography readable at print size?
- Colors distinguish all conditions?
- Layout follows Gestalt principles?

**Journal specifications:**
| Journal | Single Column | Double Column | Min Font |
|---------|--------------|--------------|----------|
| Nature | 89 mm | 183 mm | 7 pt |
| Cell/Neuron | 89 mm | 183 mm | 8 pt |
| Science | 89 mm | 183 mm | 7 pt |

**Critical rules:**
- No truncated axes
- No red-green only distinctions (colorblind safety)
- 300+ DPI for raster, vector preferred
- No chartjunk (grid lines, 3D effects, decorative borders)

**Example usage:**
```
> opencode --agent VizCurator
> "review plots: figures/fig1.png"
```

---

#### Reviewer2

**"The Devil's Advocate" — Finds holes before reviewers do.**

```
Call: "critique", "find holes", "devil's advocate"
```

**Five attack dimensions:**

1. **Statistical validity**
   - Sample size sufficient for claims?
   - Observations independent within subjects?
   - Statistical tests appropriate for data structure?
   - Multiple comparisons addressed?
   - Effect sizes meaningful?

2. **Logical validity**
   - Simpler explanation possible?
   - Confounds controlled?
   - Alternative interpretations plausible?

3. **Methodological correctness**
   - Right time window aligned?
   - Parameters justified?
   - preprocessing appropriate?

4. **Replicability**
   - Robust to leave-one-out?
   - Parameter sensitivity checked?
   - All subjects showing pattern?

5. **Generality**
   - Beyond this specific paradigm?
   - Findings likely generalize?

**Severity classification:**
- 🔴 **FATAL**: Result likely wrong — must fix
- 🟡 **POLISH**: Weakened but may hold — should address
- 🟢 **SUGGEST**: Would strengthen — consider in revision
- 🔵 **INFO**: Point for consideration — no action needed

**Example usage:**
```
> opencode --agent Reviewer2
> "critique: I found that condition X affects outcome Y. What could be wrong?"
```

---

### Infrastructure Agents

These agents provide foundational capabilities from [OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl).

| Agent | Call When |
|-------|-----------|
| **ContextScout** | "find files", "what exists" |
| **TaskManager** | "break this down", "plan tasks" |
| **DocWriter** | "write docs", "document this" |
| **PatternAnalyst** | "find patterns", "show me similar" |
| **ContextOrganizer** | "organize context", "create context files" |

---

## Decision Guide

```
START: What do you need?

├── "I have a new analysis idea"
│   └── → AnalysisBuilder
│
├── "I wrote some code and want it reviewed"
│   └── → WorkflowChecker
│
├── "I'm ready to make figures"
│   └── → VizCurator
│
├── "I finished an analysis and want critique"
│   └── → Reviewer2
│
├── "I need to find a file"
│   └── → ContextScout
│
├── "My task is complex and needs breakdown"
│   └── → TaskManager
│
└── "I need documentation"
    └── → DocWriter
```

---

## Installation

### Option 1: Fresh Install (Recommended)

```bash
# 1. Install OpenCode CLI (https://opencode.ai/docs)

# 2. Clone this repo
git clone https://github.com/your-username/scientific-agent-stack.git
cd scientific-agent-stack

# 3. Copy agents to your OpenCode folder
mkdir -p ~/.config/opencode/agent/subagents/
cp -r scientific/* ~/.config/opencode/agent/subagents/
cp -r infrastructure/* ~/.config/opencode/agent/subagents/
```

### Option 2: Project-Specific Install

```bash
# Copy to a specific project's .opencode folder
cp -r scientific/* /path/to/project/.opencode/agent/subagents/
cp -r infrastructure/* /path/to/project/.opencode/agent/subagents/
```

---

## Customization

These agents are **generic templates**. For your project:

### 1. Create context files

```bash
mkdir -p .opencode/context/
```

Create files like:
- `project.md` — Your subjects, task design, data structure
- `conventions.md` — Naming, file organization
- `statistics.md` — Your statistical approach
- `parameters.md` — Task timing, measurement parameters

### 2. Agents will read your context

The agents reference your context files for project-specific details. See `AGENTS.md` or `CONTEXT.md` in your project root for the structure.

---

## Design Principles

1. **Domain awareness**: Scientific analysis workflows, not generic coding
2. **Human in the loop**: Agents propose, humans approve
3. **Structured checklists**: Systematic verification, nothing missed
4. **Severity classification**: Fatal flaws vs. polish issues
5. **Three-phase pattern**: Debug → Scale → Time-resolved (when applicable)

---

## Contributing

Contributions welcome! Please:

1. Follow MIT license (keep attribution)
2. Test agents with real scientific workflows
3. Update documentation for changes

---

## License

**This collection:** MIT

**Agents from OpenAgentsControl:** MIT
- Source: https://github.com/darrenhinde/OpenAgentsControl
- Copyright (c) 2025 Darren Hinde
- See individual agent files for detailed attribution

---

*Built for scientists who want reproducible, rigorous AI-assisted analysis.*
