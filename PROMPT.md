# Build prompt: "Cookie Jar": a mental resilience app

> Paste everything below the line into a fresh session to build the app in one shot.

---

## Role & goal

You are a senior front-end engineer and product designer. Build a **complete, polished, production-quality single-file web app** called **Cookie Jar**, a personal vault of hard-won victories.

**The concept:** the "Cookie Jar" is a mental resilience technique popularized by David Goggins. You keep a mental (here, digital) jar of every obstacle you've overcome. When you're exhausted, doubting yourself, or want to quit, you reach into the jar and pull out a "cookie", a reminder of what you've already proven you can survive. That cookie becomes fuel to keep going.

The app must make **adding** a cookie fast and **reaching in** for one powerful.

## Hard technical constraints

- **One file: `index.html`**, with all CSS in a `<style>` tag and all JS in a `<script>` tag. Use vanilla JS (ES2020+) only: no frameworks, no build step, no CDN, no external fonts, images or network requests of any kind. It must work offline when opened straight from disk (`file://`).
- Draw every graphic (jar, cookies, icons) with **inline SVG and/or CSS**.
- Persist data in **`localStorage`** under the key `cookieJar.v1`, stored as `{ version: 1, cookies: [...] }`. Wrap every read and write in try/catch. If the stored data is corrupt, don't crash: show a toast and start empty, and keep the bad raw string under `cookieJar.v1.corrupt`.
- No `alert()` / `confirm()` / `prompt()`. Use in-app dialogs and toasts.
- The console must stay clean: no errors or warnings.

## Data model: one "cookie"

```js
{
  id: string,          // crypto.randomUUID(), with a fallback
  obstacle: string,    // REQUIRED: the obstacle I overcame, in my own words (multi-line)
  date: "YYYY-MM-DD",  // defaults to today and can be edited (many cookies are past wins)
  category: string,    // one tag
  quote: string,       // OPTIONAL: words from someone else, e.g. a grateful message from a patient
  quoteFrom: string,   // OPTIONAL: who said it, e.g. "Patient, 72", "Mom", "Coach"
  createdAt: number,   // epoch ms
  updatedAt: number
}
```

**Categories:** the presets are `Patients`, `Body`, `Mind`, `Work`, `Study`, `Life`. Each one has a distinct cookie colour or tint that stays legible on dark backgrounds. The category input also accepts a **custom category**: a free-text option (for example a "+ New category" chip) that is saved and then offered as a chip from then on. Derive the list of custom categories from the existing cookies; don't keep a separate store for it.

## Screens & features

### 1. Main screen: the jar
- The header shows the app name **COOKIE JAR** in bold condensed uppercase, with a live counter such as **"23 COOKIES"**.
- The centre of the screen is a large, beautifully drawn **glass jar** (SVG): a translucent glass body with a subtle highlight or reflection, and a dark metal lid.
- The jar **fills visibly with cookies**. Each cookie is a small SVG disc with chocolate chips and a slight per-cookie rotation, tinted by its category. Pile them from the bottom up in a natural-looking heap. Each cookie's position must be **deterministic, seeded from its id**, so the pile looks the same after a reload. Above about 80 cookies, keep the jar looking full and let the counter carry the real number.
- **Adding a cookie animates it**: it drops in from above the jar (or from the lid), bounces softly, and settles into the pile.
- Tapping the jar triggers **"Reach into the jar"** (see 3). Show a hint under the jar: *"Tap the jar when you need it."*
- **Empty state:** an empty jar, plus a short original explanation of the technique (2–3 lines) and a prominent call to add the first cookie. Do **not** seed fake data.

### 2. The **+ button**: add a cookie (core feature)
- A large, always-visible **floating action button** in the bottom-right corner, in the amber accent colour, with a "+" icon and `aria-label="Add a cookie"`.
- It opens a bottom sheet on mobile (a centred modal on desktop) titled **"BANK A COOKIE"** with these fields:
  1. **What did you overcome?** A required textarea that autofocuses and auto-grows. The placeholder is in an original gritty tone, for example *"The thing that tried to break you, and didn't."*
  2. **Date**: a date input, defaulting to today.
  3. **Category**: tappable chips (the presets plus custom ones, and a "+ New" chip).
  4. **Words that stuck with you (optional)**: a collapsible section with a `quote` textarea and a `quoteFrom` input. The helper text reads *"A thank-you from a patient, something someone said, proof it mattered."*
- Buttons: **Save to jar** (primary) and **Cancel**. `Ctrl/Cmd+Enter` saves and `Esc` cancels.
- On save, close the sheet, play the drop-in animation, bump the counter, and show a toast: *"Banked. That's yours forever."*
- Validation: you can't save if the obstacle field is blank, and the error appears inline (not as an alert).

### 3. Reach into the jar
- Triggered by tapping the jar, the **"Reach in"** button, or the `R` key.
- Animation: the lid lifts or tilts and a cookie rises out, then a **full-screen reveal card** takes over the dark screen:
  - The date (formatted, e.g. "14 MAR 2024"), the category chip, and how long ago it was ("2 years ago").
  - **The obstacle text, large and readable.**
  - If a quote exists, it appears below in large italic with a thin amber rule, followed by "— quoteFrom".
  - A small closing line in an original voice, picked at random from about 8 lines you write yourself. For example: *"You already survived this. You can survive today."* Do **not** quote real people.
- Buttons: **Another one** (picks a different random cookie and never repeats the previous one when 2 or more exist), **Edit**, and **Back to work** (closes the card).
- With 0 cookies, show a firm but kind message and an "Add your first cookie" button instead.

### 4. Browse, search, edit, delete
- A **"All cookies"** button opens a full-height panel (or a slide-over on desktop) that lists every cookie as a card: date, category chip, a 3-line clamp of the obstacle, and a quote indicator if one exists.
- **Search** across the obstacle, quote, quoteFrom and category, case-insensitive and debounced. The `/` key focuses search.
- **Filter** by category chips (multi-select), and **sort** by newest, oldest, or random.
- Tapping a card opens it in the same reveal card as section 3.
- **Edit** reuses the add sheet, pre-filled, titled "EDIT COOKIE".
- **Delete** opens an in-app confirm dialog. After deleting, show an **undo toast** for about 6 seconds.
- Results count: "Showing 7 of 23".

### 5. Backup: export & import
- In a small settings menu (a gear or "⋯" in the header):
  - **Export backup** downloads `cookie-jar-backup-YYYY-MM-DD.json` with `{ app: "cookie-jar", version: 1, exportedAt, cookies }`.
  - **Import backup** uses a file picker. Validate the shape and each cookie's fields, and skip invalid entries. **Merge by id**, so imports never duplicate: when ids collide, the newer `updatedAt` wins. Before writing anything, show a summary such as "Import 40 cookies (12 new, 3 updated, 1 skipped)?"
  - **Erase everything** is a danger action behind a confirm dialog that requires typing `ERASE`.
  - The menu shows a note that data lives only on this device and browser, and nudges the user to export regularly. It also shows the date of the last export, stored in localStorage.

## Visual design: dark & gritty

- **Palette:** background `#0a0a0a`, surfaces `#141414` / `#1c1c1c`, borders `#2a2a2a`, text `#f2efe9`, muted text `#9a958c`, **accent amber `#f5a524`** (used sparingly: the FAB, primary buttons, highlights), danger `#e5484d`. Use warm, baked category tints, e.g. Patients = honey, Body = deep red-brown, Mind = slate blue-grey, Work = steel, Study = olive, Life = terracotta. They must stay distinguishable.
- **Type:** headings in a condensed heavy system stack (`"Impact", "Haettenschweiler", "Arial Narrow Bold", "Oswald", sans-serif`), uppercase with slight letter-spacing. Body text in `system-ui`. Reveal-card text at 22–28px.
- **Texture:** a very subtle film grain or noise overlay (an inline SVG `feTurbulence` filter or a CSS gradient trick) at low opacity across the background. Keep a faint warm glow behind the jar.
- **Tone of copy:** direct, earned, no-nonsense. It encourages and never sounds cutesy. No emoji spam (one or two tasteful ones at most). All copy is **original**: don't use quotes or catchphrases from real people.
- **Motion:** smooth, physical-feeling, 150–600 ms with ease-out or spring-like curves. **Respect `prefers-reduced-motion`**: replace drops and lid animations with simple fades.
- **Responsive:** mobile-first, perfect at 360px wide, and it scales up nicely to desktop (the jar stays centred, at a max content width of about 720px). Respect safe-area insets so the FAB clears the iPhone home bar.

## Accessibility & quality bar

- Full keyboard support. Dialogs trap focus and return it to the trigger when they close. Visible focus rings in amber.
- Semantic HTML, ARIA labels on icon buttons, and the jar is a `<button>` with a descriptive label ("Reach into the jar: 23 cookies").
- WCAG AA contrast for all text. Touch targets are at least 44px.
- Keyboard shortcuts: `N` = new cookie, `R` = reach in, `/` = search, `Esc` = close. They are disabled while typing in an input. List them in the settings menu.
- Dates are handled in **local time** (no off-by-one-day UTC bugs).
- Escape or safely render all user text; never use `innerHTML` with user content.
- Write the code cleanly and organize it into clear sections (state, storage, rendering, jar drawing, dialogs, import/export, events), with brief comments.

## Acceptance checklist (verify before finishing)

1. Opening `index.html` from disk with no network works, with zero console errors.
2. **+** → type an obstacle → Save makes the cookie animate into the jar and the counter increments. It survives a reload, in the same position in the pile.
3. A cookie with a patient quote shows the quote beautifully on the reveal card.
4. Tapping the jar shows a random cookie, and "Another one" never repeats back to back.
5. Search, category filters, edit, delete and undo all work.
6. Export → Erase → Import restores everything exactly, and importing twice creates no duplicates.
7. It looks great at 360px and at 1440px, and reduced-motion mode has no movement-heavy animation.
8. Custom categories can be created and reused.

Deliver the complete `index.html`, with no placeholders, TODOs, or "rest of the code here".
