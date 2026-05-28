# WordPress Design System

This project follows two design authorities. Do not invent your own rules.

## Design Rules: Google Material Design

Follow the Material Design guidelines at material.io/design. Specifically:

- **Spacing:** 8dp grid. Every spacing value is a multiple of 8 (8, 16, 24, 32, 40, 48, 56, 64, 72, 80). Smaller elements like icons can use 4dp increments. Typography uses a 4dp baseline grid.
- **Layout:** Responsive column grid with breakpoints at 600dp, 905dp, 1240dp, and 1440dp. Margins scale from 16dp (mobile) to 32dp (tablet) to 200dp max (desktop). Content max width is 840dp before margin scaling kicks in.
- **Typography:** Use a modular type scale. Ideal line length is 40-60 characters. Body text should use responsive dimensions.
- **Color:** Semantic color system with proper contrast. No pure black on white. Use elevation and surface hierarchy for visual separation.
- **Motion:** Purposeful motion. No decorative animations. Use meaningful transitions that communicate spatial relationships.

Reference the full guidelines at: https://m3.material.io/

## Design Audit: Impeccable

Before any page ships, run the Impeccable audit. It checks for 27 patterns across 6 categories:

Install once:
```
npx impeccable skills install
```

Run on every build:
```
npx impeccable detect .
```

The 6 categories it audits:
- **AI Slop Tells:** gradient text on headings, side-tab accent borders, purple/violet gradients, cyan-on-dark palettes, dark mode with glowing accents, border + border-radius clashes
- **Typography:** overused fonts (Inter, Roboto) without differentiation, flat type hierarchy, single font families
- **Color & Contrast:** WCAG AA violations, gray text on colored backgrounds, pure black/white combinations
- **Layout & Composition:** nested cards, monotonous spacing, everything-centered layouts
- **Motion:** bounce/elastic easing, layout property transitions
- **Quality:** tiny body text, cramped padding, long line lengths, small touch targets

Fix everything Impeccable flags before shipping. No exceptions.

## WordPress Block Rules

Everything built through the MCP connection must use WordPress Gutenberg blocks. No raw HTML blocks unless there is no native equivalent.

When creating pages:
- Use `core/group` for sections with `layout: { type: "constrained" }`
- Use `core/heading` with correct hierarchy (h1 once per page, h2 for sections, h3 for subsections)
- Use `core/columns` for multi-column layouts with `isStackedOnMobile: true`
- Use `core/cover` for hero sections
- Use `core/media-text` for alternating image + text
- Use `core/buttons` for CTAs, one primary per section
- Use `core/image`, `core/paragraph`, `core/list` for content
- Use `core/separator` for section dividers
- Use `core/spacer` with 8dp multiples for spacing between sections

When creating custom blocks:
- Start with `block.json` to define attributes and supports
- Use `render.php` for front-end output
- Editor styles must match front-end styles
- Support `align` (wide, full) for layout flexibility
- Register block patterns for reusable sections

Spacing between sections: `var(--wp--style--block-gap)` or 64px (8x8dp).
Spacing within sections: use 8dp grid multiples from theme.json spacing presets.
Content max width: 800px. Wide width: 1200px.

## WordPress Coding Standards

- Tabs for indentation in PHP, spaces in JS/CSS
- Use `wp_enqueue_script` and `wp_enqueue_style` for all assets
- Sanitize all outputs: `esc_html`, `esc_attr`, `esc_url`
- Use transients for expensive queries
- Never query the database directly, use `WP_Query` or the REST API
- All blocks must work in the editor and on the front end

## Resources

| Resource | URL | Use for |
|----------|-----|---------|
| Material Design | m3.material.io | Design system reference (spacing, type, color, motion) |
| Lapa Ninja | lapaninja.com | Full-page landing page inspiration |
| Nicely Done | nicelydone.club | Component patterns by type |
| Mobbin | mobbin.com | User flow reference (onboarding, checkout, signup) |
| Motion | motion.dev | Copy-paste animation patterns |
| Impeccable | impeccable.dev | Design audit before shipping |
| AirLift | wordpress.org/plugins/airlift/ | WordPress performance optimization |
