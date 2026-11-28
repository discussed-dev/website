# Discussed Website Design System

## Design Context

### Users

Primary users are developers, technical readers, founders, and other high-signal internet users who want to understand what a page is, why Discussed is useful, and whether they should trust it enough to install or eventually pay for it. They arrive with limited patience and a bias toward utility over marketing. The site should help them quickly grasp the product's value, credibility, and privacy posture without forcing them through hype-heavy persuasion patterns.

### Brand Personality

Discussed should feel smart, trustworthy, and restrained. The tone should communicate calm technical confidence: sharp and credible, but never loud, salesy, or self-consciously "AI." The product helps users extract signal from online discussion, so the brand should feel like signal too: clear, composed, and useful.

### Aesthetic Direction

The website should inherit the extension's visual language rather than behave like a generic SaaS landing page. Default to a light-first presentation with dark mode supported as a secondary adaptation rather than a separate equal-weight theme. Favor a restrained technical aesthetic with some editorial clarity: strong typography hierarchy, measured whitespace, compact information blocks, subtle surface treatment, and minimal but deliberate polish. Use the finalized extension brand assets as the canonical identity:

- Header / landing presentation: `extension/logos/final/discussed-logo.svg`
- Brand icon / favicon contexts: `extension/logos/final/discussed-mark-brand.svg`
- Never use the toolbar-optimized mark as the website's primary brand mark

Visually, the brand palette should follow the finalized logo system rather than the temporary blue placeholder previously used in `website/`. Warm brand tones from the logo are allowed, but should be applied with restraint. Avoid decorative gradients, exaggerated glow effects, oversized AI-product hero art, or startup-template visual language.

### Design Principles

1. Product truth over marketing theater. The page should explain real utility, privacy characteristics, and workflow value before trying to sell.
2. Calm technical confidence. Favor clarity, precision, and credibility over excitement, novelty, or hype.
3. Light-first brand coherence. Website decisions should align with the extension's existing light-first UI and finalized logo system, while still remaining usable in dark mode.
4. Reduced AI smell. Do not use generic AI tropes such as glowing orbs, neon gradients, abstract magic visuals, empty claims about intelligence, or inflated "assistant" language.
5. Conversion through trust. Because the site may later serve as a download and payment surface, every design choice should support trust-building: legible hierarchy, explicit privacy posture, concrete product evidence, and restrained calls to action.
6. Dense enough to be useful, open enough to breathe. Information should be easy to scan quickly, but the layout should not feel cramped or overly dashboard-like.
7. Accessible by default. Maintain WCAG AA contrast, visible focus states, keyboard-friendly interactions, and support reduced-motion preferences whenever animation is introduced.

## Visual thesis

Discussed should feel like an editorial reading companion built into the browser: quiet, precise, and credible, with the real product carrying more visual weight than decorative UI.

## Content plan

- **Hero:** identify Discussed, state what it finds, offer installation, and show the extension working.
- **Support:** explain the three-step workflow in a scannable numbered sequence.
- **Detail:** expose the concrete technical and privacy properties that differentiate the extension.
- **Final CTA:** provide one last direct installation choice without adding a new marketing claim.

Each section has one job and one dominant visual idea. Do not add sections solely to create visual variety.

## Interaction thesis

- The product demo loops silently without native player chrome.
- Reduced-motion visitors see the static product poster instead of the loop.
- Links and installation actions use short color transitions to clarify hover state.
- Keyboard focus is immediate and high-contrast.

Do not add entrance sequences, scroll-linked animation, parallax, or decorative motion. The product demo is the only autoplay exception because it directly demonstrates the extension.

## Typography

- **Display:** Fraunces Variable for page and section headings only.
- **Body and UI:** Instrument Sans Variable.
- Use at most these two families.
- Headings use normal display weight rather than fake bold or italic emphasis.
- Paragraphs use plain sentences without highlighted keywords, decorative strikes, or marketing fragments.

## Color

### Light

- Background: `#FAFAF8`
- Primary text: `#1A1A1A`
- Muted text: `#6B6B6B`
- Accent: `#C2410C`
- Accent hover: `#A83A0B`
- Border: `#E5E5E3`

### Dark

- Background: `#111113`
- Primary text: `#E8E8E6`
- Muted text: `#999999`
- Accent: `#F06D2D`
- Accent hover: `#F5824C`
- Border: `#2A2A2C`

The off-white background mirrors quiet reading surfaces rather than a yellow paper effect. Burnt orange comes from the Discussed mark and is the only accent. Do not introduce gradients, framework semantic colors, tinted icon containers, or atmospheric glows.

## Layout and rhythm

- The default content shell is `64rem`; product-led media may use a wider shell up to `72rem`. Text always starts on the `64rem` edge, so in the hero only the demo extends past it.
- Body copy should remain between `32rem` and `42rem` for comfortable reading.
- Create hierarchy through width, alignment, whitespace, and type scale.
- Vary section composition intentionally; do not repeat the same centered heading, equal-column grid, divider, and spacing pattern through the page.
- Prefer ordered lists, aligned rows, and open columns over cards.
- Use a small `0.375rem` radius only for interactive controls and real media boundaries.

## Hero

- The product name must be visible in the first viewport.
- Use one headline, one supporting sentence, one installation group, and one product demo.
- The demo poster must show Discussed itself, not only the underlying webpage.
- Loop the video silently without native controls so it reads as a product demonstration rather than embedded media.
- Do not place the hero inside a decorative card, glass panel, gradient, or fake browser frame.

## Installation actions

- Chrome and Firefox are slightly preferred because they use verified browser-store installation paths.
- Edge remains slightly quieter because it installs through the Chrome Web Store until its own listing is live, but it keeps the same control structure and size.
- Use outlined actions throughout; stronger border and text contrast distinguish the store links without creating one dominant filled button.
- Labels describe the action: add to a browser.
- Edge copy must disclose that installation goes through the Chrome Web Store. Do not pin extension versions on the site; they go stale with every release.
- Keep controls at least `44px` high and use a modest radius, never a pill.

## Responsive behavior

- Start with one-column mobile flow and move to multi-column composition only when both text and media remain readable.
- The Hero text must appear before the demo in source order.
- Installation actions may wrap but must not overflow.
- Avoid fixed heights; respect browser UI through normal document flow.

## Accessibility

- Include a visible-on-focus skip link.
- Use semantic heading order, lists, navigation labels, and landmarks.
- Keep all small text and focus indicators at WCAG AA contrast.
- Provide a text description for the silent demo and preserve reduced-motion behavior.
- Do not communicate meaning through color alone.

## Anti-slop checks

Reject these defaults unless a future requirement provides a specific reason:

- Rounded card grids and feature icon tiles
- Pill-shaped controls, badge collections, and glowing status dots
- Gradients, glassmorphism, oversized shadows, and tint-on-tint icons
- Emoji as decoration
- All-caps micro-label grids
- Empty claims, punchy triads, and repeated slogans
- Monospace terminal styling outside code

The system is intentionally restrained, but restraint alone is not the goal. Every section must still make the product easier to understand or install.
