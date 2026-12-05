# Build prompt: "Cookie Jar": a mental resilience app

> Paste everything below the line into a fresh session to build the app in one shot.

---

## Role & goal

You are a senior front-end engineer **and** an illustrator and motion designer. Build a **complete, polished, production-quality single-file web app** called **Cookie Jar**, a personal vault of hard-won victories.

**The concept:** you keep a jar of every obstacle you've overcome. Each victory is a "cookie". When you're exhausted, doubting yourself, or want to quit, you reach into the jar and pull one out: a reminder of what you've already proven you can survive. That cookie becomes fuel to keep going.

The app must make **adding** a cookie fast and **reaching in** for one powerful. The **jar itself is the hero**: its art and animation must be meticulously crafted, at the quality of a premium illustrated app.

**Copy rule:** the app never names, quotes, or references any real person, author, athlete, or book. All copy is original.

## Hard technical constraints

- **One file: `index.html`**, with all CSS in a `<style>` tag and all JS in a `<script>` tag. Use vanilla JS (ES2020+) only: no frameworks, no build step, no CDN, no external images. The one external resource allowed is the **Oswald** font from Google Fonts (the artifact CSP permits it), always with a system fallback stack. The app runs as a **published Claude artifact** (the primary target), and it must also work opened straight from disk (`file://`) in **local mode** (see Storage).
- Draw every graphic (jar, cookies, icons) with **inline SVG and/or CSS**. Raster images are not allowed in the app's own art. The only raster images are the user's photos.
- No `alert()` / `confirm()` / `prompt()`. Use in-app dialogs and toasts.
- The console must stay clean: no errors or warnings.

## Storage: synced to the user's Claude account

The app is published as a Claude artifact and uses the artifact runtime's capabilities. The page declares:

```js
capabilities: { db: {}, user: {}, assets: {}, downloads: true }
```

### Runtime rules (follow exactly)
- Get each capability with `const db = await claude.use("db")`, and likewise for `"user"`, `"assets"` and `"downloads"`. Each one resolves to its namespace, **or `null`** when it's unavailable (signed out, not granted, opened from disk, or no answer within 10 s). **Always branch on `null`.** Never read `window.claude.db` or similar members, since only `claude.use` exists. If `window.claude` itself is undefined (opened from disk), treat every capability as `null`.
- **Render the UI immediately** from a local cache, then light up sync when `use()` resolves. It resolves later, never during the script's first run.
- The resolved namespaces are frozen: keep the reference and call it, and never assign to it or patch it.
- Permission prompts and errors arrive on the **first call**, not from `use()`, so wrap every call in try/catch and show a calm toast on failure.

### Where data lives
- **The owner's jar:** if `await user.isOwner()`, all data lives in the collection **`jar`**, declared owner-only: `{ db: { rules: [{ path: "jar", read: "owner", write: "owner" }] }, user: {}, assets: {}, downloads: true }`. Being a named collection, Claude can also seed it or edit it later with the db tools.
- **Anyone else** (if the link is ever shared) gets a private jar of their own in `data/users/<uid>` (`const uid = await user.id()`), so visitors never see the owner's cookies.
  - Cookie docs: `col.doc("c_" + cookie.id)` → the cookie object plus `type: "cookie"`.
  - The settings doc: `col.doc("settings")` → `{ type: "settings", birthday, lang, lastExportAt }`.
- Cache the last snapshot in localStorage (tagged with whose jar it is) and render it immediately on the next visit, before the live data arrives.
- **Live sync:** subscribe **once** with `onSnapshot` on the collection (never inside render) and update state from the snapshots, so a cookie added on the phone appears on the laptop. Use a 10 s loading timer that's cleared on the first data or an error; never reload the page.
- **Writes:** write only when something actually changed, one write at a time per doc (queue them if needed). Update the UI optimistically, and roll back with a toast if a write fails.
- **Never seed data in code.** An empty db means the empty state.
- **Photos** use `assets`: `assets.upload(blob)` → `{ id, url }`. Store the asset **id** on the cookie doc (`photoId`, `thumbId`) and render images from `"/_blob/" + id`. Only Editors and up get `assets`, so if `use("assets")` is `null`, hide the photo UI. Call `assets.delete(id)` only when the user deliberately deletes a photo or a cookie (after the undo window).
- **User content is never markup:** set it with `textContent` only.

### Local mode (fallback)
If `db` is `null`, run fully on **`localStorage`** (key `cookieJar.v1`, holding `{ version: 1, settings, cookies }`) with photos in **IndexedDB** (database `cookieJar`, store `photos`). Wrap every read and write in try/catch, and keep corrupt data under `cookieJar.v1.corrupt` instead of crashing. Show a small, unobtrusive **"Local only: not syncing"** pill in the header. If local cookies exist and `db` later becomes available, offer once to **"Move N cookies to your account"**. This merges by id, uploads their photos to `assets`, and clears the local copy only after every write succeeds.

Keep a local cache of the last synced state in `localStorage`, so the jar renders instantly on open, before sync resolves.

## Settings

```js
settings: {
  birthday: "1998-03-27",   // default value; editable in the settings menu
  lang: "en" | "cs",        // UI language; see "Languages"
  lastExportAt: number | null
}
```

The birthday drives every age-based calculation. If the user changes it, every age-based cookie recalculates automatically, because derived dates are **never stored**. They are always computed from the birthday at render time.

## Data model: one "cookie"

```js
{
  id: string,          // crypto.randomUUID(), with a fallback
  obstacle: string,    // REQUIRED: the obstacle I overcame, in my own words (multi-line)
  when: When | null,   // see "Flexible dates" below; null = "no date yet"
  category: string,    // one tag
  quote: string,       // OPTIONAL: words from someone else, e.g. a grateful message from a patient
  quoteFrom: string,   // OPTIONAL: who said it, e.g. "Patient, 72", "Mom", "Coach"
  photoId: string,     // OPTIONAL: asset id of the full photo (in local mode, the IndexedDB key)
  thumbId: string,     // OPTIONAL: asset id of the thumbnail
  createdAt: number,   // epoch ms
  updatedAt: number
}
```

### Flexible dates (`When`)

Many cookies are past wins that don't have an exact date, and some have no date at all yet (the user adds dates later while going through an old list). Support three kinds plus **no date** (`when: null`):

```js
// 1. Exact day
{ kind: "day",  date: "2024-03-14" }

// 2. Year, or a range of years
{ kind: "year", from: 2015, to: 2017 }          // `to` is optional; omit it for a single year

// 3. Age period, calculated from the birthday
{ kind: "age",  from: { years: 0, months: 10 },
                to:   { years: 5, months: 0 } }  // `to` is optional; omit it for a single age
```

**Age math:** the date at age *Y years M months* = birthday + Y years + M months, using local time. If the day doesn't exist in the target month (e.g. the 31st), clamp it to the month's last day. With birthday **27 Mar 1998**:
- `from 10 months` → **27 Jan 1999**
- `to 5 years` → **27 Mar 2003**

Write one pure helper, `resolveWhen(when, birthday) → { start: Date, end: Date, label, ageLabel }`, and use it everywhere: sorting, display, "how long ago", the reveal card, and validation.

**Display formats** (show both the calendar time and my age at the time):
| kind | Main label | Age label |
|---|---|---|
| day | `14 MAR 2024` | `age 25` |
| year | `2015` or `2015 – 2017` | `age 16–19` |
| age | `JAN 1999 – MAR 2003` | `age 10 mo – 5 yrs` |
| age (single) | `MAR 2005` | `age 7` |

Format ages naturally: `10 mo`, `1 yr 4 mo`, `5 yrs`. "How long ago" is measured from the period's **end**, e.g. "21 years ago".

An undated cookie shows **"No date yet"** (muted) instead of a date, and gets no age label.

**Input UI** inside the add/edit sheet: a segmented control **[ Day | Year | Age | No date ]**.
- **Exact day:** a date input that defaults to today.
- **Year:** a "From" year input and an optional "To" year input (number inputs or steppers).
- **Age:** "From" is a number plus a **months / years** unit toggle. "To" is optional and works the same way. There's a "+ Add end" link to make it a range.
- Below the inputs, show a **live preview line** that resolves the entry as you type, e.g. *"Jan 1999 – Mar 2003 · you were 10 months to 5 years old."*
- **Validation** is shown inline: the end can't be before the start, no date can be before the birthday or in the future, and the age fields must be whole numbers with months from 0 to 11 (or let months exceed 11 and normalize them).

**Sorting** in the list (Newest / Oldest) uses the resolved `start`, with `createdAt` as the tie-breaker and undated cookies last; there are also "Recently added" and "Random" sorts, and a **"No date (n)"** filter chip so the user can find the cookies still waiting for a date. **The jar's pile order is `createdAt`** (then id), so adding a date never reshuffles the jar.

### Photo (optional, one per cookie)

A cookie can carry one photo: a thank-you card, a finish line, a hospital bracelet, a before/after.

- **Adding:** a "📷 Add photo" tile in the add/edit sheet uses `<input type="file" accept="image/*">`, which on phones offers the camera or the library. Show a preview with **Replace** and **Remove** actions.
- **Processing (client-side, before saving):** decode with `createImageBitmap(file, { imageOrientation: "from-image" })` (falling back to an `<img>`), so phone photos are never sideways. Downscale to **max 1600px** on the long edge and encode as **WebP at 0.82** (JPEG if WebP isn't supported). Also generate a **thumbnail at 320px**. Upload both blobs with `assets.upload` and save their ids on the cookie (in local mode, store `{ id, full, thumb, width, height }` in IndexedDB). Reject files that aren't images and show a friendly inline error. Show a small spinner while processing.
- **Storage hygiene:** deleting a cookie deletes its photo assets, but only after the undo window expires (undo restores both). Replacing a photo deletes the old assets after the save succeeds. Erase everything deletes every photo asset too. Settings shows storage used (`assets.list()` → `usage` when synced, `navigator.storage.estimate()` in local mode).
- **Privacy note in the sheet**, in small text: *"Tip: leave out patients' names and faces."*
- Revoke every `URL.createObjectURL` when its view closes, so memory doesn't leak.

**Categories:** the presets are `Patients`, `Body`, `Mind`, `Work`, `Study`, `Life`, stored by stable keys (`patients`, `body`, `mind`, `work`, `study`, `life`) and shown with their translated labels. Each one has a distinct cookie dough tint that stays legible on dark backgrounds. The category input also accepts a **custom category**: a "+ New" chip that saves the new category and then offers it as a chip from then on. Derive the list of custom categories from the existing cookies.

## The jar: art direction (most important section)

Treat the jar as a crafted illustration, not a UI widget. Build it as one layered `<svg>` with a fixed `viewBox` (e.g. `0 0 400 520`) so it's crisp at any device pixel ratio.

### Glass jar construction (back to front)
1. **Ambient scene:** a soft, warm radial glow behind the jar (amber at ~8% opacity) and a **contact shadow**: a blurred ellipse under the base that is darker at its centre.
2. **Back glass wall:** the inner back surface, slightly darker and tinted, with a faint vertical reflection so the jar reads as round, not flat.
3. **Cookie pile:** clipped to the jar's interior path (see below).
4. **Front glass:** the classic apothecary/mason-jar silhouette, with rounded shoulders, a short neck with **2–3 screw-thread ridges**, a straight body, and softly rounded bottom corners. Draw it with:
   - **Fresnel edge darkening:** the edges are more opaque and tinted than the centre (a horizontal linearGradient on the fill, from ~22% opacity at the edges to ~4% at the centre).
   - **A primary specular highlight:** a tall, narrow, curved streak on the left third, white fading to transparent along its length.
   - **A secondary highlight:** a thin rim light along the right edge, plus small bright glints on the shoulder curves.
   - **A thick glass base:** a heavier band at the bottom with a lens-like ellipse and a subtle warm caustic where light passes through.
   - A very slight green-grey glass tint, and a hairline outer stroke so the silhouette stays readable on near-black.
   - Cookies seen through the glass are subtly dimmed and desaturated by the front glass layer.
5. **Lid:** a dark brushed-metal screw lid (gunmetal, with a hint of warm bronze) with vertical **knurling ridges** on the band (a repeated fine-line pattern), a bevelled top edge with its own specular arc, and a thin shadow cast onto the glass neck.

### Cookies
Each cookie is generated **procedurally and deterministically from its id** (use a seeded PRNG such as mulberry32 seeded from a hash of the id), so every cookie is unique but identical on every reload:
- **Shape:** an organic, slightly irregular outline: 14–18 points around a circle, with the radius perturbed ±6%, smoothed into a closed Catmull-Rom/Bézier path. Size varies ±12%.
- **Baking:** a radial gradient with a paler, golden centre and darker, browned edges, a lumpy surface (several soft lighter and darker blobs), a soft top-left highlight and a thin, darker rim stroke.
- **Each category is a different cookie recipe**, so the jar reads as real cookies, never beans or pebbles: Study = classic chocolate chip (golden brown, dark chunks), Patients = honey-butter (pale gold, milk-chocolate chunks, sugar sparkle), Mind = oatmeal raisin (beige, oat flakes, raisins), Work = double chocolate (cocoa dough, white chips), Life = ginger crinkle (reddish brown, white sugar cracks), Body = peanut butter (tan, fork-mark crosshatch). Custom categories get one of a few extra recipes, picked by hashing the name.
- **Surface:** 2–4 subtle **crack lines** (short, slightly curved, low-contrast) and a few tiny speckles or crumbs.
- **Chunks:** chunky, rounded irregular blobs with a contact shadow, a lighter facet and a glossy dot. A few sit partly off the edge.
- **Perspective:** most cookies lie nearly flat (tilt `scaleY` ≈ 0.27–0.52, rotation ±15°); about a third lean against their neighbours (0.56–0.92, ±34°). Every cookie shows its **thickness band** (a side strip under the face, shaded with a horizontal gradient).
- **Self-shadow:** a soft dark offset shape under each cookie, so the pile has depth.
- Build each cookie once as a `<symbol>` or cached `<g>` and reuse it, for performance.

### The pile (stacking)
- Compute positions with a small **deterministic drop simulation**. Process cookies in jar order. For each one, try three seeded x positions across the interior, "drop" it, roll it toward the lower side until it rests (ellipse collision, slightly smaller than the silhouette so neighbours overlap in depth), and keep the deepest of the three. The result fills the jar in nearly level, poured layers with a slightly uneven top, like a real cookie jar. It must **never** look like a grid or a tall peak.
- When the jar is full, shrink all cookies a little at a time (down to about 58% size) so every cookie stays visible; only beyond that does the counter carry the rest.
- **Empty jar:** a few tiny crumbs on the bottom, so it looks waiting, not broken.
- When cookies are deleted or the order changes, the remaining cookies **re-settle** with a short animated fall into their new positions.

### Animation: physical, deliberate, never cheesy
Use `requestAnimationFrame` with real gravity integration where physics is involved. Animate only `transform` and `opacity`, and keep it at 60 fps.

- **Banking a cookie (after Save):**
  1. The lid **unscrews**: it rotates a few degrees back and forth and rises about 40px with a slight tilt (~250 ms).
  2. The new cookie appears above the jar mouth, rotating slowly, and **falls under gravity** through the neck to its computed resting spot.
  3. **Impact:** it does 1–2 small, damped bounces with a slight rotational wobble. Neighbouring cookies **nudge** 1–2px and settle back, and a few **crumb particles** puff outward and fade.
  4. The whole jar does a tiny **1° wobble** and settles, like something heavy just landed in it.
  5. The lid drops back and **screws shut** with a small settle.
  6. The counter **rolls** up to the new number (an odometer-style digit roll).
- **Reaching in:**
  1. The lid lifts off and tilts aside.
  2. A randomly chosen cookie in the pile **glows** (a warm amber halo, ~300 ms).
  3. That cookie **rises out** of the jar mouth with a slight spin while the cookies under it settle into the gap.
  4. It then morphs (FLIP-style scale and translate) into the **full-screen reveal card**.
  5. On close, the card shrinks back into the cookie, which drops back into the jar to its place, and the lid closes.
- **Idle life (very subtle):** a slow light sweep across the glass highlight about every 10 s, and a gentle "breathing" of the warm glow. On pointer devices, the highlight shifts a few px with cursor position (a fake parallax). On hover or focus the lid lifts 2px.
- **`prefers-reduced-motion`:** replace every fall, wobble and particle with short opacity cross-fades. The cookie simply appears in place.

### Art QA loop
If you can render the page (e.g. with a headless browser), take screenshots of the jar with **0, 1, 7, 30 and 90 cookies** at 390px and 1440px widths. Critique the screenshots like an art director: silhouette, glass realism, highlight placement, how natural the pile is, and cookie variety. Refine the art until it looks like a premium illustration. Don't stop at "works".

## Screens & features

### 1. Main screen
- The header shows **COOKIE JAR** in bold condensed uppercase and a live, odometer-style counter (**"23 COOKIES"**), plus a settings button.
- The jar sits in the centre and is large: about 60–70% of the viewport height on mobile.
- The jar is a `<button>`, and tapping it triggers **Reach in**. Show a hint under it: *"Tap the jar when you need it."* There's also a secondary **"All cookies"** button.
- **Empty state:** the empty jar, a short original explanation (2–3 lines, no names), and a prominent call to add the first cookie. Do **not** seed fake data.

### 2. The **+ button**: add a cookie (core feature)
- A large, always-visible **floating action button** in the bottom-right corner, in the amber accent colour, with a "+" icon and `aria-label="Add a cookie"`. It respects safe-area insets.
- It opens a bottom sheet on mobile (a centred modal on desktop) titled **"BANK A COOKIE"** with these fields:
  1. **What did you overcome?** A required textarea that autofocuses and auto-grows. The placeholder is in an original gritty tone, e.g. *"The thing that tried to break you, and didn't."*
  2. **When:** the Exact day / Year / Age control described above, with its live preview.
  3. **Category:** chips (the presets plus custom ones, and a "+ New" chip).
  4. **Words that stuck with you (optional):** a collapsible section with a `quote` textarea and a `quoteFrom` input. The helper text reads *"A thank-you from a patient, something someone said, proof it mattered."*
  5. **Photo (optional):** the add-photo tile with its preview, as described under "Photo".
- Buttons: **Save to jar** (primary) and **Cancel**. `Ctrl/Cmd+Enter` saves and `Esc` cancels.
- On save, close the sheet, run the full banking animation, and show a toast: *"Banked. That's yours forever."*
- Validation errors appear inline (never as alerts).

### 3. Reach into the jar: the reveal card
- Triggered by tapping the jar, the **"Reach in"** button, or the `R` key, using the reach-in animation above.
- The full-screen card sits on a grainy backdrop (near-black in dark, warm bone in light) and shows:
  - The main date label, the age label (e.g. "age 10 mo – 5 yrs"), "how long ago", and the category chip.
  - **The obstacle text, large (22–28px) and readable.**
  - If a quote exists, it appears below in large italic with a thin amber rule, followed by "— quoteFrom".
  - **If a photo exists, it pops up with the note.** It's framed like a print with a thin off-white border, a soft drop shadow, and a slight seeded tilt of ±3°. On mobile it sits above the obstacle text; on desktop it sits beside it, in a two-column layout. It enters ~150 ms after the card with a gentle scale (0.92 → 1) plus a fade and a tiny settle rotation, like a photo being laid on a table. Load the thumbnail first, then swap to the full image. **Tap the photo to open a full-screen lightbox** (pinch/scroll zoom is a nice-to-have; `Esc` or a tap closes it). Use `object-fit: contain` and never crop important content.
  - A small closing line picked at random from about 10 lines you write yourself, e.g. *"You already survived this. You can survive today."*
- Buttons: **Another one** (never repeats the previous cookie when 2 or more exist; it plays a quick swap animation), **Edit**, and **Back to work**.
- With 0 cookies, show a firm but kind message and an "Add your first cookie" button instead.

### 4. Browse, search, edit, delete
- **"All cookies"** opens a full-height panel (a slide-over on desktop) listing every cookie as a card: a mini rendering of that cookie's own procedural art (or the **photo thumbnail**, if it has one, with the cookie art as a small badge), the date and age labels, the category chip, a 3-line clamp of the obstacle, and a quote indicator.
- **Search** across the obstacle, quote, quoteFrom and category, case-insensitive and debounced. The `/` key focuses search.
- **Filter** by category chips (multi-select), and **sort** by newest, oldest, or random (using the resolved start date).
- Tapping a card opens the reveal card.
- **Edit** reuses the add sheet, pre-filled (including the date kind), titled "EDIT COOKIE".
- **Delete** opens an in-app confirm dialog. After deleting, the pile re-settles, and an **undo toast** appears for about 6 seconds.
- Results count: "Showing 7 of 23".

### 5. Settings, backup & data
- Opened from the gear in the header:
  - **Birthday:** a date input (default `1998-03-27`) with a note that age-based cookies recalculate from it.
  - **Export backup** saves the file through `downloads.save({ filename, data })` when available (handle a declined save gracefully), and otherwise through a normal `<a download>` link. It downloads `cookie-jar-backup-YYYY-MM-DD.json` with `{ app: "cookie-jar", version: 1, exportedAt, settings, cookies, photos }`. `photos` maps each cookie id to `{ full, thumb }` as base64 data URLs, fetched from `/_blob/<id>` or read from IndexedDB. Include photos by default, with an "Include photos" toggle that shows the estimated file size.
  - **Import backup** uses a file picker. Validate the shape and each cookie's fields, including every `when` kind, and skip invalid entries. Restore photos by re-uploading them to `assets` (or into IndexedDB in local mode). **Merge by id**: when ids collide, the newer `updatedAt` wins. Before writing anything, show a summary such as "Import 40 cookies (12 new, 3 updated, 1 skipped)?" Also ask whether to apply the backup's birthday if it differs.
  - **Erase everything** is a danger action behind a confirm dialog that requires typing `ERASE`.
  - **Sync status:** "Synced to your Claude account" or "Local only on this device", plus the last export date and a gentle nudge to export now and then.
  - **Language:** an EN / CS segmented toggle.
  - A list of keyboard shortcuts.

## Languages: English + Czech

- The whole UI is available in **English** and **Czech**, switched with an **EN / CS** toggle in settings (also reachable from a small pill in the header). The choice is saved in `settings.lang`. On first run, default to Czech if `navigator.language` starts with `cs`, otherwise English.
- Put all strings in one `I18N = { en: {...}, cs: {...} }` dictionary with a `t(key, params)` helper. No hard-coded UI text anywhere else. Switching languages re-renders instantly, without a reload.
- The Czech must be **natural, idiomatic Czech written by a native-level copywriter**, not a literal translation, in the same direct, gritty tone (use the informal *ty*). Examples: "Ulož do sklenice", "Sáhni do sklenice", "Ještě jednu", "Zpátky do práce", "Uloženo. Tohle ti už nikdo nevezme." Write the ~10 closing lines separately in each language, so neither set is a translation of the other.
- **Plurals:** use `Intl.PluralRules`. Czech needs one/few/many, e.g. "1 SUŠENKA / 3 SUŠENKY / 5 SUŠENEK", "1 rok / 2 roky / 5 let", "1 měsíc / 2 měsíce / 5 měsíců".
- **Dates and ages** are localized with `Intl.DateTimeFormat` and `Intl.RelativeTimeFormat`, e.g. EN `JAN 1999 – MAR 2003 · age 10 mo – 5 yrs · 21 years ago`; CS `LED 1999 – BŘE 2003 · věk 10 měs. – 5 let · před 21 lety`. Czech short month names must be correct, not cut-off Intl output (provide your own table: LED, ÚNO, BŘE, DUB, KVĚ, ČVN, ČVC, SRP, ZÁŘ, ŘÍJ, LIS, PRO).
- The brand name **COOKIE JAR** stays the same in both languages. The user's own content (obstacles, quotes, categories) is never translated. The preset category **labels** are translated (Pacienti, Tělo, Mysl, Práce, Studium, Život), but they're stored by a stable key (`patients`, `body`, …).
- Set `<html lang>` to match the current language.

## Visual design: gritty, light or dark by the system

- **Theme follows the system** (`prefers-color-scheme`), with no toggle. Every colour is a CSS custom property; the light theme only redefines the tokens inside `@media (prefers-color-scheme: light)`. Also set `<meta name="color-scheme" content="dark light">`, `color-scheme` on `:root` per theme (so date pickers and scrollbars match), and one `theme-color` meta per scheme.
- **Dark palette:** background `#0a0a0a`, surfaces `#141414` / `#1c1c1c`, borders `#2a2a2a`, text `#f2efe9`, muted text `#a39e95`, **accent amber `#f5a524`** (used sparingly: the FAB, primary buttons, highlights), danger `#e5484d`.
- **Light palette:** **plain white** background `#fff` (no gradient, no grain), so the page sits flush with the white app bar around it. Cards and panels are white too, separated by warm grey borders `#e6e2dc` and soft warm shadows; wells and segmented controls `#f6f5f2`. Text `#1c1915`, muted text `#625b51`. Amber stays `#f5a524` as a fill (FAB, primary buttons), but amber **text** and the focus ring use a burnt amber `#8d4f00` so they pass 4.5:1.
- **The jar in light:** glass edges read darker than the room (grey-green outline and Fresnel edges), the base is thick green glass, the interior gets a faint cool tint, the contact shadow is warm and softer. The lid stays dark gunmetal. Cookies look the same in both themes. Done by giving the jar's parts classes and overriding `fill` / `stroke` / gradient `stop-color` in CSS, so the SVG markup is shared.
- Category colours come from the cookie recipes above (honey gold, cocoa, oat, ginger…); give each category a small coloured dot in chips.
- **Type:** headings and labels in **Oswald** 500–700 (fallback `"Impact", "Haettenschweiler", "Arial Narrow Bold", sans-serif`), uppercase with slight letter-spacing. Body text in `system-ui`; quotes in a serif italic.
- **Toasts** appear at the top of the screen (the main actions live at the bottom). A modal `<dialog>` makes everything outside it inert, so the toast container must move into whichever dialog is on top, or an "Undo" toast shown over the list can't be clicked.
- **Czech dates:** day labels as `4. 12. 2026`; month labels with full month names (`LEDEN 1999 – BŘEZEN 2003`), lower-cased in running text (`Leden 1999 – březen 2003 · bylo ti 10 měsíců až 5 let`).
- **Texture:** a very subtle film-grain overlay (an inline SVG `feTurbulence` filter) at low opacity across the background.
- **Tone of copy:** direct, earned, no-nonsense. It encourages and never sounds cutesy. Use one or two tasteful emoji at most. **No real names or quotes.**
- **Responsive:** mobile-first, perfect at 360px wide, and it scales up nicely to desktop (centred, max content width of about 720px).

## Accessibility & quality bar

- Full keyboard support. Dialogs trap focus and return it to the trigger when they close. Visible focus rings in amber.
- Semantic HTML and ARIA labels. The jar button's label reads "Reach into the jar: 23 cookies". Decorative SVG is `aria-hidden`.
- WCAG AA contrast for all text. Touch targets are at least 44px.
- Keyboard shortcuts: `N` = new cookie, `R` = reach in, `/` = search, `Esc` = close. They are disabled while typing.
- All dates are handled in **local time**, with no off-by-one-day UTC bugs. Never parse `"YYYY-MM-DD"` with `new Date(string)`; split the string and construct the date from its parts.
- Never use `innerHTML` with user content.
- Write the code cleanly and organize it into sections (state, storage, date/age math, cookie art generator, pile simulation, jar animation, dialogs, import/export, events), with brief comments.

## Acceptance checklist (verify before finishing)

1. As a published artifact, a cookie added on one device appears on another, through live sync. Opened from disk, the app runs in local mode, shows the "Local only" pill, and has zero console errors in both modes.
2. **+** → type an obstacle → Save plays the full banking animation, and the counter rolls up. After a reload the cookie sits in the same spot and looks identical.
3. An **Age** cookie from 10 months to 5 years, with birthday 27 Mar 1998, shows **"JAN 1999 – MAR 2003 · age 10 mo – 5 yrs"**, sorts by Jan 1999, and recalculates when the birthday changes.
4. A **Year** cookie (2015–2017) and an **Exact day** cookie both display and sort correctly alongside it.
5. A cookie with a patient quote **and a photo** shows both beautifully on the reveal card. The photo pops in with the note, opens in the lightbox, and is upright (EXIF honoured). It survives a reload.
6. Reach in plays the glow, rise and morph sequence, and "Another one" never repeats back to back.
7. Search, filters, edit (including changing the date kind), delete with re-settle, and undo all work.
8. Export → Erase → Import restores everything exactly, **photos included**, and importing twice creates no duplicates. Deleting a cookie and letting the undo window expire removes its photo assets.
9. The jar art passes the art QA loop at 0, 1, 7, 30 and 90 cookies. Reduced-motion mode has no movement-heavy animation.
10. No real person is named or quoted anywhere in the app.
11. The EN ↔ CS toggle switches every string, date, age and plural instantly (e.g. "5 SUŠENEK", "před 21 lety"), and the choice persists across devices.
12. When a capability is `null` (signed out, or a viewer without asset rights), the app degrades gracefully: the photo UI is hidden, Export is hidden when `downloads` is unavailable, and there are no errors.
13. Cookies with **no date** save, show "No date yet", sort last, and can be filtered with the "No date" chip; giving one a date later does not move it in the jar.
14. Switching the system between light and dark restyles the whole app live (no reload), including the jar, every dialog and the reveal card, with readable contrast in both.
15. A photo can be **dragged and dropped** (or pasted) onto the open add/edit sheet; dropping one on the main screen opens a new cookie with it. A dashed amber overlay shows while dragging, a non-image shows the "not an image" message, and a file dropped anywhere else is ignored, never opened by the browser in place of the app.

Deliver the complete `index.html`, with no placeholders, TODOs, or "rest of the code here".
