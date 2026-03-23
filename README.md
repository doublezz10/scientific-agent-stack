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

### 2. Start Here (Primary Entry Point)

```bash
# ScientificAgent handles most requests and routes to specialists as needed
opencode --agent ScientificAgent
> "new analysis: I want to decode choice behavior from neural data"
> "check my script: Analysis/neurons/run_pca.m"
> "review my figures for Nature"
> "critique my delay epoch findings"
```

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────────┐
│                         YOU                                          │
│    "I want to analyze how neural activity encodes delay duration"    │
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
   │                 │
   │  Call:          │
   │  AnalysisBuilder│
   └────────┬────────┘
            │
            ▼
   ┌─────────────────────────────────────────────────────────────┐
   │  AnalysisBuilder creates a plan:                           │
   │  • Surveys existing work                                    │
   │  • Defines inputs, outputs, intermediates                  │
   │  • Specifies three-phase approach                          │
   │  • Determines statistical approach                         │
   │  Output: inputs.md with full plan                         │
   └─────────────────────────────────────────────────────────────┘
            │
            ▼
   ┌─────────────────┐
   │  WRITING CODE   │
   │                 │
   │  Call:          │
   │  WorkflowChecker│
   └────────┬────────┘
            │
            ▼
   ┌─────────────────────────────────────────────────────────────┐
   │  WorkflowChecker reviews:                                   │
   │  • Logic: does code do what it claims?                     │
   │  • Conventions: naming, filtering, parameters              │
   │  • Common bugs: dimension mismatches, NaN propagation       │
   │  Output: Structured review with severity levels            │
   └─────────────────────────────────────────────────────────────┘
            │
            ▼
   ┌─────────────────┐
   │  MAKING FIGURES │
   │                 │
   │  Call:          │
   │  VizCurator     │
   └────────┬────────┘
            │
            ▼
   ┌─────────────────────────────────────────────────────────────┐
   │  VizCurator ensures:                                        │
   │  • Journal-specific dimensions and DPI                     │
   │  • Consistent typography and colors                        │
   │  • Colorblind-safe palettes                                │
   │  • Gestalt principles (proximity, similarity)              │
   │  Output: Publication-ready figures                         │
   └─────────────────────────────────────────────────────────────┘
            │
            ▼
   ┌─────────────────┐
   │  ANALYSIS DONE  │
   │                 │
   │  Call:          │
   │  Reviewer2      │
   └────────┬────────┘
            │
            ▼
   ┌─────────────────────────────────────────────────────────────┐
   │  Reviewer2 attacks:                                         │
   │  • Statistical validity (power, multiple comparisons)       │
   │  • Alternative interpretations                              │
   │  • Methodological concerns                                  │
   │  • Replicability (leave-one-out, parameter sensitivity)    │
   │  Output: Structured critique with severity (FATAL/POLISH)   │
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
- Produces `inputs.md`-style plan with:
  - Clear inputs, outputs, intermediates
  - Three-phase approach (debug → full → time-resolved)
  - Statistical approach (LME, corrections)
  - Success criteria and acceptance gates

**Three-phase pattern:**
1. **Debug**: Single session, one subject — verify code runs
2. **Full**: All subjects, all sessions — hierarchical analysis
3. **Time-resolved**: Sliding windows, multiple comparisons corrected

**Example usage:**
```
> opencode --agent AnalysisBuilder
> "new analysis: I want to test whether neural dimensionality 
   increases during the delay epoch across brain regions"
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
- TrialType indexing correct?
- Data scope correct (all subjects)?
- Brain region names mapped?
- Naming conventions followed?

**Common bugs it catches:**
- Missing break/invalid trial filtering
- Dimension mismatches in preallocation
- NaN propagation from empty conditions
- Wrong file type for analysis (e.g., standard vs. extended time windows)
- Hardcoded parameters that should be variable

**Example usage:**
```
> opencode --agent WorkflowChecker
> "check my script: Analysis/neurons/30_single_neurons/run_decoding.m"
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
> "review plots: I just finished figures 3 and 4, 
   these are going to Nature Neuroscience"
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
   - Trials independent within subjects?
   - LME properly specified?
   - Multiple comparisons addressed?
   - Effect sizes meaningful?

2. **Logical validity**
   - Simpler explanation possible?
   - Confounds controlled?
   - Motor confounds ruled out?

3. **Methodological correctness**
   - Right time window aligned?
   - Smoothing parameters justified?
   - Z-scoring applied correctly?

4. **Replicability**
   - Robust to leave-one-out?
   - Parameter sensitivity checked?
   - All subjects showing pattern?

5. **Generality**
   - Beyond this specific task?
   - Timing-specific or general?
   - Region-appropriate claims?

**Severity classification:**
- 🔴 **FATAL**: Result likely wrong — must fix
- 🟡 **POLISH**: Weakened but may hold — should address
- 🟢 **SUGGEST**: Would strengthen — consider in revision
- 🔵 **INFO**: Point for consideration — no action needed

**Example usage:**
```
> opencode --agent Reviewer2
> "critique: I found that OFC neurons encode delay duration 
   throughout the delay epoch. What could be wrong with this?"
```

---

### Infrastructure Agents

These agents provide foundational capabilities from [OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl).

#### ContextScout
```
Call: "find context", "what files exist", "discover files"
```
Finds relevant files using glob, read, and grep.

#### TaskManager
```
Call: "break this down", "plan tasks", "create a task list"
```
Breaks complex features into atomic, verifiable subtasks with dependency tracking.

#### DocWriter
```
Call: "write docs", "document this", "create README"
```
Creates and maintains documentation.

#### PatternAnalyst
```
Call: "find patterns", "show me similar code", "find examples"
```
Locates code patterns that can serve as templates.

#### ContextOrganizer
```
Call: "organize context", "create context files", "set up knowledge base"
```
Creates modular context files for knowledge management.

---

## Decision Guide: Which Agent Do I Call?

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
├── "I need to find a file or understand what's in the project"
│   └── → ContextScout
│
├── "My analysis is complex and I need to break it down"
│   └── → TaskManager
│
├── "I need documentation written"
│   └── → DocWriter
│
└── "I want to find similar existing code"
    └── → PatternAnalyst
```

---

## Installation

### Option 1: Fresh Install (Recommended)

```bash
# 1. Install OpenCode CLI (https://opencode.ai/docs)

# 2. Clone this repo
git clone https://github.com/your-username/scientific-agent-stack.git
cd scientific-agent-stack

# 3. Copy all agents to your OpenCode agents folder
mkdir -p ~/.config/opencode/agent/subagents/
cp -r scientific/* ~/.config/opencode/agent/subagents/
cp -r infrastructure/* ~/.config/opencode/agent/subagents/

# 4. Verify installation
opencode --list-agents | grep -E "AnalysisBuilder|WorkflowChecker|VizCurator|Reviewer2"
```

### Option 2: Project-Specific Install

```bash
# Copy agents to a specific project's .opencode folder
cp -r scientific/* /path/to/your/project/.opencode/agent/subagents/
cp -r infrastructure/* /path/to/your/project/.opencode/agent/subagents/
```

### Option 3: Via OpenAgentsControl

```bash
# If you already have OpenAgentsControl installed
# Add as upstream and merge
git remote add upstream https://github.com/darrenhinde/OpenAgentsControl.git
git fetch upstream
# Then selectively copy scientific agents
cp scientific/* ~/.config/opencode/agent/subagents/
```

---

## Customization

These agents are **generic templates** — adapt them for your specific project.

### For Your Project

1. **Create project context files** in `.opencode/context/`:
   ```
   .opencode/context/
   ├── project.md          # Your subjects, task design, data structure
   ├── conventions.md      # Naming, file organization
   ├── statistics.md       # Your statistical approach
   └── regions.md          # Brain regions, electrode mappings
   ```

2. **Edit agent files** to reference your context:
   - Replace `Subject1/2/3/4` with your subject IDs
   - Add your measurement parameters
   - Customize color palettes for conditions

3. **Add trigger phrases** specific to your workflow

### Example: Adding Your Subjects

In `scientific/analysis-builder.md`, replace:
```markdown
## Data Scope
- Subjects: Subject1, Subject2, Subject3, Subject4
```

With your actual subjects:
```markdown
## Data Scope
- Subjects: Batman, Burr, Mimic, Robin
```

---

## Design Principles

1. **Domain awareness**: Scientific analysis workflows, not generic coding
2. **Human in the loop**: Agents propose, humans approve
3. **Structured checklists**: Systematic verification, nothing missed
4. **Severity classification**: Fatal flaws vs. polish issues
5. **Three-phase pattern**: Debug → Scale → Time-resolved

---

## Contributing

Contributions welcome! Please:

1. Follow MIT license (keep attribution)
2. Test agents with real scientific workflows
3. Update documentation for changes
4. Add your domain-specific adaptations

---

## License

**This collection:** MIT

**Agents from OpenAgentsControl:** MIT
- Source: https://github.com/darrenhinde/OpenAgentsControl
- Copyright (c) 2025 Darren Hinde
- See individual agent files for detailed attribution

---

## Resources

- [OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl) — Framework this builds on
- [OpenCode CLI](https://opencode.ai) — The AI coding agent platform
- [Example Scientific Workflow](docs/WORKFLOW.md) — Full analysis example

---

*Built for scientists who want reproducible, rigorous AI-assisted analysis.*
