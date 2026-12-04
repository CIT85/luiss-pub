# Mobile Device Usage for Ages 10–15

**Description:** Navigating the Screen Age: Healthy Tech Habits for Tweens & Teens

**Key Facts:** 
1. Screen-Free Bedrooms at Night: Keep charging stations in a central household location overnight to protect sleep hygiene and prevent late-night scrolling.
2. Tech-Free Zones & Times: Designate specific times—such as family meals and homework blocks—as device-free to encourage focus and face-to-face interaction.
3. Open Digital Dialogue: Maintain regular, non-judgmental conversations about online safety, cyberbullying, and privacy settings rather than relying solely on monitoring software.
4. Curated App & Media Exposure: Encourage age-appropriate creative platforms, educational tools, and communication apps while limiting exposure to algorithmically driven infinite feeds.

## Page 1: Home
```text
Smartphones and mobile devices are now a central part of growing up, serving as essential tools for schoolwork, social connection, and daily entertainment. For children aged 10 to 15, learning to navigate this digital landscape responsibly is critical to their development, health, and personal safety. Setting thoughtful, balanced boundaries during these formative years helps young users enjoy the benefits of technology while building digital resilience and healthy online habits.

Research shows that key developmental milestones—such as sleep quality, attention spans, and physical activity—are directly impacted by screen habits, with excessive pre-bedtime screen time significantly interfering with natural sleep cycles. Additionally, high social media engagement among 10-to-15-year-olds strongly influences self-esteem, making early education around screen time limits and positive digital citizenship essential. By establishing supportive routines, families can foster a balanced relationship with personal technology.
```

## Page 2: Empowering the Next Generation of Responsible Digital Citizens
```text
# Core Principles of Our Approach
Empowerment Over Restriction: Teaching youth why boundaries exist so they build self-discipline and long-term healthy habits.
Parent-Child Collaboration: Involving tweens and teens in setting their own device rules to increase accountability and trust.
Prioritizing Offline Well-Being: Ensuring screen time never replaces physical activity, face-to-face social connections, or restful sleep.
```
## Week 4: Design & Layout
* Primary Color (#005a9c):
Rationale: A deep, professional blue that conveys trust, stability, and focus—ideal for a guide focused on structured mobile device boundaries, educational technology, and digital well-being for families.
* Accent Color (#ef3e42):
Rationale: A vibrant red that provides strong visual contrast, making it perfect for drawing attention to critical warnings, key tips, or important lifestyle milestones (such as sleep hygiene and screen-free zones).
* Text / Background (#ffffff with dark text):
Rationale: Crisp white backgrounds combined with dark text ensure maximum legibility and readability across all desktop and mobile screens for parents, educators, and young readers.
Headings & Body Text Stack:
* font-family: Arial, Helvetica, sans-serif;
Rationale: A clean, modern sans-serif font stack ensures maximum legibility and readability across all devices (desktops, tablets, and mobile phones).
* Fallback Mechanics: Arial is the primary modern sans-serif typeface, backed up by Helvetica for systems where Arial isn't available, and ending with the generic browser default sans-serif to guarantee consistent rendering everywhere.
## Design Spec.##
## 1. Color Palette
* **Primary Color (`#005a9c`):** 
  * *Role:* Used for major headings (`h1`), navigation bar backgrounds, footers, and structural branding.
  * *Rationale:* A deep, professional blue that conveys trust, stability, and focus—ideal for educational guidelines and digital well-being.
* **Accent Color (`#ef3e42`):** 
  * *Role:* Used for subheadings (`h2` bottom border accents) and interactive callouts.
  * *Rationale:* A vibrant red that provides strong visual contrast to draw attention to critical warnings and key lifestyle milestones.
* **Text / Background (`#ffffff` with dark text `#222222`):** 
  * *Role:* Used for page backgrounds and main body text.
  * *Rationale:* Crisp white and dark gray ensure maximum legibility and readability across all screens.

## 2. Typography & Font Stack
* **Font Stack:** `font-family: Arial, Helvetica, sans-serif;`
* *Rationale:* A clean, modern sans-serif font stack guarantees high readability across desktops, tablets, and mobile devices, maintaining a consistent visual hierarchy for readers.

## 3. CSS Architecture & Organization (The Cascade)
* **Stylesheet:** External stylesheet (`css/style.css`) linked across all HTML pages.
* **Organization Structure:**
  * **Top of file:** General page elements (`body`, `h1`, `h2`, `nav`, `.site-footer`) ordered to leverage the CSS cascade.
  * **Bottom of file:** Specific component classes (`.swatch`, `.primary`, `.accent`, `.text`) for the color palette documentation page.

## 4. File Structure
* `index.html` – Home page introducing healthy digital habits and core principles.
* `part2.html` – Empowering digital citizens section.
* `palette.html` – Visual color swatch guide documenting design choices.
* `css/style.css` – Shared external stylesheet.
## Week 5: Accessibility & Layout

### Accessibility: REMs vs. Pixels (px)
We transitioned our font sizes from fixed pixels to relative REM units to ensure the website is fully accessible and responsive. REMs allow typography to scale smoothly according to user browser settings and accessibility preferences, giving users direct control over their viewing experience rather than locking text into rigid pixel sizes.

### The Box Model: Padding vs. Margin
We utilized the CSS box model to style our `.cta-box` component effectively, using both padding and margin to create proper visual breathing room:
* **Padding:** Applied inside the box (30px) to separate the content (heading, paragraph, and button) from the outer border, ensuring the text doesn't feel crammed against the edges.
* **Margin:** Applied outside the box (`margin: 60px auto;`) to push surrounding page elements away and perfectly center the container horizontally across wide screens.

## Week 7 Engineering Notes

### Selector Specificity Scores (`0, ID, Class/Attribute/Pseudo-class, Type`)
* **`section.cta-box` — Specificity `0, 1, 1`** (1 class `.cta-box` + 1 type `section`)
* **`section.cta-box h2` — Specificity `0, 1, 2`** (1 class `.cta-box` + 2 types `section`, `h2`)
* **`section.cta-box p` — Specificity `0, 1, 2`** (1 class `.cta-box` + 2 types `section`, `p`)

### Why These Scores Override Global Styles
* **Overriding `section` (`0, 0, 1`):** `section.cta-box` scores `0, 1, 1`, beating the generic `section` rule (`0, 0, 1`) so only the CTA box gets the subtle texture background, custom spacing, and border without altering other `<section>` blocks.
* **Overriding `h2` (`0, 0, 1`):** `section.cta-box h2` scores `0, 1, 2`, beating the global `h2` rule (`0, 0, 1`) so the CTA heading can remove the bottom border (`border-bottom: none`) and apply `text-shadow` for readability over the texture while keeping global `h2` styles intact everywhere else.
* **Overriding `p` (`0, 0, 1`) and avoiding clutter:** `section.cta-box p` scores `0, 1, 2`, beating global `p` rules (`0, 0, 1`) to apply `text-shadow` and high-contrast text color directly inside the textured card without adding extra classes to the HTML.
## Week 8 Engineering Notes

1. **The "Why" Behind the Breakpoint:** Choosing a `700px` threshold (`@media (min-width: 701px)`) gives side-by-side `.feature-grid` content—such as the family rules and outdoor health figures alongside their text blocks—enough horizontal room so neither column feels cramped or forces narrow line lengths. Below that width, keeping `grid-template-columns: 1fr` lets images and text stack naturally on phones and smaller viewports without horizontal crowding.

2. **Alignment Logic:** Browsers apply default outer `margin` and inner `padding` (especially `padding-left` for bullet indentation) to `<ul>` elements. Those built-in offsets push the `<nav>` list off-center or downward relative to `.brand-logo` inside the Flexbox row (`.site-header .wrapper`). Zeroing out `margin: 0; padding: 0; list-style: none;` on `nav ul` and using `gap` on the flex container instead of margins on `<li>` keeps the logo and navigation links level along the same baseline.

3. **Nesting Benefits:** Placing `@media (min-width: 701px)` directly inside `.feature-grid` keeps the mobile-first base layout and the desktop `1fr 1fr` column override together in one place. Rather than hunting through the bottom of `css/style.css` to see how a grid changes at wider screens, anyone reading or maintaining the stylesheet sees the complete behavior of `.feature-grid` in a single block.
## Week 9 Sub Pages

1. **The "Why" Behind the Topic of the Subpages:**
   - **`part2-ages.html` (Ages 10 vs. 13: Adjusting Phone Rules Under One Roof):** Relates directly to `part2.html` (Empowering Digital Citizens) by expanding on how collaborative boundaries work in real life when parenting two different developmental stages at once—contrasting a guided starter setup for a 10-year-old with earned autonomy for a 13-year-old. It is accessible site-wide from the main navigation bar (`Ages 10 vs. 13`) and linked directly inside the content at the end of `part2.html`.
   - **`tips-routines.html` (Weekday & Weekend Screen Routines That Stick):** Relates directly to `tips.html` (Practical Tips for Healthy Digital Habits) by turning standalone tips like screen-free pockets and central charging stations into a repeatable daily and weekly schedule (after-school reset, staggered bedtime charging, offline weekend anchors, and a Sunday family sync). It is accessible site-wide from the main navigation bar (`Daily Routines`) and linked directly inside the second tip card on `tips.html`.