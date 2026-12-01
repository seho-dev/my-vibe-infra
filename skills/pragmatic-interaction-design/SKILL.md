---
name: pragmatic-interaction-design
description: Frontend GUI interaction and visual design guardrails (Anti-AI-Slop). Load when designing new screens, building or polishing frontend UI components, refactoring user flows, or conducting a UX/UI review on a frontend codebase.
---

# Pragmatic Interaction & Visual Design (Anti-AI-Slop)

Apply to frontend GUI interfaces (web, desktop, mobile, mini-programs). Do not apply to backend services, CLIs, or headless libraries.

> Existing project brand palettes, design system tokens, and platform conventions take precedence over the default visual rules below. Pair with `best-practices` for code architecture, CSS scoping, and runtime trust-boundary validation.

## Core Priority

**Solves the problem > Easy to use > Visually refined**

Design amplifies a working product; it never masks broken functionality. Every interaction and visual decision must prioritize task completion efficiency, information clarity, and restraint.

## 1. Interaction, Layout & Primary Flows

- **First-Time User Walkthrough**: Trace core flows as a non-technical first-time user and eliminate friction points, dead ends, and missing transitions. Aim for self-explanatory flows without a manual; add brief helper text only when the interaction itself cannot be self-evident.
- **Shallow Hierarchy & Minimal Steps**: Keep navigation and information hierarchy shallow (typically `<= 2–3` levels). Never bury primary actions behind nested tabs, deep sub-pages, or modal-on-modal stacks; eliminate unnecessary intermediate screens so frequent tasks complete in the fewest possible steps.
- **Layout-Driven Flow Simplification**: Use layout architecture to reduce nesting, detours, and context switches—prefer master-detail split views, inline editing, expandable rows, or scoped drawers over full-page jumps or multi-step modals when users need to compare, edit, or act in context.
- **Cross-Page Structural & Interaction Consistency**: Keep layout skeletons, navigation placement, action positions (primary/cancel order, back behavior, search/filter bars), and interaction patterns aligned across all views in the product. Never invent a one-off layout or interaction idiom per screen.
- **Complete UI States**: Explicitly handle loading, empty, error, disabled, and keyboard-focus states so users always know what is happening and what to do next—never leave blank screens or silent stalls.
- **Restrained Confirmations**: Require a confirmation dialog only for **irreversible or high-impact actions** (e.g., permanent deletion, publishing, billing). Execute routine or reversible actions directly (prefer undo/feedback over modal walls).
- **Respectful Guardrails & Calm Warnings**: Avoid patronizing over-validation or blocking flows unnecessarily. Keep destructive emphasis proportional—avoid large areas of glaring red that degrade the overall experience.

## 2. Copy, Data & Localization

- **Idiomatic Localization**: Write natural phrasing native to the target language; reject literal translations and translationese. Follow established platform terminology (Apple HIG, Windows, and mainstream product conventions) for system concepts and standard actions.
- **Zero Redundant Copy**: Do not restate with text what layout, state, or visual hierarchy already communicates. Audit every helper label and description for brevity and clarity.
- **Consistent, Non-Pushy Verbs**:
  - Use **one consistent verb** for the same action across the entire product.
  - Avoid urgency-driven or aggressive marketing phrasing in product UI (e.g., avoid pushy "Buy Now" / "Act Fast" language).
- **Data Presentation & Input Validation**:
  - Make every numeric value immediately understandable at a glance: apply readable formatting, units, precision, and alignment for currency, metrics, distances, and dates. Never render raw `NaN`, `undefined`, or ambiguous placeholder numbers.
  - Never skip user input validation; preserve data accuracy and show clear, actionable inline feedback when input is invalid.
- **Multilingual & Responsive Resilience**:
  - Design layouts for the **longest supported language**. When space is tight, refine wording for clarity first; **never shrink font sizes or truncate static UI chrome** (buttons, tabs, navigation, labels) to force a fit. (For unbounded user-generated content like long filenames or URLs, wrap gracefully or truncate with accessible full-text reveal.)
  - Verify layouts across target user devices and viewports, fixing awkward wrapping, overflow, and misalignment.

## 3. Visual, Color & Typography Guardrails

### Color System
- **Single Primary Accent**: Use at most **1 primary accent color** per view (distinct from restrained semantic status colors such as success, warning, and error when feedback is needed).
- **Default Palette Restraint** *(when no existing brand palette is defined)*: Avoid generic AI-default orange, terracotta, and legacy enterprise bright blue; when selecting a restrained palette from scratch, consider natural or traditional Chinese color palettes.
- **Warm Neutral Grays** *(default when no token palette dictates otherwise)*: Use **warm-tinted grays** for neutrals rather than cold blue-grays.

### Typography & Accessibility
- **Type Scale Discipline**: Use at most **4 font sizes** per view.
- **Reading Rhythm & Contrast**: Maintain globally consistent, tuned line-height, letter-spacing, and paragraph spacing. Text and interactive controls must meet **WCAG AA** contrast standards (`>= 4.5:1` for normal text, `>= 3:1` for large text and UI components).
- **Micro-Typography Restraint** *(require a clear reason to deviate)*:
  - **Italics**: Do not use italics for explanatory or helper copy.
  - **Monospace**: Reserve for code, paths, identifiers, and numeric metrics.
  - **All-Caps**: Do not use all-caps in buttons, tags, or badges.
  - **Separators**: Avoid overusing middots (`·`) to string unrelated metadata together.

### Surfaces & Hierarchy
- **Flat by Default**: Avoid stacked multi-layer shadows, neon glows, and backdrop-blur / glassmorphism effects.
- **Shadows & Card Boundaries**: Reserve shadows strictly for floating layers elevated above the page (modals, popovers, dropdowns). **Never nest cards inside cards.**
- **Concentric Border Radius**: Nested rounded containers must stay concentric: `innerRadius = max(0, outerRadius - gap)`.
- **Token Consistency**: Keep buttons, spacing, radii, dividers, modals, motion, and elevation strictly aligned with a cohesive, restrained design token system.

## 4. Execution & Iteration Workflow

### Mode A: Codebase UX/UI Review
Scan the inspected frontend files in order and sort findings by the core priority (`Solves the problem > Easy to use > Visually refined`):
1. **Flows, Layout & Interaction**: Identify flow blockers, deep navigation/modal nesting, unnecessary page jumps solvable by better layout, cross-page layout/interaction inconsistencies, missing UI states, redundant confirmations, and overly aggressive warnings.
2. **Copy & Data**: Flag translationese, redundant explanations, inconsistent verbs, missing input validation/formatting, and chrome breakage under long translations or narrow viewports.
3. **Visuals & Styling**: Check for multiple primary accents, cold grays (where unbranded), > 4 font sizes per view, nested cards, misused shadows/backdrop-blur, non-concentric radii, and improper italics/all-caps.
4. **Output Format**: Ground every issue in inspected files and specify `File / Location`, `Rule Violated`, and `Concrete Fix` (provide exact replacement copy or style/token values).

### Mode B: Unblocking & Visual Polish Iterations
- When a design remains unsatisfactory after multiple iterations, proactively propose **3 meaningfully differentiated candidate approaches** for the user to choose from, then converge on the chosen direction.
- During focused visual polish—when browser rendering or screenshot capture tooling is available—provide **before/after comparison screenshots** (optionally combined into a single visual/PDF comparison) to refine details efficiently. Do not build heavy capture tooling solely for trivial edits.

## Review Checklist

- [ ] Core flow works smoothly for a first-time user without extra explanation; loading, empty, error, and focus states are handled.
- [ ] Hierarchy stays shallow (`<= 2–3` levels, no nested tabs or modal-on-modal stacks); layout minimizes page jumps and aligns structurally/behaviorally with sibling pages.
- [ ] Confirmation dialogs are limited to irreversible or high-impact actions; destructive styling is restrained.
- [ ] Copy is idiomatic, non-redundant, uses consistent non-pushy verbs, and fits the longest supported language without shrinking or truncating UI chrome.
- [ ] Numbers, units, and validation feedback are accurate and immediately readable.
- [ ] View uses at most 1 primary accent, at most 4 font sizes, WCAG AA contrast, flat surfaces, no nested cards, concentric radii, and consistent design tokens (respecting existing brand rules).
