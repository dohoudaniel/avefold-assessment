# Codex prompts

The five prompts I gave Codex, in order. The full chat with Codex's replies is here:
https://chatgpt.com/s/cx_6b2696668db481919791592b9d76f32a

## 1. Initial build
Requirements, real content and the two extra features.

```text
Create a responsive personal profile card webpage in one index.html file with CSS and JavaScript included. No frameworks, no external libraries, no build step. Create the file in this project folder.

CONTENT (use this real information, not placeholders)
- Name: Daniel Favour Dohou
- Role: Backend Software Engineer
- Location: Lagos, Nigeria
- Bio (one line): "I build reliable backend systems and APIs for real products."
- Avatar: my initials "DD" in a circle (no image file).
- Three technical skills, shown as buttons: "Python & Django", "PostgreSQL", "Docker"
- Links: GitHub https://github.com/dohoudaniel , LinkedIn https://linkedin.com/in/dohoudanielfavour , Portfolio https://dohoudanielfavour.me
- Email: dohoudanielfavour@gmail.com

REQUIREMENT 1: LIGHT/DARK MODE TOGGLE
- One toggle button that switches the whole page between light and dark themes.
- Use CSS custom properties for all colours so the switch is one attribute change on the root element.
- On first visit, follow the system setting (prefers-color-scheme).
- Save the user's choice in localStorage so it survives a reload. Wrap storage access in try/catch so the page still works if storage is blocked.
- The button's icon and aria-label must always describe the current state.
- Apply the saved theme before the page paints, so there is no flash of the wrong theme on reload.

REQUIREMENT 2: RESPONSIVE LAYOUT
- Mobile-first CSS. The card fills the width with comfortable padding on a 360px phone and is centred with a max width on desktop.
- No horizontal scrolling at any width from 320px to 1920px.
- Skill buttons and links wrap cleanly. Tap targets are at least 44px tall.

REQUIREMENT 3: CLEAN, USER-FRIENDLY INTERFACE
- Clear visual hierarchy: name, then role, then bio, then skills, then links.
- Readable font sizes, generous spacing, and colour contrast that meets WCAG AA in both themes.
- Visible focus outlines for keyboard users. Everything must be usable with Tab and Enter only.
- A smooth theme transition, disabled when the user has prefers-reduced-motion set.

REQUIREMENT 4: ADDITIONAL FUNCTIONAL FEATURES
A. Interactive skills (main extra feature). Clicking a skill button shows a short panel under the skills with where I used it. Only one panel is open at a time, clicking the active skill closes it, and the button uses aria-expanded. Text for each:
  - Python & Django: "Built the backend and payment webhooks for Lune, a hiring platform."
  - PostgreSQL: "Designed the data models behind Smart ATS, an AI career platform."
  - Docker: "Containerised my Django services for consistent deployments."
B. Copy email button. Copies my email with the Clipboard API and shows "Email copied!" for 2 seconds in an aria-live region. If copying fails or the API is unavailable, show the email as selectable text with the message "Copy failed. Select the email above."

CODE QUALITY
- Semantic HTML: main, article, header, h1, ul, button, a.
- Keep all text content for the skills in one JavaScript object so it is easy to edit.
- Small, readable functions with short comments explaining the theme logic, the skills logic and the copy logic.
- No inline event handlers. No console errors.

WHEN YOU FINISH
1. Explain how to open the page in my browser.
2. Give me a numbered manual test checklist covering every requirement above, including what I should see at 375px wide and after a reload.
3. List any assumptions you made and anything you could not verify yourself.
```

## 2. First redesign
The page worked but looked like a plain form.

```text
The page works but the visual design is weak. Redesign the UI in index.html without removing any functionality (theme toggle with persistence, interactive skills panel, copy email, accessibility). Keep it one file, no libraries.

LAYOUT
- Make it a true card: max-width about 440px, centred horizontally and vertically in the viewport. On a 1366x768 laptop the whole card must be visible without scrolling when no skill panel is open.
- Centre-align the header: avatar, name, role, location stacked and centred.
- Reduce the name to about 1.75rem. Role in the accent colour, location smaller and muted.
- Remove the visible "Technical skills", "Links" and "Email" headings. Keep them for screen readers with a visually-hidden class, and separate sections with spacing and thin dividers instead.

VISUAL IDENTITY
- Pick ONE accent colour and use it consistently (avatar, role text, active skill, primary button, focus ring). Everything else is neutral.
- Avatar: larger (about 88px), gradient fill in the accent colour with white initials and a subtle ring.
- Add a small status pill under the location: a green dot and "Open to remote roles".
- Page background: a subtle gradient or soft radial glow behind the card, not a flat colour. Card gets a soft shadow and 20px radius.

MAKE THE THREE KINDS OF CONTROL LOOK DIFFERENT
- Skills: small rounded chips. Default is a neutral outline; the selected chip is filled with the accent colour. Add a short muted hint above them: "Tap a skill to see where I've used it."
- Skill panel: a tinted box with an accent left border that slides open smoothly (respect prefers-reduced-motion).
- Links: a row of three quiet icon-plus-label links (inline SVG icons for GitHub, LinkedIn and a globe), with no pill backgrounds. Underline or accent colour on hover.
- Copy email: the ONE primary button on the card. Full width, solid accent fill, with the email address shown in muted text above it. On success the button text briefly changes to "Copied ✓".
- Theme toggle: an icon-only round button in the top-right corner of the card (sun or moon inline SVG), with an aria-label saying the action, e.g. "Switch to dark mode".

DARK THEME
- Near-black page background, with a clearly lighter card surface so the card stands out. Use a 1px border slightly lighter than the card.
- Use a brighter tint of the accent in dark mode so contrast still meets WCAG AA.

POLISH
- Hover, active and focus-visible states on every interactive element.
- Consistent 8px spacing scale.
- At 360px wide the card keeps 16px side margins and nothing wraps awkwardly.

When done, list what you changed and give me an updated manual test checklist.
```

## 3. Second redesign: desktop layout
The centred card had no real desktop layout, so I moved to a two-column grid that restacks on mobile.

```text
Redo the visual design and layout of index.html. Keep all existing functionality (theme toggle with persistence and no flash on reload, skills with detail text, copy email with fallback, keyboard and screen-reader support). One file, no libraries, no external fonts.

DESIGN DIRECTION
Restrained, typographic, engineer-built. Think of a well-set technical document, not a landing page. Specifically AVOID: gradients, glows, glassmorphism, purple or indigo, pill-shaped buttons, centred text, heavy shadows, emoji, decorative blobs.

- Fonts: system UI stack for text; system monospace stack for small labels and metadata.
- Colour: neutrals plus ONE accent, a deep green (around #0F766E in light theme, a lighter tint of it in dark theme). Accent is used only for the role line, the selected skill, links on hover and the focus ring.
- Light theme: warm off-white page, white card, near-black text. Dark theme: near-black page, slightly lighter card, off-white text. Both must meet WCAG AA.
- Shapes: 6px corner radius everywhere, 1px hairline borders, no drop shadow or a barely visible one.
- All text left-aligned.
- Section labels are visible, small, uppercase monospace with letter spacing: "ABOUT", "SKILLS", "CONTACT".

DESKTOP LAYOUT (viewport 800px and wider)
- One card, max-width about 880px, centred on the page, fully visible without scrolling on 1366x768.
- CSS Grid with two columns separated by a 1px vertical divider.
- Left column (about 40%): a square monogram "DD" (64px, 1px border, monospace, no fill colour), then name, role, "Lagos, Nigeria · UTC+1", and a plain-text line with a small green dot: "Available for remote roles". Below that, CONTACT: the three links as a vertical list of text links each ending with an arrow (↗), then the email in monospace with a compact "Copy" button beside it. On success the button reads "Copied" for 2 seconds.
- Right column (about 60%): ABOUT with the one-line bio, then SKILLS. The three skills are a vertical list of selectable rows on the left of this column, and the detail text for the selected skill is shown beside them. One skill is always selected (the first by default), so there is never an empty panel. The selected row has an accent left border and bolder text.
- Theme toggle: a small square icon button (inline SVG sun/moon) in the card's top-right corner, aria-label states the action.

MOBILE LAYOUT (below 800px)
- Single column, 16px page margins, card fills the width.
- Order: monogram and identity, ABOUT, SKILLS, CONTACT.
- Skills become a horizontal row of three equal-width buttons with the detail text shown underneath.
- Links stay a vertical list with full-width 44px tap targets. Email and Copy button on one row, wrapping cleanly at 320px.
- No horizontal scroll from 320px upward.

INTERACTION AND ACCESSIBILITY
- Skill buttons use aria-pressed (or proper tab semantics) and are operable with keyboard.
- The detail text is in an aria-live="polite" region.
- Visible focus-visible outlines in the accent colour.
- Transitions are short (150ms) and disabled under prefers-reduced-motion.

When done, summarise what you changed and give me a manual test checklist for 1366px, 800px, 375px and 320px widths.
```

## 4. Fixes and additions
Skills rendered in HTML, links opening in new tabs, richer skill detail, live local time and Save contact.

```text
Improve index.html with the fixes and additions below. Keep the current visual style, theme logic and accessibility. One file, no libraries, no external fonts.

FIXES
1. Progressive enhancement: put the three skill buttons and the first skill's detail directly in the HTML so they are visible even if JavaScript fails. JavaScript should only add the selection behaviour. Keep the skill content in one JS object, and make sure the HTML and the object cannot drift apart silently (add a comment noting they must match).
2. External links (GitHub, LinkedIn, Portfolio and the project links) must open in a new tab with target="_blank" and rel="noopener noreferrer", and their accessible names should say "opens in a new tab".
3. Centre the "DD" text inside the monogram box.

ADDITIONS

A. Richer skill detail
The detail panel now shows, for the selected skill: the project name as a small heading, one sentence on what I built, one line starting with "Result:" and a link to the project. On desktop the panel should use the free space in the right column so the column no longer looks empty. On mobile it stays under the three skill buttons. Content:

- Python & Django
  Project: Lune Hire
  Built: The Django backend for a hiring platform where candidates prove their skills through assessments, including Paystack and Flutterwave payments.
  Result: Fixed a billing bug where renewing users were debited but marked as failed, by building a payment webhook system.
  Link text: "Visit lunehire.com" -> https://lunehire.com

- PostgreSQL
  Project: Smart ATS
  Built: The PostgreSQL data models behind an AI career platform that reviews CVs and matches skills.
  Result: Served 300+ users and 150+ CV reviews, and its skill taxonomy now powers Lune Hire through an API.
  Link text: "Visit Smart ATS" -> https://smart-ats.algorithmia-se.com

- Docker
  Project: Lune Hire (local environment)
  Built: A Docker Compose setup that runs Django, PostgreSQL, Redis and Celery as separate services from one image.
  Result: The full stack starts with one command and behaves the same on every machine.
  Link text: "See my GitHub" -> https://github.com/dohoudaniel

Keep the existing behaviour: exactly one skill is always selected, the first by default, buttons use aria-pressed, and the detail region is aria-live="polite".

B. Live local time
Change the location line to "Lagos, Nigeria · HH:MM local time", using Intl.DateTimeFormat with timeZone "Africa/Lagos" and a 24-hour clock, updating every minute. Put the time in a <time> element with a valid datetime attribute. If Intl time zones are unsupported or throw, fall back to the static text "Lagos, Nigeria · UTC+1". The static fallback should also be what is in the HTML before JavaScript runs.

C. Save contact
Add a "Save contact" button next to the Copy button. It downloads a vCard file named daniel-favour-dohou.vcf, generated in the browser with a Blob. Fields: full name "Daniel Favour Dohou", title "Backend Software Engineer", email dohoudanielfavour@gmail.com, URL https://dohoudanielfavour.me. No phone number. Use vCard version 3.0 with CRLF line endings. Revoke the object URL after the download starts. Show "Contact saved" in the existing status region for 2 seconds.

D. Metadata
Add a meta description, and a theme-color meta tag that updates to match the active theme.

CONSTRAINTS
- Do not change the colour palette, fonts, radius or the two-column desktop / single-column mobile layout.
- The card must still fit a 1366x768 viewport without scrolling on desktop.
- No horizontal scroll from 320px wide upward. The Copy and Save contact buttons must wrap cleanly at 320px.
- Keep visible focus outlines, 44px minimum tap targets and prefers-reduced-motion support.
- No console errors.

WHEN YOU FINISH
1. List exactly what you changed.
2. Give me a numbered manual test checklist covering: both themes and reload, each skill and its link, the live time, copy email, save contact (and how to verify the .vcf opens correctly), keyboard-only navigation, widths 1366px, 800px, 375px and 320px, and how to test with JavaScript disabled.
3. List anything you could not verify yourself.
```

## 5. Consistency fix
The project link was missing the ↗ arrow the contact links have.

```text
The project link in the skill detail panel opens in a new tab but has no ↗ arrow, unlike the contact links. Make it consistent, then tell me how to verify it.
```
