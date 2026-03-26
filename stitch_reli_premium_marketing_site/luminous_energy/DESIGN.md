# Design System Strategy: The Luminescent Void

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Luminescent Void."** 

In the high-stakes world of EV battery diagnostics, clarity isn't just an aesthetic—it’s a safety requirement. This system rejects the cluttered "dashboard" tropes of the energy sector in favor of an editorial, high-end experience that feels more like a premium lifestyle brand than a utility. 

We break the "template" look by utilizing **Intentional Asymmetry**. Instead of centering everything, we lean into heavy left-aligned typography contrasted against expansive, empty right-hand voids. This creates a sense of forward momentum and "breathing room" that mirrors the clean energy of the ReLi platform. We treat the screen as a canvas where the whitespace is as much a functional element as the data itself.

## 2. Colors
This system utilizes a sophisticated palette where "Near-Black" provides the gravity and "Electric Green" provides the pulse.

*   **The "No-Line" Rule:** To achieve a truly premium feel, **1px solid borders are strictly prohibited for sectioning.** We do not use lines to separate ideas. Boundaries must be defined solely through background color shifts. For example, a `surface_container_low` section should sit directly against a `surface` background to create a soft, seamless transition.
*   **Surface Hierarchy & Nesting:** Treat the UI as a series of physical layers. Use the `surface_container` tiers (Lowest to Highest) to create depth. A primary data card should be `surface_container_lowest` (#ffffff) placed upon a `surface_container_low` (#f3f3f5) section. This "tonal nesting" creates organization without visual noise.
*   **The "Glass & Gradient" Rule:** For floating navigation or high-level overlays, use semi-transparent `surface` colors with a 20px backdrop-blur. 
*   **Signature Textures:** For main CTAs and hero highlights, utilize a subtle linear gradient from `primary` (#006e28) to `primary_container` (#34c759). This prevents the "flat" look and adds a "charged" energy to interactive elements.

## 3. Typography
The typography is designed to be monumental. By using a single typeface (Inter/SF Pro) across a vast scale range, we create authority through consistency.

*   **Display (The Statement):** `display-lg` (3.5rem) and `display-md` (2.75rem) are used for hero statements. These should be tracked slightly tighter (-0.02em) to feel "machined" and precise.
*   **Headline (The Narrative):** `headline-lg` (2rem) serves as the entry point for secondary sections. 
*   **Body (The Insight):** `body-lg` (1rem) is our standard. It must always have a line height of at least 1.6 to maintain the "editorial" feel.
*   **Labels (The Data):** `label-md` (0.75rem) is used for technical battery specs, always in uppercase with increased letter spacing (+0.05em) to denote a "technical readout" aesthetic.

## 4. Elevation & Depth
In this system, depth is a product of light and tone, not shadows.

*   **The Layering Principle:** Hierarchy is achieved by "stacking." A `surface_container_highest` element naturally feels closer to the user than a `surface_dim` background. 
*   **Ambient Shadows:** If a floating effect is required (e.g., a critical alert or mobile nav), use an extremely diffused shadow: `0px 20px 40px rgba(26, 28, 29, 0.04)`. The shadow must be nearly invisible, felt rather than seen.
*   **The "Ghost Border" Fallback:** If accessibility requires a container edge, use the `outline_variant` token at 15% opacity. This creates a "Ghost Border" that defines the edge without breaking the minimalist flow.
*   **Glassmorphism:** Apply backdrop blurs to `surface_container_highest` elements when they scroll over images. This allows the "soul" of the brand's photography to bleed through the UI.

## 5. Components

### Buttons
*   **Primary:** Background `primary_container` (#34c759), text `on_primary_container`. Shape: `xl` (1.5rem/24px) or `full`. No shadow.
*   **Secondary:** Background `surface_container_highest`, text `on_surface`. 
*   **Interaction:** On hover, primary buttons should scale 1.02x with a smooth 400ms cubic-bezier transition.

### Cards (The "Diagnostic" Card)
*   **Style:** No borders. Background `surface_container_lowest`. 
*   **Spacing:** Use `spacing-8` (2.75rem) internal padding to ensure data "breathes."
*   **Layout:** Never use horizontal dividers. Separate content using `spacing-4` (1.4rem) vertical gaps or subtle `surface_variant` background blocks behind specific data points.

### Input Fields
*   **Style:** `surface_container` background. 
*   **States:** On focus, the background shifts to `surface_container_high` and a subtle `primary` glow is applied via a 2px "Ghost Border."

### Specialized: The "Health Pulse" Indicator
*   A custom component for ReLi: A high-gloss, `primary_container` circular element with a slow, 3-second opacity pulse, used to indicate "Live" battery connectivity.

## 6. Do's and Don'ts

### Do:
*   **Use Massive Margins:** Use `spacing-20` (7rem) or `spacing-24` (8.5rem) between major sections to emphasize the premium nature of the brand.
*   **Asymmetric Compositions:** Place a `display-lg` heading on the left and leave the right 50% of the grid completely empty for a high-end editorial look.
*   **Micro-Animations:** Use "Slide & Fade" entries for text (30px offset) to make the page feel like it is assembling itself during scroll.

### Don't:
*   **Don't Use Dividers:** Never use a `px` line to separate list items. Use `spacing-4` or tonal shifts.
*   **Don't Use Pure Black:** Always use `on_background` (#1a1c1d) for text to maintain a softer, more sophisticated contrast than #000000.
*   **Don't Overcrowd:** If a section feels "busy," increase the `surface` whitespace by 2x. In this system, space is the most valuable asset.