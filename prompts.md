# WordPress Design Prompts

Copy-paste these into Claude Code or Codex. Each prompt uses the Material Design system referenced in CLAUDE.md and builds with WordPress blocks through the MCP connection. Run `npx impeccable detect .` after every build.

---

## 1. Build a Landing Page

```
Build a landing page for a [type] company called [name]. Follow the Material Design guidelines (m3.material.io). The page needs a hero section with a headline and CTA, a features grid (3 columns), a testimonials section, and a final CTA. Use only WordPress blocks (core/group, core/heading, core/paragraph, core/columns, core/buttons, core/cover). Create the page through the MCP connection. All spacing must use 8dp grid multiples from theme.json. After building, run `npx impeccable detect .` and fix any issues.
```

## 2. Build a Pricing Section

```
Build a 3-column pricing section using WordPress blocks. Reference Nicely Done (nicelydone.club) component patterns for structure: 3 columns, middle plan highlighted, CTA below each tier. Use core/group for each pricing card, core/heading for plan names, core/list for features, core/buttons for CTAs. Follow Material Design spacing (8dp grid). Create through the MCP connection. Run `npx impeccable detect .` when done.
```

## 3. Build an Onboarding Flow

```
Build a 3-step onboarding flow for a WordPress site. Reference Mobbin (mobbin.com) patterns for user journeys. Step 1: collect name and email. Step 2: choose a plan. Step 3: confirmation. Each step is a separate WordPress page using core blocks. Progressive disclosure, one question per page. Minimal UI. Follow Material Design spacing and type scale. Create through MCP. Run `npx impeccable detect .` after.
```

## 4. Create a Custom Block

```
Create a custom WordPress block called [block-name]. [Describe what it does]. Use block.json, render.php, editor.scss, and style.scss. Follow Material Design spacing (8dp grid) and typography (modular scale). Support align wide and align full. Register a block pattern for common use cases. The block must render correctly in both the editor and front end. Run `npx impeccable detect .` when done.
```

## 5. Add Scroll Animation

```
Add a scroll-triggered text reveal animation to the hero section. Use a pattern from Motion.dev. The animation should fade in and slide up. Keep it subtle. Only add this one animation (max 2 per page per Material Design motion guidelines). Enqueue the script with wp_enqueue_script. Add through the MCP connection. Run `npx impeccable detect .` to verify no motion violations.
```

## 6. Build from Reference

```
I'm providing a screenshot of a page layout from Lapa Ninja (lapaninja.com). [attach or describe reference]. Recreate the section structure using WordPress blocks. Map each section: core/cover for hero, core/columns for grids, core/group for sections. Follow Material Design spacing (8dp grid) and type scale. Copy the structure and logic, not the exact design. Build through MCP. Run `npx impeccable detect .` after.
```

## 7. Fix Spacing to Material Design Grid

```
Audit all spacing values on this page and fix any that aren't on the 8dp grid from Material Design. Every padding, margin, and gap value must be a multiple of 8. Use theme.json spacing presets or var(--space-{n}) from tokens.css. Show what changed. Then run `npx impeccable detect .` to verify.
```

## 8. Full Design Audit

```
Run a full design audit. First run `npx impeccable detect .` and list every violation with file and line number. Then check against Material Design guidelines (m3.material.io): spacing on 8dp grid, typography following modular scale, color contrast meeting WCAG AA, motion limited to 2 animations per page. Fix all issues found by both Impeccable and Material Design checks.
```

## 9. Build a Component Library

```
Build a set of WordPress block patterns for this design system following Material Design (m3.material.io). I need: hero section (core/cover + core/heading + core/buttons), features grid (core/columns, 3 and 4 column variants), pricing table (core/group cards in core/columns), testimonial card (core/group + core/quote), CTA banner (core/group + core/buttons), and footer (core/group with core/navigation). Each pattern uses 8dp spacing from theme.json. Register in functions.php. Run `npx impeccable detect .` after.
```

## 10. Convert Static HTML to WordPress Blocks

```
Convert this static HTML/CSS page into WordPress blocks. [provide file or path]. Map each HTML section to the correct core block: div containers become core/group, headings become core/heading, paragraphs become core/paragraph, grids become core/columns, images become core/image. Follow Material Design spacing (8dp grid) and the type scale. All blocks must work in the editor. Register styles and scripts properly. Run `npx impeccable detect .` when done.
```
