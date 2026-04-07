# Design System Document

## 1. Overview & Creative North Star: The Architectural Editorial
This design system is built to transform a high-volume promotional e-commerce platform into a sophisticated, curated experience. While the core DNA is rooted in business-oriented functionality, the visual execution departs from the standard "retail grid" in favor of an **Architectural Editorial** approach.

The Creative North Star is **"The Refined Curator."** We move beyond a simple list of products to create a digital showroom that feels intentional, spacious, and authoritative. By utilizing extreme typography scales and "The No-Line Rule," we replace visual clutter with structural elegance. The system leverages the weight of the deep navy (`primary`) against the airiness of light cyan (`secondary`) to guide the eye through complex inventories without overwhelming the user.

---

## 2. Colors
Our palette is engineered to provide professional depth through tonal layering rather than high-contrast borders.

### Primary Spectrum
* **Primary (`#0D1D64`):** Used for foundational elements and high-authority type.
* **Primary-Container (`#0D1D64`):** Ideal for header backgrounds or deep-hero sections.
* **Secondary (`#00677F`):** Our action color. This cyan variant provides high visibility for e-commerce conversion.

### The "No-Line" Rule
Traditional 1px borders are strictly prohibited for sectioning or container definition. Boundaries must be established through:
* **Background Shifts:** Using `surface-container-low` (#F4F3F3) against `surface` (#FAF9F9).
* **Tonal Transitions:** A clean break from white to a very light grey creates a more premium, modern feel than a "box" ever could.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of fine paper.
* **Base:** `surface` (#FAF9F9)
* **Floating Elements:** `surface-container-lowest` (#FFFFFF)
* **Recessed Elements:** `surface-container` (#EEEEEE)

### The "Glass & Gradient" Rule
To add visual "soul," use subtle gradients on primary CTAs (from `#00093E` to `#0D1D64`). For floating navigation or search bars, apply **Glassmorphism**: use `surface-container-lowest` at 80% opacity with a `20px` backdrop-blur to allow product colors to softly bleed through the interface.

---

## 3. Typography
We utilize a dual-typeface system to balance authority with readability.

* **Display & Headlines (Work Sans):** These are our "Editorial" anchors. Use `display-lg` for hero statements with tight letter spacing. The geometric nature of Work Sans provides the "Business-Oriented" confidence required for corporate clients.
* **Title & Body (Inter):** Chosen for its exceptional legibility in dense product descriptions and data-heavy e-commerce grids.
* **Hierarchy Note:** Maintain a high contrast between headline sizes and body copy. A large `headline-lg` paired with a modest `body-md` creates an upscale, magazine-like feel.

---

## 4. Elevation & Depth
Depth is a tool for focus, not just decoration.

* **The Layering Principle:** Achieve lift by stacking. Place a `#FFFFFF` (`surface-container-lowest`) card on top of a `#F4F3F3` (`surface-container-low`) section. This "Soft Lift" communicates hierarchy through color logic rather than drop shadows.
* **Ambient Shadows:** Use only for high-interaction floating elements (e.g., a "Cart Preview"). Shadows must be large, diffused, and tinted.
* *Blur:* 32px | *Spread:* -4px | *Color:* `on-surface` (#1A1C1C) at 6% opacity.
* **The "Ghost Border" Fallback:** If a border is required for accessibility, use the `outline-variant` token at 15% opacity. Never use 100% opaque lines.

---

## 5. Components

### Product Cards
* **Layout:** Forbid divider lines. Use `1.5rem` of vertical white space between the product image and the title.
* **Surface:** Use `surface-container-lowest` (#FFFFFF) with a `DEFAULT` (0.25rem) corner radius.
* **Interaction:** On hover, the card should transition to a `surface-bright` state with a subtle Ambient Shadow.

### Buttons
* **Primary:** Solid `primary` background. Typography is `label-md` in uppercase with 0.05em tracking for a premium feel.
* **Secondary:** Solid `secondary` background. Use for "Add to Cart" to draw the eye.
* **Tertiary:** No background or border. Use `primary` text with a subtle underline that appears only on hover.

### Input Fields
* **Style:** Minimalist. Use a `surface-container` background with a `Ghost Border`.
* **Focus State:** The border transitions to `secondary` (#00677F) with a 2px thickness to signal activity without cluttering the screen.

### Category Chips
* **Interaction:** Pill-shaped (`full` roundedness). Use `surface-container-high` for unselected and `primary` for selected states. Forbid the use of icons inside chips unless strictly necessary for functionality.

---

## 6. Do's and Don'ts

### Do
* **Do** use asymmetrical layouts for Hero sections (e.g., text aligned left, image offset to the right bleeding off the grid).
* **Do** prioritize white space. If you think there is enough padding, add 16px more.
* **Do** use the `secondary` cyan sparingly as a "high-velocity" highlight color.

### Don't
* **Don't** use black (`#000000`). Use `tertiary` (#101010) or `on-surface` (#1A1C1C) for much softer contrast.
* **Don't** use standard 1px grey dividers to separate list items. Use tonal background shifts or increased spacing.
* **Don't** stretch images. In the product grid, all images must be contained in a `surface-container-highest` square or 4:5 aspect ratio box to maintain alignment.