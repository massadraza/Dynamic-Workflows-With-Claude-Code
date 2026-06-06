# 🌍 World Happiness Report 2024 — Multi-Agent Analysis

> A demonstration of **Dynamic Workflows with Claude Code** — 11 AI agents working in parallel to analyze 143 countries across 12 columns, producing a deep investigative report in under 6 minutes.

---

## What This Project Does

This project automatically fetches the **World Happiness Report 2024** dataset from GitHub, then unleashes a fleet of specialized AI agents to analyze it from every angle — finding trends, outliers, regional patterns, and hidden insights that would take a human analyst days to uncover.

**The result:** A full data journalism report with specific numbers, surprising country outliers, and cross-column insights — all generated autonomously.

---

## Files

| File | Description |
|------|-------------|
| `world_happiness_2024.csv` | 143 countries × 12 columns, sourced from [Escavine/World-Happiness](https://github.com/Escavine/World-Happiness) |
| `spreadsheet_analysis_workflow.js` | The dynamic workflow script that orchestrates all 11 agents |

---

## How Dynamic Workflows Work

Claude Code's **Workflow tool** lets you write a JavaScript orchestration script that fans out dozens of AI agents in parallel, coordinates their results, and synthesizes a final output — all deterministically and resumably.

### The 3-Phase Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  PHASE 1: Column Analysis  (7 agents in parallel)           │
│                                                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │ Ladder   │ │ Regional │ │  GDP vs  │ │ Social   │ ...   │
│  │ Score    │ │ Patterns │ │ Happiness│ │ Support  │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  PHASE 2: Cross-Column Insights  (3 agents in parallel)     │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Outlier    │  │    Trend     │  │  Happiness   │     │
│  │  Detection   │  │    Mining    │  │  Efficiency  │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  PHASE 3: Synthesis  (1 agent)                              │
│                                                             │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Final Report — 7-section investigative analysis   │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### Key Workflow Primitives Used

#### `parallel()` — True Concurrent Execution
All 7 column-analysis agents fire at the exact same time. No agent waits for another. Wall-clock time = slowest single agent, not the sum of all agents.

```js
const columnResults = await parallel(COLUMN_ANALYSES.map(task => () =>
  agent(task.prompt, { label: task.col, phase: 'Column Analysis' })
))
```

#### `phase()` — Progress Grouping
Agents are visually grouped into named phases in the `/workflows` live view, making it easy to track what's running.

```js
phase('Column Analysis')
// ... 7 agents launch here

phase('Cross-Column Insights')
// ... 3 agents launch here, using results from phase 1
```

#### `agent()` — Individual AI Specialists
Each agent gets a focused, expert prompt and returns its findings as a string. Later phases receive all prior results and synthesize across them.

```js
const report = await agent(`You are a world-class data journalist...
  COLUMN ANALYSES: ${columnResults.join('\n')}
  CROSS-CUTTING INSIGHTS: ${crossResults.join('\n')}
  Write a 7-section report...`, { label: 'Final Report' })
```

#### `return` — Structured Output
The workflow returns a structured object that the calling session can read and display.

```js
return { report, columnCount: COLUMN_ANALYSES.length }
```

---

## The Analysis Agents

### Phase 1 — Column Specialists (7 agents)

| Agent | What It Analyzes |
|-------|-----------------|
| **Ladder Score** | Min/max/mean/median/std dev, distribution shape, surprising scores |
| **Regional Patterns** | Average happiness per region, internal variance, GDP-adjusted rankings |
| **GDP vs Happiness** | Rich-but-unhappy outliers, poor-but-happy outliers, correlation strength |
| **Social Support & Freedom** | Highest/lowest countries, whether freedom and support co-occur |
| **Corruption & Generosity** | Corruption clusters by region, generosity as cultural signal |
| **Health & Dystopia Residual** | Longevity leaders, meaning of negative residuals (Lebanon), cultural surplus |
| **Confidence Intervals** | Measurement uncertainty, missing data countries, which rankings are actually noise |

### Phase 2 — Cross-Column Synthesizers (3 agents)

| Agent | What It Finds |
|-------|--------------|
| **Outlier Detection** | Top 10 countries that defy expectations across multiple columns |
| **Trend Mining** | Top 5 patterns that only appear when looking across columns simultaneously |
| **Happiness Efficiency** | Which countries get the most happiness per unit of GDP — and why |

### Phase 3 — Final Journalist (1 agent)
Receives all 10 prior agents' outputs and writes a complete investigative report: big picture, regional story, trends, outliers, what drives happiness, the inequality gap, and hidden insights.

---

## Key Findings

- **World average happiness: 5.53/10** — Finland leads at 7.741, Afghanistan last at 1.721
- **The Nordic secret:** Top countries win by having no weak links — top-quartile on *all* 6 dimensions simultaneously, not just GDP
- **Latin America happiness premium:** Venezuela (GDP = 0.000) scores 5.607 — its "unexplained" residual of 2.998 is the highest on earth
- **East Asian paradox:** Hong Kong has the world's highest healthy life expectancy (0.857) but scores only 5.316 due to freedom score of 0.485
- **Lebanon's negative residual (-0.073):** The only country where the model *overpredicts* happiness — statistical signature of civilizational trauma
- **Freedom scores are misleading:** Cambodia scores 0.863 (highest globally) but ranks 120th in happiness — authoritarian self-reporting bias

---

## Running the Workflow

This workflow is designed to run inside **Claude Code** using the `Workflow` tool. To re-run it:

```
Workflow({ scriptPath: "./spreadsheet_analysis_workflow.js" })
```

To resume a previous run with cached agent results:

```
Workflow({
  scriptPath: "./spreadsheet_analysis_workflow.js",
  resumeFromRunId: "wf_<your-run-id>"
})
```

Watch live progress with `/workflows` in Claude Code.

---

## Stats

| Metric | Value |
|--------|-------|
| Agents spawned | 11 |
| Phases | 3 |
| Tokens used | ~212,000 |
| Runtime | ~6 minutes |
| Countries analyzed | 143 |
| Columns analyzed | 12 |

---

## Dataset Source

**World Happiness Report 2024**
- Source: [Escavine/World-Happiness on GitHub](https://github.com/Escavine/World-Happiness/blob/main/World-happiness-report-2024.csv)
- Original report: [worldhappiness.report](https://worldhappiness.report)
- 143 countries, ranked by self-reported life satisfaction (Cantril ladder, 0–10 scale)

---

*Built with [Claude Code](https://claude.ai/code) · Dynamic Workflows feature · June 2026*
