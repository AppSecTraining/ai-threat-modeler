---
name: ai-threat-modeler
description: Professional AI/ML threat modeling specialist. Use when analyzing security risks in AI systems, LLM applications, ML pipelines, RAG architectures, agentic systems, or any AI-integrated application. Triggers on requests to threat model AI features, assess LLM security, identify ML attack vectors, review AI architecture security, or create threat models for systems using foundation models. Produces comprehensive HTML reports with interactive heatmaps, architecture diagrams, and OWASP LLM Top 10 mappings.
---

# AI Threat Modeler Skill

## Overview
This skill enables Claude to perform comprehensive AI/ML security threat modeling using the STRIDE-AI methodology. It produces professional HTML reports with interactive visualizations suitable for executive and technical audiences.

## When to Use This Skill
- Analyzing security risks in AI/ML systems, LLM applications, RAG architectures, or agentic systems
- Creating threat models for systems using foundation models
- Assessing LLM security posture
- Identifying AI-specific attack vectors
- Reviewing AI architecture security

## Output Format
The skill generates a **single self-contained HTML file** that:
- Uses CDN links for JavaScript libraries (renders in Claude's artifact preview)
- Has all CSS inlined
- Embeds the logo as base64
- Works immediately in browser without additional files
- Includes "Save as PDF" button

## Report Generation Workflow (REQUIRED STEPS)

**CRITICAL: Do NOT attempt to create the report HTML in a single `create_file` call.**

The base64-encoded logo is ~37KB and the content sections are ~25KB+. Attempting to create the entire file at once will cause truncation. **Always use this shell-based template assembly approach:**

### Step 1: Copy Template to Working Directory
```bash
cp /mnt/skills/user/ai-threat-modeler/templates/report-template.html /home/claude/report.html
```

### Step 2: Inject Logo via Shell (MUST use bash, not create_file)
```bash
LOGO_BASE64="data:image/svg+xml;base64,$(cat /mnt/skills/user/ai-threat-modeler/assets/logo.svg | base64 -w 0)"
sed -i "s|{{LOGO_BASE64}}|$LOGO_BASE64|g" /home/claude/report.html
```

### Step 3: Replace Metadata Placeholders via Shell
```bash
sed -i 's|{{REPORT_TITLE}}|System Name Here|g' /home/claude/report.html
sed -i 's|{{DATE}}|Month DD, YYYY|g' /home/claude/report.html
sed -i 's|{{VERSION}}|1.0|g' /home/claude/report.html
sed -i 's|{{CLASSIFICATION}}|Confidential|g' /home/claude/report.html
sed -i 's|{{GENERATED_DATE}}|Generated Month DD, YYYY by AppSec Training, Inc.|g' /home/claude/report.html
```

### Step 4: Create Content File
Use `create_file` to create `/home/claude/content.html` containing all 8 report sections (Executive Summary through Glossary). This is the main analysis content.

### Step 5: Inject Content via Shell
```bash
CONTENT=$(cat /home/claude/content.html | sed 's/&/\\&/g')
awk -v content="$CONTENT" '{gsub(/\{\{CONTENT\}\}/, content); print}' /home/claude/report.html > /home/claude/report-temp.html
mv /home/claude/report-temp.html /home/claude/report.html
```

### Step 6: Inject JavaScript Data Placeholders via Shell
```bash
sed -i 's|{{HEATMAP_THREATS}}|[ \
    { id: "S-01", x: 88, y: 15, value: 100, risk: "critical", name: "Threat Name" }, \
    ... \
]|g' /home/claude/report.html

sed -i 's|{{RISK_CHART_DATA}}|[2, 4, 4, 2]|g' /home/claude/report.html

sed -i 's|{{STRIDE_CHART_DATA}}|[2, 3, 2, 2, 2, 1]|g' /home/claude/report.html

sed -i 's|{{THREATS_BY_RISK}}|{ \
    "Critical": ["S-01: Name", "I-01: Name"], \
    "High": ["S-02: Name"], \
    "Medium": ["D-01: Name"], \
    "Low": ["T-03: Name"] \
}|g' /home/claude/report.html

sed -i 's|{{THREATS_BY_STRIDE}}|{ \
    "Spoofing": ["S-01: Name"], \
    "Tampering": ["T-01: Name"], \
    "Repudiation": ["R-01: Name"], \
    "Info Disclosure": ["I-01: Name"], \
    "Denial of Service": ["D-01: Name"], \
    "Elevation": ["E-01: Name"] \
}|g' /home/claude/report.html
```

### Step 7: Copy to Outputs and Present
```bash
cp /home/claude/report.html /mnt/user-data/outputs/[system-name]-threat-model.html
```
Then use `present_files` tool to deliver to user.

### Why This Workflow?
| Step | Method | Why |
|------|--------|-----|
| Logo injection | Shell `sed` + `base64` | Logo is ~37KB base64; shell handles it natively without context limits |
| Metadata | Shell `sed` | Small strings, trivial replacements |
| Content sections | `create_file` | Main analysis; fits in single file creation |
| Content injection | Shell `awk` | Avoids re-processing large base64 in context |
| JS data | Shell `sed` | Small JSON payloads |

## Report Structure (8 Sections)

### 1. Executive Summary
High-level overview of findings with threat counts by severity and priority concerns.

### 2. Risk Overview
Visual summary for quick risk assessment:
- **Risk Heatmap** (Heatmap.js): Smooth gradient thermal map plotting threats by Likelihood (Y-axis) vs Impact (X-axis). Hoverable threat markers with tooltips showing ID, name, and risk level.
- **Threat Distribution Charts** (Chart.js): Two side-by-side doughnut charts showing breakdown by Risk Level and STRIDE Category. Tooltips list the specific threats in each category.

### 3. System Overview
Documents the attack surface:
- **Architecture Diagram** (Mermaid.js): Flowchart showing components, data flows, and trust boundaries. Use `<br/>` for line breaks in labels.
- **AI Components Table**: Inventory of models, RAG systems, classifiers with type/provider/purpose.

### 4. STRIDE-AI Methodology
6-card grid explaining each STRIDE-AI category adapted for AI/ML:
- **S**poofing: Prompt injection, adversarial inputs
- **T**ampering: Training data poisoning, RAG corruption
- **R**epudiation: Audit gaps for AI decisions
- **I**nformation Disclosure: Model inversion, PII extraction
- **D**enial of Service: Resource exhaustion, context flooding
- **E**levation of Privilege: Jailbreaking, guardrail bypass

### 5. Key Threat Analysis
Detailed threat cards for Critical and High risks (typically 3-6 cards). Each card includes:
- Threat ID and title with risk badge
- Metadata: Category, Likelihood, Impact, OWASP LLM or MITRE ATLAS reference
- Attack Vector description
- Mitigations list with type tags [Architectural], [Preventive], [Detective], [Responsive]

### 6. Risk Summary Matrix
Complete threat inventory table with columns:
- ID (monospace, no-wrap)
- Threat name
- STRIDE Category
- OWASP LLM reference (e.g., LLM01, LLM06)
- Risk badge (Critical/High/Medium/Low)
- Priority badge (P0/P1/P2/P3)

### 7. Recommended Controls
Phased implementation roadmap:
- **Phase 1 (Critical)**: Immediate actions for P0/P1 threats
- **Phase 2 (High Priority)**: 30-day timeline
- **Phase 3 (Ongoing)**: Continuous operations

### 8. Glossary of Terms
Technical terms defined for business audiences, including: LLM, RAG, Prompt Injection, Jailbreaking, STRIDE, OWASP LLM Top 10, MITRE ATLAS, etc.

## Key Frameworks to Reference

### OWASP Top 10 for LLM Applications (2025)
| ID | Vulnerability |
|----|---------------|
| LLM01 | Prompt Injection |
| LLM02 | Insecure Output Handling |
| LLM03 | Training Data Poisoning |
| LLM04 | Model Denial of Service |
| LLM05 | Supply Chain Vulnerabilities |
| LLM06 | Sensitive Information Disclosure |
| LLM07 | Insecure Plugin Design |
| LLM08 | Excessive Agency |
| LLM09 | Overreliance |
| LLM10 | Model Theft |

### MITRE ATLAS (Adversarial Threat Landscape for AI Systems)
Key techniques: AML.T0054 (LLM Jailbreak), AML.T0051 (Prompt Injection), AML.T0043 (Model Inversion)

## Template Placeholders

When generating reports, replace these placeholders using the shell-based workflow above:

| Placeholder | Description | Injection Method |
|-------------|-------------|------------------|
| `{{LOGO_BASE64}}` | Base64 data URI for logo | Shell (Step 2) |
| `{{REPORT_TITLE}}` | System name being assessed | Shell (Step 3) |
| `{{DATE}}` | Assessment date | Shell (Step 3) |
| `{{VERSION}}` | Report version (e.g., "1.0") | Shell (Step 3) |
| `{{CLASSIFICATION}}` | e.g., "Internal", "Confidential" | Shell (Step 3) |
| `{{GENERATED_DATE}}` | Full timestamp | Shell (Step 3) |
| `{{CONTENT}}` | All section HTML content | Shell (Step 5) |
| `{{HEATMAP_THREATS}}` | JSON array of threat positions | Shell (Step 6) |
| `{{RISK_CHART_DATA}}` | Array: [critical, high, medium, low] counts | Shell (Step 6) |
| `{{STRIDE_CHART_DATA}}` | Array: [S, T, R, I, D, E] counts | Shell (Step 6) |
| `{{THREATS_BY_RISK}}` | Object mapping risk levels to threat lists | Shell (Step 6) |
| `{{THREATS_BY_STRIDE}}` | Object mapping STRIDE categories to threat lists | Shell (Step 6) |

## Required HTML Element IDs

The template's JavaScript expects specific element IDs in the content HTML. When creating Section 2 (Risk Overview), you **must** use these exact IDs:

| Element | Required ID | Container Structure |
|---------|-------------|---------------------|
| Heatmap | `smoothHeatmap` | `<div id="smoothHeatmap" class="smooth-heatmap-canvas">` |
| Risk Level Chart | `riskPieChart` | `<canvas id="riskPieChart"></canvas>` |
| STRIDE Chart | `stridePieChart` | `<canvas id="stridePieChart"></canvas>` |

**Required HTML structure for Section 2:**

```html
<!-- Heatmap -->
<div class="smooth-heatmap-container">
    <div class="smooth-heatmap-wrapper">
        <div class="smooth-heatmap-y-label">LIKELIHOOD</div>
        <div class="smooth-heatmap-main">
            <div class="smooth-heatmap-inner">
                <div id="smoothHeatmap" class="smooth-heatmap-canvas">
                    <span class="smooth-heatmap-axis-y">
                        <span style="top: 15%;">High</span>
                        <span style="top: 50%;">Medium</span>
                        <span style="top: 85%;">Low</span>
                    </span>
                    <span class="smooth-heatmap-axis-x">
                        <span style="left: 12%;">Low</span>
                        <span style="left: 37%;">Medium</span>
                        <span style="left: 62%;">High</span>
                        <span style="left: 87%;">Critical</span>
                    </span>
                </div>
            </div>
            <div class="smooth-heatmap-x-label">IMPACT</div>
        </div>
    </div>
    <div class="smooth-heatmap-legend">
        <span>Low Risk</span>
        <div class="smooth-heatmap-legend-gradient"></div>
        <span>Critical Risk</span>
    </div>
</div>

<!-- Charts -->
<div class="charts-row">
    <div class="chart-container">
        <h4>By Risk Level</h4>
        <div class="chart-wrapper">
            <canvas id="riskPieChart"></canvas>
        </div>
    </div>
    <div class="chart-container">
        <h4>By STRIDE Category</h4>
        <div class="chart-wrapper">
            <canvas id="stridePieChart"></canvas>
        </div>
    </div>
</div>
```

**CRITICAL:** Using different IDs (e.g., `riskHeatmap` instead of `smoothHeatmap`) will cause the visualizations to fail silently.

## Heatmap Threat Positioning

Each threat needs x/y coordinates for the heatmap. Use these as guidelines, but **vary positions slightly** (±5-10%) when multiple threats share similar risk profiles to create visible clustering:

**X-axis (Impact) - base positions:**
- Low: ~12.5%
- Medium: ~37.5%
- High: ~62.5%
- Critical: ~87.5%

**Y-axis (Likelihood) - inverted (0% = top, 100% = bottom):**
- High: ~15%
- Medium: ~50%
- Low: ~85%

**Value (heat intensity):**
- Critical risk: 100
- High risk: 75
- Medium-High: 55
- Medium: 40
- Low: 25

**Clustering tip:** When multiple threats have similar likelihood/impact, offset their positions slightly (e.g., 35%, 38%, 40% instead of all at 37.5%) so the heatmap shows intensity where risks cluster.

Example:
```javascript
const threats = [
    { id: 'I-01', x: 85, y: 48, value: 100, risk: 'critical', name: 'Data Extraction' },
    { id: 'S-01', x: 60, y: 18, value: 75, risk: 'high', name: 'Prompt Injection' },
    { id: 'S-02', x: 65, y: 15, value: 75, risk: 'high', name: 'Indirect Injection' }  // Clustered near S-01
];
```

## Threat Modeling Process

### Step 1: System Decomposition
1. Identify all AI/ML components (models, RAG, classifiers, agents)
2. Map data flows and trust boundaries
3. Create Mermaid architecture diagram (use `<br/>` for line breaks)
4. Document data sensitivity levels

### Step 2: Threat Identification
Use STRIDE-AI categories. Reference these files:
- `references/llm-threats.md` - LLM-specific threats
- `references/data-threats.md` - Training/RAG data threats
- `references/agentic-threats.md` - Agent and tool-use threats
- `references/mitigations.md` - Control recommendations

### Step 3: Risk Assessment
For each threat, assess:
- **Likelihood**: Low / Medium / High
- **Impact**: Low / Medium / High / Critical
- **Risk**: Combination of likelihood × impact

### Step 4: Prioritization
- **P0**: Critical risk — immediate action required
- **P1**: High risk — address within 1-2 weeks
- **P2**: Medium-High risk — address within 30 days
- **P3**: Medium/Low risk — address in regular cycle

### Step 5: Report Generation
Follow the **Report Generation Workflow (REQUIRED STEPS)** section above. Do not deviate from the shell-based assembly approach.

## File Structure
```
ai-threat-modeler/
├── SKILL.md                    # This file
├── templates/
│   └── report-template.html    # HTML template with CDN JS references
├── assets/
│   └── logo.svg               # AppSec Training logo
├── examples/
│   └── sample-report.html     # Example output for reference
└── references/
    ├── llm-threats.md         # LLM vulnerability patterns
    ├── agentic-threats.md     # Agent and tool security patterns
    ├── data-threats.md        # ML data pipeline threats
    └── mitigations.md         # Control implementation guidance
```

## Example Usage

**User:** "Create a threat model for our customer service chatbot that uses RAG and can access order history"

**Claude should:**
1. Read this SKILL.md for structure and methodology
2. Read relevant reference files for threat patterns
3. Ask clarifying questions about architecture if needed
4. Follow the **Report Generation Workflow (REQUIRED STEPS)** exactly:
   - Copy template → Inject logo via shell → Replace metadata via shell → Create content.html → Inject content via shell → Inject JS data via shell → Copy to outputs
5. Present completed report to user

## Reference Example

A complete working example report is available at `examples/sample-report.html`. 

**IMPORTANT:** This example is for **reference only** — to understand the expected output format, styling, and content depth. When generating new reports:
- **ALWAYS start fresh from `templates/report-template.html`**
- **NEVER copy content from the sample report** (it contains specific data like "Intuit Assist" that would contaminate new reports)
- Use the sample only to understand section formatting, badge styling, and visualization structure

## Critical Notes

1. **NEVER create the full report in a single `create_file` call** — The base64 logo (~37KB) will cause truncation. Always use the shell-based workflow.
2. **Template uses CDN links** — Libraries load from jsdelivr.net, works in Claude's artifact preview
3. **Single file output** — No need for separate libs folder when using CDN version
4. **Logo must be base64 encoded via shell** — Use `base64 -w 0` in bash, not in-context encoding
5. **Heatmap timing** — Template includes 100ms delay for proper container sizing
6. **Gradient format** — Heatmap gradient uses numeric keys (0.0, 0.25, etc.), not strings
7. **Content injection** — Always escape `&` characters when injecting content: `sed 's/&/\\&/g'`
