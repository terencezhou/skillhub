---
name: industry-brief
description: Generate a structured HTML brief analyzing an A-share industry theme or sector. Covers 8-20 companies across the industry chain with sub-sector grouping, market data, and competitive landscape. Use when the user says "A股产业简报：XXX" or "A股产业分析「XXX」".
---

# A-Share Industry / Theme Brief — Panoramic HTML Generator

## Trigger Patterns

The user will say any of:
- "A股产业简报：XXX" (e.g., "A股产业简报：MLCC", "A股产业简报：PCB")
- "A股产业简报 XXX"
- "A股产业分析「XXX」"
- "A股题材分析「XXX」"

Where `XXX` is the industry or theme (e.g., "存储芯片上游设备", "HBM产业链", "算力租赁").

**Optional supplementary question**: The user MAY append a parenthetical question or a ` — ` separated question to any trigger, e.g.:
- "A股产业简报：HTCC（它和AI算力有什么关系，影响程度怎么样？）"
- "A股产业分析：存储芯片上游设备 — 国产化率最高的环节是哪个？"
- "A股产业简报：PCB（汽车电子占比多大？）"

When a supplementary question is detected, extract it and add a dedicated "提问聚焦" section to the HTML report (see Section 7.5 below).

## Core Constraints

1. **A-Share Only**: Focus exclusively on A-share listed companies or companies with IPO filings under review.
2. **Industry Panorama, Not Single Company**: Cover 8-20 companies across the value chain. This is NOT a single-company deep dive.
3. **Structured HTML Output**: Every response MUST produce a complete, self-contained HTML file. Do NOT output plain text analysis.

## Workflow

### Phase 0: Confirm Scope

Before searching, assess the theme's breadth. If it spans more than 3 distinct sub-sectors, ask the user ONE clarifying question.
- "自动驾驶" → too broad, ask to focus
- "MLCC" → narrow enough, proceed

### Phase 1: Multi-round Search

1. **Broad sweep**: `A股 [theme] 上市公司 产业链 2025 2026`
2. **Sub-sector breakdowns**: One search per sub-sector
3. **Key verification**: Search specific companies + key relationships
4. **Cross-verify** with announcements, broker reports, industry media

### Phase 2: Build the HTML (MANDATORY STRUCTURE)

#### 1. Header (dark gradient background)
- Title: e.g., "🔬 A股[产业名称]产业分析简报"
- Subtitle: scope, date, reading time
- Pick color based on industry type (see Color Palette below)

#### 2. One-Sentence Conclusion
- The single most important takeaway about this industry.
- Should capture: market size trend, competitive dynamics, key investable angle.

#### 3. Screening Logic Box
- Table: ✅ 纳入 (inclusion criteria with examples) and ❌ 排除 (exclusion criteria with reasons)

#### 4. Industry Chain Knowledge Graph (MANDATORY — SVG)

The SVG MUST use the **five-layer vertical architecture** pattern. This is a non-negotiable design standard.

##### 4.1 Five-Layer Structure

Every industry chain SVG MUST contain these five layers, top to bottom:

| Layer | Label (left sidebar) | Content | Background Color | Purpose |
|-------|---------------------|---------|------------------|---------|
| **L1** | 上游：原材料/设备 | Raw materials, equipment, precursors | Light gray (#f1f5f9→#e2e8f0) | What feeds the industry? |
| **L2** | 中游：核心制造 | Manufacturing process chain OR core processing | Gray (#e2e8f0→#cbd5e1) | How is it made? |
| **L3** | 产品形态 | Output product types / categories | Blue (#dbeafe→#bfdbfe) | What does it produce? |
| **L4** | 应用场景 | End-use application domains | Red (#fef2f2→#fee2e2) | Where is it used? |
| **L5** | 终端产品/客户 | Specific terminal products, brands, or customers | Yellow (#fef3c7) or light gray | Who buys it? |

**Exception**: If the industry doesn't naturally fit 5 layers (e.g., a pure-service industry), L2+L3 may be merged, or L5 omitted. Minimum 4 layers. Do NOT reduce to fewer than 4.

##### 4.2 Left Sidebar Labels

- A **68px-wide label column** on the left side of each layer row
- Label text rotated 90° (transform="rotate(-90, x, y)")
- Background color matches the layer's fill gradient
- Labels: 上游原材料 · 中游制造/工艺 · 产品形态 · 应用场景 · 终端产品

##### 4.3 Process Chain in L2 (for Manufacturing Industries)

When the industry has a manufacturing process, L2 MUST show the **sequential process steps** as a horizontal chain:

- **Individual step nodes** (small rectangles, ~92×58px) connected by arrows (→)
- **Key step highlighted** with amber border (#f59e0b, stroke-width 2) — this is the "core barrier" step
- **Below the process chain**: A row of manufacturer nodes listing A-share + global companies at their correct positions
- Each manufacturer node shows: company name (stock code) + 1-line role description

Example (HTCC):
```
流延成型 → 打孔填孔 → 丝网印刷 → 叠层层压 → ⭐高温共烧 → 镀镍/金 → 钎焊测试
         ───────── 核心制造厂商 ─────────
  京瓷(日·69%)  中瓷电子(003031)  灿勤科技(688182)  ...
```

##### 4.4 Market Data Embedded in Nodes

Product-type nodes (L3) MUST include market share percentages in small text:
- Example: "全球市场~70.6% · AI核心品类"
- Application nodes (L4) MUST include key quantitative drivers
- Example: "功耗550→1000W · 刚需散热"

##### 4.5 Bottom Summary Bar

Below L5, add a **market data summary bar** spanning the full SVG width:
- Line 1: Market size, CAGR, major players' share, trend
- Line 2 (smaller): Key constraints or risks
- Background: light (#f8fafc), thin border

##### 4.6 A-Share Company Notation Standard

Every A-share company in the SVG must follow this format:
```
公司简称(股票代码)
```
Examples: `中瓷电子(003031)`, `三环集团(300408)`

Global companies without A-share listing must include country/region tag:
```
京瓷(日·全球~69%)
```

##### 4.7 Arrow Color Coding

- **Red bold arrows**: Core AI/computing transmission path (primary受益)
- **Blue arrows**: Secondary transmission path (光模块/CPO等)
- **Gray thin arrows**: General industry flow
- All arrows must use marker-end shapes
- Edge labels: 2-6 characters, positioned beside the arrow

##### 4.8 Post-SVG Layer Legend (MANDATORY)

After the SVG container, add a styled explanation box:
- 2-3 column grid explaining what each layer represents
- Color code explanations
- Notation conventions (公司名(代码) = A-share, red arrows = core path, etc.)
- This helps readers who are seeing the diagram for the first time

##### 4.10 Cross-Reference with Company-Brief

The company-brief skill uses a similar four-layer company-centric SVG pattern. The design standards (left sidebar labels, company notation, arrow coding, post-SVG legend) are shared. The key difference: industry-brief uses five layers to show the FULL chain, while company-brief uses four layers centered on ONE company.

##### 4.9 Technical Specs

- viewport: ~960×840 (adjust height based on complexity, minimum 700)
- Font: system sans-serif stack
- Drop shadows on layer background rects (filter="url(#shadow)")
- Each layer has a background rect spanning full width
- Nodes within each layer are individual rects with white fill
- Company nodes use a slightly different fill (often the layer's gradient color)
- Core barrier steps use amber highlight (#fef3c7 fill, #f59e0b border)

#### 5. Core Company Table (THE MAIN CONTENT)
- Grouped by sub-category with colored tag rows matching the SVG
- Columns: 公司名称 | 代码 | 核心产品/业务 | 所属环节 | 关联逻辑 | 相关度(徽章) | 简要说明
- Target 8-20 companies
- Sort by relevance within each group

##### 5.5 Category Grouping Rules (MANDATORY REVIEW)

1. **"Same upstream, same downstream" test**: Two companies belong together ONLY if they share similar suppliers AND similar customers
2. **"代工/组装" must be its own category** — never mix with 零部件 makers
3. **Default to splitting**: A 1-company category is better than a wrong grouping
4. **Category count**: Aim for 4-7. <3 = over-aggregation; >8 = fragmentation
5. **Sanity check**: "Would this company's management agree with this label?"

#### 6. Sub-Sector Data / Market Overview (when applicable)
- Market size, growth rates, localization rates, key trends
- Table or structured list format

#### 7. Industry Observations (4-6 numbered points)
- Investable/actionable insights
- Focus on competitive dynamics, technology trends, policy impact
- Answer "so what?" — not textbook explanations

##### 7.5 提问聚焦 — Supplementary Question Deep-Dive (CONDITIONAL)

**Only include if the user appended a supplementary question to the trigger.**

- **Detection**: Parenthetical `（...）` or ` — ...` or `？` in the trigger string.
- **Placement**: A separate card between Industry Observations (Section 7) and Risk Warnings (Section 8). Use a distinct colored box (e.g., `background: #fefce8; border-left: 4px solid #f59e0b;`).
- **Header**: `🎯 提问聚焦：[user's question]`
- **Body**: 2-4 paragraphs directly answering the question.
- **Answering rules by question type**:
  - *Relationship/Impact* (e.g., "和AI有什么关系？"): describe the transmission chain from this industry to the topic, estimate impact magnitude, identify which sub-sectors benefit most.
  - *Comparison* (e.g., "国产化率最高的是哪个环节？"): rank sub-sectors by the metric asked, give specific numbers.
  - *Timing* (e.g., "什么时候国产替代能突破？"): timeline estimate with milestone markers.
- **Tone**: Direct, concise, data-driven.

#### 8. Risk Warnings (red background box)
- At least 4-5 specific risks — industry-level, not single-company
- Include methodology note

#### 9. Footnotes
- Disclaimer
- Data sources and date range
- Company count breakdown

### Phase 3: Save and Render

1. Save to `/Users/zhoumi108/Documents/zhoumi108/Share/[产业简称]产业链简报.html`
2. Open in browser: `open <path>`

## Color Palette by Industry Type

| Industry | Accent | Header Gradient | Category Tag BG |
|----------|--------|-----------------|-----------------|
| 半导体/电子 | `#0891b2` (cyan) | `#164e63 → #0891b2` | `#cffafe` |
| 设备/制造 | `#2563eb` (blue) | `#1e293b → #2563eb` | `#dbeafe` |
| 材料/化工 | `#7c3aed` (purple) | `#4c1d95 → #7c3aed` | `#ede9fe` |
| 软件/平台 | `#0d9488` (teal) | `#0f766e → #14b8a6` | `#ccfbf1` |
| 军工/航天 | `#dc2626` (red) | `#7f1d1d → #dc2626` | `#fecaca` |
| 新能源/电力 | `#059669` (green) | `#064e3b → #059669` | `#d1fae5` |
| 一般/其他 | `#475569` (slate) | `#1e293b → #475569` | `#e2e8f0` |

## Badge Colors (consistent)
- Strong/Positive: `background: #d1fae5; color: #065f46;`
- Medium/Neutral: `background: #fef3c7; color: #92400e;`
- Weak/Cautious: `background: #f3f4f6; color: #4b5563;`
- Negative/Severe: `background: #fee2e2; color: #991b1b;`

## CSS Baseline
```css
:root { --bg: #f8f9fa; --card-bg: #fff; --text: #212529; --text-secondary: #6c757d; --border: #dee2e6; --accent: <theme-color>; --accent-light: <theme-light>; }
* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif; background: var(--bg); color: var(--text); line-height: 1.65; font-size: 15px; }
.container { max-width: 1040px; margin: 0 auto; padding: 32px 20px 48px; }
```

## Quality Standards

1. **A-Share only**: Valid 6-digit codes (0/3/6/8 prefix)
2. **Category review mandatory**: Every company must pass "same upstream, same downstream" test
3. **8-20 companies**: Too few = incomplete; too many = unfocused
4. **Multi-source verification**: Cross-verify key claims
5. **Date awareness**: Prefer 2025-2026 data
6. **Conservative rating**: If no direct evidence, rate "中" or "弱"

## Quick Reference: Output Checklist

- [ ] Header with emoji title and industry scope
- [ ] One-sentence conclusion
- [ ] Screening logic (✅/❌)
- [ ] **Knowledge graph SVG** (full industry chain, colors match table)
- [ ] **Category review passed** (same upstream/downstream test)
- [ ] Core company table (8-20 companies, grouped by sub-sector)
- [ ] Sub-sector data / market overview
- [ ] Industry observations (4-6 points)
- [ ] Risk warnings (4-5+ items, red box)
- [ ] Footnotes/disclaimer
- [ ] File saved and opened
