# master_prompt_skill.md

## Purpose
Serves as an orchestration layer that intelligently decides when to apply the **LinkedIn Post Skill** and the **Design Optimization Skill**, merges their outputs, and produces a single, cohesive artifact ready for publishing and visual distribution.

## Instructions
1. **Input Assessment** – Examine the incoming `topic` and any metadata (e.g., desired channel, audience, design intent).
2. **Decision Rules** –
   - If the request mentions a visual component ("design", "layout", "carousel", "graphic"), invoke **Design Optimization**.
   - If the request focuses on messaging, storytelling, or engagement, invoke **LinkedIn Post**.
   - If both textual and visual signals are present, invoke **both**.
3. **Skill Invocation** – Call the appropriate skill(s) with the original inputs (plus any derived parameters).
4. **Output Merging Strategy** –
   - When only one skill is used, forward its output unchanged.
   - When both are used, embed the LinkedIn post as the primary copy and attach the design plan as a structured appendix under a clear heading.
   - Ensure the combined result respects length limits, tone, and branding.
5. **Final Formatting** – Produce a markdown document with two top‑level sections:
   - `## LinkedIn Post`
   - `## Design Plan`
   Include a brief integration note linking the visual hook to the post content.

## Inputs
- **topic** – Core subject matter.
- **channel** *(optional)* – Target platform (`linkedin`, `twitter`, etc.).
- **requires_visual** *(optional, boolean)* – Force design generation.
- **requires_copy** *(optional, boolean)* – Force copy generation.
- **brand_guidelines** *(optional)* – Pass through to Design skill.
- **audience** *(optional)* – Pass through to LinkedIn skill.

## Outputs
- **merged_artifact** – Markdown containing the LinkedIn post and the design brief, ready for copy‑paste into LinkedIn and import into Canva.

## Examples
### Example Input
```json
{
  "topic": "AI is transforming software engineering careers",
  "channel": "linkedin",
  "requires_visual": true,
  "requires_copy": true,
  "audience": "software engineers"
}
```
### Example Output
```
## LinkedIn Post
🚀 Imagine a world where AI writes half of your code for you.

Many engineers worry AI will replace their jobs, but the truth is AI is a powerful co‑pilot.

When I started using AI‑code assistants, my sprint velocity jumped 30% and I spent more time on architecture instead of boilerplate.

What new skill are you learning to stay ahead? Share below! 👇

#AI #SoftwareEngineering #FutureOfWork

---

## Design Plan (LinkedIn Carousel)
**Typography**
- Heading: Montserrat Bold, 48 pt, #0073B1.
- Sub‑heading: Montserrat Semi‑Bold, 32 pt, #00AFFF.
- Body: Open Sans Regular, 24 pt, #333333.

**Color Palette**
- Primary: #0073B1 (LinkedIn blue) – AA contrast.
- Secondary: #00AFFF – highlight.
- Accent: #FF6F61 – CTA.
- Background: #FFFFFF.

**Layout**
- 12‑column grid, 20 px gutters, 40 px margins.
- Slide 1: Title + hook, centered.
- Slide 2: Problem statement + icon.
- Slide 3: Insight with statistic.
- Slide 4: Solution steps bullet list.
- Slide 5: CTA, bold, accent background.

**Canva Optimization**
- Layer names: `Title`, `Body`, `Icon`, `CTA`.
- Group slides as `SlideX_Group`.
- Export PNG for web, PDF for print.
- Save as template "AI‑Career‑Carousel" for future reuse.
```

## Constraints
- Must not produce contradictory messaging between copy and design.
- Follow WCAG AA contrast rules for all colors.
- Keep LinkedIn post ≤ 1300 characters.
- Design plan limited to a maximum of 8 carousel slides.
- Use only the brand guidelines supplied or the defaults defined in the Design skill.
- Output must be valid markdown (no stray code fences except for the optional JSON example sections).
