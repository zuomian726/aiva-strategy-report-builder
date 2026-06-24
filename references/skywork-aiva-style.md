# Skywork AIVA Strategy Report Style

This reference captures a reusable report style extracted from the AIVA brand official account positioning strategy page.

## Positioning

Use for polished strategy reports, brand positioning proposals, social account strategy, launch planning, and project narrative systems. The artifact should feel like a premium white paper or consultant proposal, not a marketing landing page and not a dense analytics dashboard.

## Visual System

- Canvas: white background, centered document column, max width about `860px`, side padding `32px`.
- Primary color: AIVA red `#C4001C`.
- Soft accent: `#fbe9eb`.
- Text: near-black `#1a1a1a`, secondary `#4a4a4a`, muted `#8a8a8a`.
- Lines: light gray `#e6e6e6`.
- Background bands: `#faf9f8`.
- Corners: `6px` for labels, `8-16px` for report blocks.
- Typography: Apple/PingFang/Microsoft YaHei stack. Body around `15px`, line-height `1.8`.
- Tone: clean, editorial, restrained. Use red as a precise signal, not as a full-page flood.

## Layout Grammar

- Start with a centered cover:
  - small outlined kicker pill with spaced letters
  - large H1, 44-52px desktop
  - uppercase English or category subtitle with wide tracking
  - one memorable slogan with red highlight
  - concise explanatory subcopy and period/meta line
- Use numbered chapters:
  - `.sec-head`: red section number chip plus H2 on one baseline
  - `.sec-sub`: small gray explanatory subtitle
  - H3 uses a small red dot before the title
- Use document flow with generous vertical rhythm:
  - cover padding roughly `88px 32px 64px`
  - chapter top margin around `64px`
  - block margins around `18-26px`
- Prefer one-column reading, with local grids inside blocks only when helpful.

## Components

### Lead Callout

Use for the core thesis or chapter conclusion.

- Background `#faf9f8`
- Left border `4px solid #C4001C`
- Padding `18px 22px`
- Radius `0 8px 8px 0`
- Highlight keywords in red.

### Identity Hero

Use to name the project identity.

- Outer border `1px solid #e6e6e6`, radius `16px`, hidden overflow.
- Top bar: red background, white text, centered.
- Top includes small uppercase English label and large Chinese identity name.
- Bottom: 3-column role grid, each centered with icon, title, and short description.
- On mobile, stack role cards vertically.

### Step List

Use for strategic pillars, expression methods, launch stages, or operating moves.

- Vertical list with gap `12px`.
- Each step is a bordered white card, radius `12px`, padding `16px 18px`.
- Left number block: red square-ish chip, 34x34px, radius 9px.
- Right content: bold title, 13px gray description, red emphasis spans.

### Before/After Flip

Use to show category sameness versus differentiated project choice.

- Two cells and a centered arrow.
- "Bad/default" cell is neutral.
- "Good/differentiated" cell uses soft red background.
- Keep copy short and contrastive.

### Tables And Matrices

Use when comparing audiences, channels, pillars, or action systems.

- Header row red with white text.
- Cell borders light gray.
- Important keywords red and bold.
- Do not make tables overly wide; stack or simplify on mobile.

### Summary Chain

Use at the end to make the strategy retellable.

- Horizontal or wrapped chain of compact nodes.
- Red node marks the core identity or key choice.
- Arrows use red.
- Keep labels short enough to fit.

## Writing Pattern

For each chapter:

1. One sentence that states the strategic judgment.
2. One visual framework that makes the judgment memorable.
3. 3-5 execution implications.
4. A short concluding sentence that points to the next chapter.

Avoid:

- Oversized landing-page hero layouts.
- Dark dashboards unless the report is explicitly analytical.
- Generic "brand upgrade" vocabulary without project-specific meaning.
- Decorative graphics that do not explain a strategic relationship.

## HTML Implementation Notes

Use self-contained CSS when delivering a standalone page. Include:

```css
:root{
  --red:#C4001C;
  --red-soft:#fbe9eb;
  --ink:#1a1a1a;
  --ink-2:#4a4a4a;
  --ink-3:#8a8a8a;
  --line:#e6e6e6;
  --bg:#ffffff;
  --bg-2:#faf9f8;
}
body{
  margin:0;
  font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif;
  color:var(--ink);
  background:var(--bg);
  line-height:1.8;
  font-size:15px;
}
.page{max-width:860px;margin:0 auto;padding:0 32px;}
```

For private strategy reports, add `meta name="robots" content="noindex,nofollow"` when publishing.
