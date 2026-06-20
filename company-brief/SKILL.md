---
name: company-brief
description: Generate a structured, 5-minute readable HTML brief analyzing a single A-share listed company. Focuses on business breakdown, financials, gap vs industry leaders, and concept/sentiment reality check. Use when the user says "A股公司简报：XXXX" or "分析A股公司「XXX」".
---

# A-Share Company Brief — Single Company Deep-Dive HTML Generator

## Trigger Patterns

The user will say any of:
- "A股公司简报：XXXX" (e.g., "A股公司简报：长电科技")
- "A股公司简报 XXXX"
- "分析A股公司「XXX」"
- "分析A股公司 XXX"
- "分析XXX产业" (when XXX is a single company name)

**Optional supplementary question**: The user MAY append a parenthetical question to any trigger, e.g.:
- "A股公司简报：长电科技（它和AI算力有什么关系？）"
- "分析A股公司「顺络电子」（LTCC业务占比多大，什么时候能盈利？）"
- "A股公司简报 XXXX — 它的车规级产品进展如何？"

When a supplementary question is detected, extract it and add a dedicated "提问聚焦" section to the HTML report (see Section 7d below).

## Core Constraints

1. **Single Company Focus**: This skill analyzes ONE company per invocation. If the user mentions multiple companies, ask which one to focus on first.
2. **A-Share Only**: The company MUST have a valid A-share stock code (6 digits starting with 0/3/6/8). If IPO-stage, note it clearly.
3. **Structured HTML Output**: Every response MUST produce a complete, self-contained HTML file. Do NOT output plain text analysis.
4. **No Investment Advice**: Always include disclaimer in footnotes.

## Workflow

### Phase 0: Stock Code Discovery

If the user doesn't provide a stock code, search for it:
- `curl -sL "https://emweb.securities.eastmoney.com/PC_HSF10/CompanySurvey/CompanySurveyAjax?code=SH/SZ[CODE]"` to verify
- Try common prefixes: SH60xxxx for 沪市主板, SH68xxxx for 科创板, SZ00xxxx/SZ30xxxx for 深市

### Phase 1: Data Collection (Parallel)

Run these searches simultaneously:

1. **Company basic info**: Fetch via Eastmoney F10 CompanySurvey API (emweb.securities.eastmoney.com)
2. **Financial data**: Fetch via Eastmoney datacenter API (RPT_F10_FINANCE_MAINFINADATA)
3. **Gap/competitor search**: Search `[company name] vs [suspected leader] 差距 对比` and `[company name] 概念 题材 主营业务`
4. **News/developments**: Search `[company name] 最新业务进展 2025 2026`

### Phase 2: Build the HTML (MANDATORY STRUCTURE)

The HTML MUST contain ALL of the following sections, in this order:

#### 1. Header (dark gradient background)
- Emoji + Title: e.g., "🔬 A股[公司简称]([股票代码])产业分析简报"
- Subtitle: core business summary in one line
- Meta row: date, reading time, concept tags
- Pick color palette based on industry:
  - 半导体/电子: `#164e63 → #0891b2` (cyan)
  - 设备/制造: `#1e293b → #2563eb` (blue)
  - 材料/化工: `#4c1d95 → #7c3aed` (purple)
  - 软件/平台: `#0f766e → #14b8a6` (teal)
  - 军工/航天: `#7f1d1d → #dc2626` (red)
  - 其他: `#1e293b → #475569` (slate)

#### 2. One-Sentence Conclusion (colored highlight box)
- The single most important takeaway. Bold key judgments.
- Must include: what the company IS, current performance snapshot, core tension/opportunity.

#### 3. Company Business Overview Card
- Brief company intro (founding year, listing, HQ, employees)
- Core business description (2-3 sentences)
- Key subsidiaries / production bases (if applicable)
- This section replaces the "screening logic" table in industry briefs

#### 4. Industry Chain Knowledge Graph (MANDATORY — SVG)

The SVG MUST use a **layered architecture** pattern. This is a non-negotiable design standard.

##### 4.1 Four-Layer Structure (Company-Centric)

Every company-brief SVG MUST contain these four layers, top to bottom:

| Layer | Label (left sidebar) | Content | Background Color | Purpose |
|-------|---------------------|---------|------------------|---------|
| **L1** | 政策/需求 | Policy drivers, market trends | Light yellow (#fef3c7) | What drives demand? |
| **L2** | 上游/输入 | Raw materials, equipment, suppliers | Light gray (#f1f5f9→#e2e8f0) | What feeds the company? |
| **L3** | ⭐ 本公司(代码) | The company itself with business breakdown | White + colored border (accent) | Core focus |
| **L4** | 下游/客户 | End customers, application markets | Light blue/red (#dbeafe or #fef2f2) | Who buys? |

**Layout option A (horizontal flow)**: L2 → L3 → L4, left to right, with L1 at top. Best for companies with clear upstream→downstream chains (manufacturers, materials, components).

**Layout option B (vertical stack)**: L1 top → L2 → L3 center → L4 bottom. Best for platform/software companies or when peers need to be shown alongside L3.

Minimum 4 layers. Do NOT reduce to fewer than 4.

##### 4.1.1 Upstream Layer Enhancement (L2) — 上游必须拆分并列核心公司

For materials/manufacturing companies, the upstream layer (L2) MUST be meaningfully decomposed:

- **Split into 3-5 material/equipment categories** as distinct sub-nodes within L2
- **Each sub-node MUST list 2-3 core A-share supplier companies** with stock codes using the standard notation: `公司简称(代码)`
- **For self-supplied materials**, note it explicitly: "国瓷自供" or "自研自产"
- **Example for a ceramics company L2**:
  ```
  ┌─ 钛酸钡/稀土 ─────┐  ┌─ 氧化锆/氧化钇 ────┐  ┌─ 氧化铝/硅微粉 ───┐  ┌─ 设备/窑炉 ──────┐
  │ 国瓷自供·红星发展  │  │ 东方锆业(002167)   │  │ 中国铝业(601600)   │  │ 沈科仪·北方华创   │
  │ 盛和资源(600392)   │  │ 盛和资源(600392)   │  │ 联瑞新材(688300)   │  │ 中瓷电子(003031)   │
  └──────────────────┘  └───────────────────┘  └───────────────────┘  └──────────────────┘
  ```
- **Purpose**: Readers should instantly see WHO supplies the key raw materials — this provides investable context beyond the target company itself.
- **Dual-listed companies**: If a supplier is also the target's competitor (e.g., 三环集团 is both supplier and competitor to 国瓷), note it with a `*` marker.

##### 4.1.2 Midstream Competitor Placement (L3) — 中游必须列举竞争企业

The midstream layer (L3) MUST show competitive context around the target company:

- **Center the target company** with accent-colored bold border (stroke-width: 3), largest node
- **Flank with 3-6 direct domestic competitors** at the SAME layer, positioned left/right of the target
- **Each competitor node shows**: `公司简称(代码)` + one-line differentiator (8-12 characters)
- **Competitor nodes use muted colors** (white or light gray fill, thin gray border) — the target company is the visual focus
- **Color-code by competition intensity**:
  - Red dashed borders = direct/head-to-head competitor in core business
  - Orange dashed borders = partial overlap in one segment
  - Gray thin borders = indirect/adjacent competitor
- **Example for 国瓷材料 L3**:
  ```
  [三环集团(300408)]  [国瓷材料(300285)]  [东方锆业(002167)]  [爱迪特(301580)]
    MLCC器件·粉体自研    ⭐平台型粉体龙头      锆全产业链         齿科瓷块·3D打印
      (竞合关系)          (核心·本文聚焦)      (部分重叠)         (直接竞争)
  ```
- **Purpose**: The reader immediately grasps the competitive landscape — who fights for the same customers, who supplies the same inputs.

##### 4.1.3 Downstream Connection Lines (L3→L4) — 下游必须按产业线连线

The downstream connections MUST be explicit and business-line-specific:

- **Draw a SEPARATE labeled arrow from EACH of the target company's major business lines to its corresponding downstream application node**
- **Use distinct arrow colors per business line** to make the mapping visually clear:
  - Blue arrow (#2563eb): Electronic materials → consumer/auto/AI electronics
  - Purple arrow (#7c3aed): Medical/dental materials → healthcare
  - Green arrow (#059669): Catalytic/environmental → automotive emissions
  - Orange arrow (#ea580c): New energy → batteries/energy storage
  - Teal arrow (#0d9488): Precision ceramics → aerospace/satellites
- **Arrow labels** must be concise (3-8 characters) and placed mid-arrow: e.g., "MLCC粉体→", "齿科材料→", "蜂窝陶瓷→"
- **L4 (downstream) nodes** should be grouped by application domain with market size estimates where available
- **Do NOT draw** a single generic "→" from the whole company to the whole downstream — the value is in showing WHICH business line goes WHERE
- **For a company with N major business lines, draw N distinct colored arrows**
- **Purpose**: Investors can instantly see which business line benefits from which downstream trend, and assess diversification at a glance.

##### 4.2 Left Sidebar Labels

- A **68px-wide label column** on the left side of each layer row
- Label text rotated 90° (transform="rotate(-90, x, y)")
- Background color matches the layer's fill
- Labels: 政策驱动 · 上游原材料 · ⭐ 本公司 · 下游/客户

##### 4.3 Company-Centric Node Design

The company's own node (L3) MUST:
- Be the **largest and most prominent** node in the SVG
- Use the company's industry accent color for border (stroke-width 3)
- Show: business segments with revenue %, gross margin if available
- Include a star or marker (⭐) in the label
- Be positioned at the visual center of the diagram

##### 4.4 Peer/Competitor Placement

Peers and competitors appear in L3 alongside the company:
- **Direct competitors** to the left or right of the company node (same row)
- **Global benchmarks** below or slightly offset with dashed border
- Each peer shows: company name + stock code (A-share) or country tag (global)

##### 4.5 Market Data Embedded in Nodes

- L4 (downstream) nodes MUST include customer concentration or market size
- L2 (upstream) nodes should include key supplier names
- L1 (policy) should include key policy names or demand numbers

##### 4.6 Cross-Reference with Industry-Brief

The industry-brief skill uses a similar five-layer full-chain SVG pattern. The design standards (left sidebar labels, company notation, arrow coding, post-SVG legend) are shared. The key difference: company-brief uses four layers centered on ONE company, while industry-brief uses five layers to show the FULL chain across 8-20 companies. Both skills use the same notation conventions and technical specs.

##### 4.7 A-Share Company Notation Standard (same as industry-brief)

```
公司简称(股票代码)
```
Examples: `长电科技(600584)`, `通富微电(002156)`

Global companies without A-share listing must include country/region tag:
```
台积电(台)·日月光(台)·英特尔(美)
```

##### 4.8 Arrow Color Coding

- **Cyan/blue bold arrows**: Core material/service flow (company receives or delivers)
- **Red dashed arrows**: Competitive pressure or substitution threat
- **Gray thin arrows**: Secondary or indirect relationships
- All arrows must use marker-end shapes
- Edge labels: 2-6 characters

##### 4.9 Post-SVG Layer Legend (MANDATORY)

After the SVG container, add a styled explanation box with:
- 2-column grid: what each color/layer means
- Notation conventions
- Key relationships explained

##### 4.10 Technical Specs

- viewport: ~960×720 (adjust height, minimum 600)
- Font: system sans-serif stack
- Each layer has a background rect spanning full width
- Nodes within layers are individual rects with white or light fill
- The company's own node uses accent color border (stroke-width 3)
- Drop shadows on key nodes

#### 5. Peer Comparison Table
- Columns: 公司名称 | 代码 | 核心产品/业务 | 赛道 | 与本公司关联逻辑 | 相关度 | 简要说明
- Group by relationship type: 直接竞争 / 上下游关联 / 全球参照
- 5-10 peers total

#### 6. Business Line Breakdown Table
- Columns: 业务板块 | 核心产品 | 竞争壁垒/市场地位 | 估算营收占比 | 毛利率 | 成长阶段
- 3-5 business lines

#### 7. Gap Analysis — 核心差距与情绪题材校准 (MANDATORY — This is the core section)

**Purpose**: Every company has a "story" and a "reality." This section drills into the gap between the two.

**Use a distinct purple left-border card to visually separate from other sections.**

##### 7a. 核心产品/技术与行业领先水平的差距
- Table: 对比维度 | 行业领先水平（具体公司/产品名） | 本公司现状 | 差距评估 | 追赶难度/时间
- Pick 4-5 most relevant dimensions (tech specs, scale, customers, market share, certifications)
- **Must name the leader explicitly** — never say "国际龙头" without naming it
- Rate gaps honestly: use the same badge colors (green = leading, amber = catching up, red = big gap)

##### 7b. 情绪题材"脱水"校准
- Table: 概念标签 | 市场认知/炒作逻辑 | 实际业务关联 | 题材纯度评级 | 备注
- **题材纯度评级**:
  - 🟢 基本面驱动: 概念对应主营收入/利润
  - 🟡 题材加持: 有真实业务但占比<15%
  - 🔴 概念炒作: 仅工商登记关联，无实质业绩
- Identify 3-5 concept labels, rate each, flag if 3+ are 🔴

##### 7c. 综合差距评估
- Colored synthesis box answering:
  - Is the gap closable? Timeline and catalysts.
  - If structural: why it likely won't close.
  - If niche-leading: acknowledge but note ceiling.
  - Emotion vs. Fundamentals tilt: where does this stock sit?

##### 7d. 提问聚焦 (CONDITIONAL — only if user appended a supplementary question)
- **Detection**: If the user's trigger includes a parenthetical question or a ` — ` / `？` marker, extract it as the supplementary question.
- **Placement**: Inside the Section 7 Gap Analysis card, after 7c.
- **Format**: A distinct colored sub-box (e.g., `background: #fefce8; border-left: 4px solid #f59e0b;`) with:
  - Header: `🎯 提问聚焦：[user's question]`
  - Body: 2-4 paragraphs directly answering with data/evidence
- **Answering rules by question type**:
  - *Relationship/Impact questions* (e.g., "和AI有什么关系？"): quantify revenue/profit exposure, describe transmission chain, estimate impact magnitude (强/中/弱/无)
  - *Timing questions* (e.g., "什么时候能盈利？"): timeline estimate with key milestone markers
  - *Business-line questions* (e.g., "LTCC业务占比多大？"): revenue contribution %, growth rate, competitive position
- **Tone**: Direct, specific, data-driven. Answer the question head-on.

#### 8. Core Financial Data Table
- Columns: 指标 | [Year/Quarter labels — last 4 periods from data]
- Must include: 营收(YoY%), 净利(YoY%), 毛利率, 净利率, BPS, ROE, 负债率
- Add 1-2 sentence interpretation below the table

#### 9. Industry Observations (4-6 numbered points)
- Investable/actionable insights, not textbook explanations
- Each point should have a bold lead-in phrase
- Answer "so what?" not "what is?"

#### 10. Risk Warnings (red background box)
- At least 5-6 specific, concrete risks
- Use `<strong>` for risk category labels
- Include methodology note explaining relevance ratings

#### 11. Footnotes
- Standard disclaimer about no investment advice
- Data sources and date range
- Company count breakdown

### Phase 3: Save and Render

1. Save to `/Users/zhoumi108/Documents/zhoumi108/Share/[公司简称]产业分析简报.html`
2. Open in browser: `open <path>`

## HTML Styling Standards

### CSS Baseline (must include)
```css
:root {
  --bg: #f8f9fa; --card-bg: #fff; --text: #212529;
  --text-secondary: #6c757d; --border: #dee2e6;
  --accent: <theme-color>; --accent-light: <theme-light>;
}
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
  background: var(--bg); color: var(--text); line-height: 1.65; font-size: 15px;
}
.container { max-width: 1040px; margin: 0 auto; padding: 32px 20px 48px; }
```

### Badge Colors (consistent across all themes)
- Strong/Positive: `background: #d1fae5; color: #065f46;`
- Medium/Neutral: `background: #fef3c7; color: #92400e;`
- Weak/Cautious: `background: #f3f4f6; color: #4b5563;`
- Negative/Severe: `background: #fee2e2; color: #991b1b;`

## Quality Standards

1. **Valid A-share code**: Every company in the table MUST have a 6-digit code starting with 0/3/6/8.
2. **Specific leader names**: Never say "国际龙头" without naming the specific company — Section 7a MUST include real company names.
3. **Honest gap assessment**: If the company is not in the same league as the leader, say so directly.
4. **Concept purity rigor**: Each concept label MUST be assessed against actual revenue contribution, not just business scope registration.
5. **Multi-source verification**: Cross-verify claims across company announcements + broker reports + industry media.
6. **Date awareness**: Prefer 2025-2026 data. Flag stale data explicitly.

## Quick Reference: Output Checklist

- [ ] Header with emoji, code, concept tags
- [ ] One-sentence conclusion with bold judgments
- [ ] Company overview (founding, HQ, employees, core business)
- [ ] **Knowledge graph SVG** (company-centric, upstream/downstream/peer nodes)
- [ ] Peer comparison table (5-10 companies, grouped by relationship)
- [ ] Business line breakdown table
- [ ] **Gap Analysis 7a**: product/tech gap vs named leader (table)
- [ ] **Gap Analysis 7b**: sentiment/theme reality check with purity ratings (table)
- [ ] **Gap Analysis 7c**: synthesis box (closable/structural/niche/emotion-fundamentals tilt)
- [ ] Financial data table (last 4 periods, with interpretation)
- [ ] Industry observations (4-6 points)
- [ ] Risk warnings (5-6 items, red box)
- [ ] Footnotes/disclaimer
- [ ] File saved and opened
