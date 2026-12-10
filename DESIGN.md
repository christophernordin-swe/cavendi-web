# Design: Cavendi

This is the locked system. Every Hallmark run reads this file first, and every page uses it. Change it on purpose: the file is the rule.

This system was chosen to move **away** from the current cavendi.se. The content and facts carry over (see *Brand truth* and *Content* below). The look does not.

## System
- Genre: editorial
- Shape of the first page: Long Document (02). The site reads like a published report: a firm that has run its own studies since 2010 should look like it publishes them.
- Theme: Almanac
- Axes: mid/grotesk-sans/chromatic-magenta · posture: restrained

## Tokens
`tokens.css` is the source of truth. The roles:
```css
:root {
  --color-paper: oklch(84% 0.012 245);  --color-paper-2: oklch(81% 0.012 245);  --color-paper-3: oklch(77% 0.012 245);
  --color-sheet: oklch(93.5% 0.008 245);
  --color-ink: oklch(16% 0.020 245);  --color-ink-2: oklch(24% 0.018 245);  --color-muted: oklch(38% 0.016 245);
  --color-rule: oklch(73% 0.013 240);  --color-rule-2: oklch(32% 0.018 240);
  --color-accent: oklch(45% 0.180 350);  --color-accent-2: oklch(37% 0.160 350);  --color-accent-ink: oklch(97% 0.006 245);  --color-focus: oklch(46% 0.190 350);
  --font-display: "Hanken Grotesk", ui-sans-serif, system-ui, sans-serif;  --font-body: "Newsreader", ui-serif, Georgia, serif;  --font-outlier: "IBM Plex Mono", ui-monospace, monospace;
  --radius-card: 0;  --radius-pill: 2px;  --rule-hair: 1px;  --rule-bar: 2px;  --shadow-card: none;
  --tracking-display: -0.02em;  --display-weight: 600;
}
```
The spacing scale, the type scale, the easings and the durations come from the scaffold and live in `tokens.css`.

## Controls
- Primary: magenta fill (`--color-accent`, `--color-accent-ink` text) · 2px radius · Hanken Grotesk 500, sentence case
- Secondary: 1px ink hairline outline · same radius and height
- Links: ink, with a 1px magenta underline that thickens on hover. Magenta stays under 5% of any screen.

## Motion
- Character: still. Only state changes move (a row tints on hover, an underline thickens). No reveals, no fade-ups and no count-ups. Under reduced motion everything ends at once.

## Exports
`tokens.css` in this project. Tailwind, DTCG or shadcn blocks are added here on request.

---

## Brand truth (read from cavendi.se, 2026-12-10)
Source: https://cavendi.se/ and its Elementor kit CSS (`post-1389.css`, `post-9.css`) and font CSS. These values came from the live site, not from memory. They are kept here as **evidence and as the look to leave behind**. They are not this site's palette.

- Name: Cavendi Management Consulting. Legal entity: Cavendi Sweden AB.
- Logo: a lowercase "cavendi" wordmark with "MANAGEMENT CONSULTING" set beneath it. It exists only as a white PNG: `/wp-content/uploads/2026/10/cavendi-logo-320.png`. The icon is a "c" at `/wp-content/uploads/2026/10/cavendi-ikon-c.png`. **The new paper is light, so the logo needs an ink (dark) version, ideally an SVG. Ask for it; never redraw it.**
- Current palette (Elementor globals): primary `#0A5D66`, deep teal surface `#08464D`, text `#1A1B1C`, pale teal `#C2D6D9`, `#E7EFEF`, lavender-grey `#D3CEDA`, secondary `#7D6B91`, accent `#FF7163` (declared, barely used), sage `#7BA98D`, yellow `#F8CC67`, sand `#D0C7BF`, greys `#898C8E` `#C9C9C9` `#F3F3F3`.
- Current type: Staatliches (condensed, uppercase) for every heading and button; Noto Sans for the body; Roboto is declared but unused.
- Current build: WordPress 7.2 with the Astra theme and Elementor 4.3.5.

## The current site, so the new one can differ from it
- A dark teal hero with a white line-drawn tree and owl (`start-hero-trad-hel-scaled.jpg`), and the headline set right in condensed uppercase.
- Every section is split in two: a big uppercase head on the left and body copy on the right. One section is a dark teal rounded card.
- Buttons are small, uppercase and condensed, on pastel tags (pale teal or lavender) with a 6px radius.
- Every block fades up as it scrolls into view.
- The footer is a dark teal band.

**The new site rejects all of that.** It has no dark teal bands, no uppercase condensed type, no pastel tag buttons, no illustration hero and no fade-ups. Its heads are sentence case on a light slate paper, with serif prose, square corners, rules and figures.

## Content to carry over (verbatim, in Swedish; the site is `sv-SE`)
- **Nav:** Vilka vi är (/team/) · Vad vi gör (/vad-vi-gor/) · Jobba hos oss (/jobba-hos-oss/) · Kontakta oss (/kontakta-oss/)
- **Hero:** "För varje kund. Med varje kund."
- **Areas:** "Finance. Risk. Technology." Supporting copy: "De mest affärskritiska frågorna stannar sällan inom ett område. Vi arbetar i gränslandet mellan verksamhet, regelverk och teknik – och leder gärna förändringen hela vägen, från strategi till genomförande." / "Som oberoende rådgivare utgår vi alltid från våra kunders behov. Vi bygger lösningar som fungerar även när vi inte längre är på plats."
  - Finance: "Effektiva arbetssätt, system och organisationer för ekonomifunktionen – från strategi till införande."
  - Risk: "Regelefterlevnad och affärsnära riskhantering inom bland annat GDPR, AML, DORA och ESG." The full list is GDPR, AML, Solvency II, DORA, ERM, ESG, and Business Ethics and anti-corruption.
  - Technology: "Teknik- och leverantörsval som utgår från verksamhetens behov och skapar mätbart affärsvärde."
- **People:** "Kunnande som syns. Engagemang som märks." The site says its most experienced consultants have worked for over 20 years. The team has 20 consultants, listed on /team/ with photos and phone numbers.
  - Contacts: partners Jonas Höijer, Martin Öhrberg and Petter Diurlin; associate partners Daniel Filipovic, Christopher Nordin and Emelie Németh.
- **Research:** "Från erfarenhet till insikt." The firm has run its own studies since 2010. Latest study: *Bokslutsbarometern 2025* (PDF at `/wp-content/uploads/2026/10/Cavendi-Bokslutsbarometern-2025.pdf`).
- **Careers:** the "Utveckling", "Utmaning" and "Trygghet" sections. Lines: "Vi söker alltid fler av er som det finns få av." and "Kom och ta en fika med oss så att vi kan berätta mer!" There are photos from company trips to Svalbard and Niehku (Riksgränsen).
- **Footer:** info@cavendi.se · Cavendi Sweden AB, Birger Jarlsgatan 32b, 114 29 Stockholm · LinkedIn (`linkedin.com/company/cavendi-management-consulting`) · Integritetspolicy (/integritetspolicy/)

## Material
- **Real:** everything listed above, the team portraits, the trip photographs and the Bokslutsbarometern PDF.
- **Absent:** client logos, testimonials, case studies and outcome metrics. The site has none, so the new site invents none (Floor 8). Any findings from the barometer must be taken from the PDF itself.
- **To decide:** whether "Finance / Risk / Technology" or "Bokslutsbarometern" leads the first screen.
