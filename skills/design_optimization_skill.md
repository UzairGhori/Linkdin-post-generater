# design_optimization_skill.md

## Purpose
Provides a systematic, reusable approach to design layouts that respect brand guidelines and are optimized for Canva. The skill outputs a detailed design brief that can be handed to a designer or used directly in Canva.

## Instructions
1. **Brand Guidelines** – Define typography, color palette, and rules for consistency.
2. **Typography** – Specify font families, pairings, hierarchy (H1, H2, body).
3. **Colors** – List primary, secondary, accent colors with contrast ratios.
4. **Layouts** – Recommend grid system, spacing, mobile‑first layout logic.
5. **Canva Optimization** – Describe layer naming, reusable components, export‑ready formats.
6. **Template Reuse** – Suggest how to turn the layout into a Canva template for future posts.

## Inputs
- **topic** – Core subject of the visual content.
- **design_type** *(optional)* – e.g., LinkedIn carousel, single image, infographic.
- **brand_guidelines** *(optional)* – Existing brand rules to follow. If omitted, defaults are provided.
- **dimensions** *(optional)* – Desired canvas size (default 1200 × 628 px for LinkedIn).

## Outputs
- **design_plan** – Structured JSON/YAML (or markdown) containing:
  - Typography rules
  - Color palette with HEX codes and usage notes
  - Layout grid description (columns, gutters, margins)
  - Layer naming convention
  - Export formats (PNG, PDF, MP4 if animation)
  - Template reuse notes

## Examples
### Example Input
```json
{
  "topic": "AI is transforming software engineering careers",
  "design_type": "LinkedIn carousel",
  "dimensions": "1200x628"
}
```
### Example Output (markdown)
```
**Design Plan – LinkedIn Carousel**

**Typography**
- Heading: Montserrat Bold, 48 pt, uppercase, primary color #0073B1.
- Sub‑heading: Montserrat Semi‑Bold, 32 pt, secondary color #00AFFF.
- Body: Open Sans Regular, 24 pt, dark gray #333333.

**Color Palette**
- Primary: #0073B1 (LinkedIn blue) – > 4.5:1 contrast on white.
- Secondary: #00AFFF – use for highlights.
- Accent: #FF6F61 – call‑to‑action accents.
- Background: #FFFFFF.

**Layout**
- 12‑column grid, 20 px gutters, 40 px margins.
- Slide 1: Title + hook, centered.
- Slide 2: Problem statement, left‑aligned, supporting icon.
- Slide 3: Insight with statistic, centered, large number.
- Slide 4: Solution steps, bullet list, right‑aligned.
- Slide 5: CTA, bold, accent color background.

**Canva Optimization**
- Name layers as `Title`, `Body`, `Icon`, `CTA`.
- Group related elements (e.g., `Slide1_Group`).
- Use Canva “Copy style” for consistent text.
- Export as PNG (web) and PDF (print).

**Template Reuse**
- Save as a Canva template named "AI‑Career‑Carousel".
- Create placeholder frames for future copy.
```

## Constraints
- Must respect WCAG AA contrast for text vs background.
- Font sizes should be legible on mobile (minimum 12 pt for body).
- Keep hierarchy clear: H1 > H2 > body.
- Export formats limited to Canva‑compatible types.
- Do not exceed 5‑8 slides for carousel to maintain engagement.
