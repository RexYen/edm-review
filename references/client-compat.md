# Client Compatibility Checklist

*Last validated against current client behavior: 2026-05-26.*

## Target client matrix

Approximate 2026 market share in parentheses. Source: Litmus + Email on Acid client tracker. Optimizing well for Apple Mail + Gmail = ~90% of audience.

| Client | Engine | Market share | Notes |
|--------|--------|--------------|-------|
| Apple Mail (macOS) | WebKit | (part of ~58% Apple Mail total) | Most permissive, best dark-mode support, but tests must pass here |
| iOS Mail | WebKit | (part of ~58% Apple Mail total) | Full `prefers-color-scheme`; needs `color-scheme` meta or CSS |
| Gmail web | Custom WebKit-based, sandboxed | ~30% combined | All-or-nothing `<style>` stripping (see Gmail section); no inline SVG |
| Gmail mobile (iOS/Android) | Same as web | (part of ~30%) | Forwards/quoting break more layouts |
| **New Outlook for Windows** | **Chromium** | (part of ~4–7% Outlook) | **Replacing the Word engine**. Supports flexbox / border-radius / web fonts, but preview pane post-processing rewrites CSS (see New Outlook section) |
| Outlook desktop (Win) — Word engine | Word | (part of ~4–7% Outlook) | **Microsoft is ending Word-based rendering by Oct 2026.** Until then: VML, no flexbox, no border-radius on `td` |
| Outlook 365 web | Chromium-based | (part of ~4–7% Outlook) | Different from desktop, mostly modern |
| Outlook.com | Custom | (part of ~4–7% Outlook) | Uses `[data-ogsc]`/`[data-ogsb]` for dark mode |
| Yahoo Mail | Custom | minor | Strips some `<style>`, blocks some external resources |
| Enterprise webmail (e.g. Roundcube, OWA) | Various | minor | Treat like Outlook desktop — assume Word engine for now |

## Quick checklist

- [ ] No inline `<svg>` (Gmail kills it)
- [ ] All `<img src="...">` use a publicly-reachable HTTPS URL (no `file://`, no `localhost`, no relative paths, no `http://`)
- [ ] No `<picture>` element (limited support)
- [ ] No CSS variables in selectors (Outlook strips them)
- [ ] No `display: flex` or `display: grid` for layout (Outlook ignores)
- [ ] No `position: absolute` for layout (broken in many clients)
- [ ] No JavaScript (stripped everywhere)
- [ ] No external CSS `<link>` (stripped everywhere)
- [ ] No `<form>` elements (stripped or warned about)
- [ ] All background colors set on `<td>` not on `<tr>` (Outlook ignores tr background)
- [ ] All conditional Outlook code wrapped in `<!--[if mso]> ... <![endif]-->`
- [ ] Branch deeplinks have desktop web fallback configured

## Gmail-specific gotchas

### Inline SVG is dead

Gmail strips inline `<svg>` elements entirely. The icon disappears. This is the single most common bug from designers used to web work.

**Fix:** Use `<img src="https://api.iconify.design/lucide/...">` (see `visual-styling.md` for the URL recipe).

When reviewing, search the HTML for `<svg` — every match is a 🔴 有風險(寄出去可能會出事) issue unless the file is wrapped in Outlook conditional comments (which is a weird edge case).

### `<style>` clipping AND all-or-nothing stripping

Gmail handles `<style>` in two ways that both fail catastrophically:

1. **Clipping**: emails over ~102KB get clipped. `<style>` after the clip is cut off.
2. **All-or-nothing stripping** (2026 behavior): if **any** rule in a `<style>` block contains `background-image: url(...)`, OR if the block has **any** syntax error (single unclosed bracket, invalid property), Gmail strips the **entire** `<style>` block. Not partial parsing — all or nothing.

**Why it matters:** a single typo in `<style>` can break every styled element in the email at once. Inline styles are the only safety net.

When reviewing:
- If `<style>` contains `background-image: url(...)` → 🔴 有風險(寄出去可能會出事) — move it inline
- If you spot any malformed CSS in `<style>` → 🔴 有風險 (will void the whole block)
- General rule: keep total HTML under 100KB; inline anything that *must* render.

### Image source must be a public absolute URL

When an email is delivered, the recipient's mail client fetches every `<img src="...">` from the public internet. If the URL points to anywhere that's not publicly reachable, the image fails to load — Gmail shows a broken-image icon, Outlook shows a red X, some clients render an empty box.

The trap: in your local browser, these all "work" — you preview the HTML, images show up, you assume it's fine. But the mail client is fetching from a totally different machine than yours, so:

| Source type | Local preview | After sending | Flag as |
|---|---|---|---|
| `https://cdn.example.com/icon.png` | ✅ works | ✅ works | OK |
| `http://cdn.example.com/icon.png` | ✅ works | ⚠️ blocked by some clients (mixed content), shown as broken by others | 🔴 有風險 |
| `./icons/check.png` (relative path) | ✅ works | ❌ broken — there's no "base URL" in an inbox | 🔴 有風險 |
| `../assets/icon.svg` (relative path) | ✅ works | ❌ broken | 🔴 有風險 |
| `/static/icon.png` (root-relative) | ✅ works | ❌ broken — relative to recipient's mail server domain, not yours | 🔴 有風險 |
| `file:///Users/me/Desktop/icon.png` | ✅ works | ❌ broken — that path doesn't exist on the recipient's machine | 🔴 有風險 |
| `http://localhost:3000/icon.png` | ✅ works (if local server up) | ❌ broken — localhost is the recipient's own machine, not yours | 🔴 有風險 |
| `http://192.168.x.x/icon.png` (LAN IP) | ✅ works | ❌ broken | 🔴 有風險 |
| `data:image/png;base64,...` (data URI) | ✅ works | ⚠️ Outlook strips, Gmail caps size | 🟢 可以更好 (note risk) |

**When reviewing, scan all of these places for bad URLs (not just `<img src="">`):**

1. `<img src="...">` — the primary one
2. `<img srcset="...">` — if present, check **every URL** in the comma-separated list. A bad URL in `srcset` is just as broken as one in `src`.
3. CSS `background-image: url(...)` — both in `<style>` blocks and inline `style="background-image: url(...)"`. Even though Outlook strips many backgrounds, other clients respect them, and a bad URL means broken rendering in those clients.
4. CSS `background: url(...)` shorthand — same as above
5. VML `<v:image src="..."/>` and `<v:fill src="..."/>` — Outlook-only image references inside MSO conditional comments. Bad URLs here mean broken images in Outlook desktop specifically.
6. `<a href="..."` for CTAs — same flagging rules apply (don't link to localhost or local paths)

A source is flagged as 🔴 有風險 if it starts with any of:
- `./` or `../` (relative path)
- `/` not followed by `/` (root-relative — `/static/...` not `//cdn...`)
- `file://`
- `http://localhost`, `http://127.0.0.1`, `http://192.168.`, `http://10.`, `http://172.16.` through `http://172.31.`
- `http://` followed by anything (HTTPS-only is the modern standard; `http://` triggers mixed-content blocking in some clients)
- A bare filename with no scheme (`icon.png`, `check.svg`)
- A Windows path (`C:\`, `D:\`, etc.)
- `//` protocol-relative URLs are 🟡 borderline — they work in most clients but a few older Outlook versions resolve to `http://` and trigger mixed-content. Flag with a note about the caveat, let the user decide.

**What about `<link rel="icon">` (favicon) and `<link rel="apple-touch-icon">`?**

These don't apply to email. Email clients ignore favicon/touch-icon links — they're for browsers and operating systems. If you see these in an email template, they're harmless (no flag needed), just dead weight. Don't flag as a bug; optionally mention as 🟢 可以更好 ("you can remove these, email clients ignore them").

**Phase 2 explanation template:**

> **N. 信件上的 [圖示位置] 寄出去之後使用者看不到**
> - 誰會看到 / 看到的樣子:所有收件者。本來該顯示的圖會變成破圖框(Gmail)或紅 X(Outlook)
> - 為什麼:圖片連結指向 [本地檔案 / 開發環境 / 相對路徑],這只有你電腦看得到,使用者收到信時他們的信箱去抓圖片會抓不到

**Common scenarios that trigger this:**
- Designer sent over a Figma/Sketch export, marketer drag-and-dropped into the template
- HTML was tested with a local dev server running, URLs were never updated for production
- Someone exported HTML from a design tool that hardcoded local paths

### `class` selectors and Gmail mobile

Gmail mobile sometimes ignores classes that match common CSS frameworks. Avoid generic class names like `.container`, `.wrapper`, `.row`, `.col` — use brand-prefixed names instead (e.g. `.br-container`, `.br-row` where `br-` is your project's chosen prefix).

## Outlook (two engines, two sets of rules)

As of 2026, there are **two** Outlook for Windows renderers in active use. Both need to work until Microsoft completes the migration.

### Word rendering engine (legacy — sunsetting by Oct 2026)

Outlook 2007–2024 desktop uses Microsoft Word as the HTML renderer. **Microsoft has announced this engine will be retired by October 2026** in favor of the new Chromium-based renderer. Until then, Word engine rules still apply for any user who hasn't switched.

Word does not support:
- `border-radius` on most elements (use VML for buttons)
- `background-image` on most elements (use VML for hero images)
- `padding` on `<p>`, `<div>` (use `<table>` with cell padding)
- `margin` reliably (use empty spacer cells/rows)
- `display: flex` or `display: grid`
- CSS animations or transitions
- Custom fonts (only system fonts in installed-font list)
- SVG (including external `<img>` pointing at SVG)

**Wait — Iconify serves SVGs?** Yes, and Word-engine Outlook won't render them. Many teams accept this trade-off because the icons are small enough that "broken in Outlook desktop" means "empty space where icon was" rather than catastrophic layout failure. If you want bulletproof icon rendering in legacy Outlook, alternatives:

1. Use PNG versions of icons (host them yourself, or use Iconify's PNG endpoint: `https://api.iconify.design/lucide/check.png?...`)
2. Wrap the icon in conditional Outlook comments and use a PNG fallback inside `<!--[if mso]>`
3. Accept that legacy Outlook loses icons but text remains intact

When reviewing, note legacy-Outlook icon rendering as 🔴 有風險 only if the icon is functionally critical (CTA-adjacent, status indicator); decorative icons are 🟢 可以更好.

### New Outlook for Windows (Chromium — current default for new installs)

Microsoft is migrating users to "New Outlook" with a Chromium engine. It **does** support flexbox, border-radius, web fonts, and most modern CSS — but there are two quirks worth knowing:

1. **Preview-pane post-processing rewrites CSS.** The preview pane runs a post-render step that can mutate styles. The most common case: `border-radius: 20px 20px 0 0` (top corners only) gets rewritten to `border-radius: 20px` (all four corners). Same email opened in its own window typically renders correctly.

2. **Inconsistent behavior between preview and full view.** Layout that works in the full window may break only in preview. Test both.

When reviewing for New Outlook:
- Asymmetric `border-radius` (e.g. only top corners) → 🟢 可以更好 (preview may show all four corners; mostly cosmetic)
- Heavy reliance on flexbox for critical layout → still risky if your audience mixes Word-engine and Chromium users; prefer table-based layout until Oct 2026

### Conditional comments (still useful for legacy Outlook)

MSO conditional comments are read by Word-engine Outlook. Use them for legacy-only fixes:

```html
<!--[if mso]>
<table role="presentation" width="600" cellpadding="0" cellspacing="0" border="0">
  <tr><td>
<![endif]-->
<!-- regular content -->
<!--[if mso]>
  </td></tr>
</table>
<![endif]-->
```

Common patterns:
- VML rounded buttons (see `visual-styling.md`)
- Forcing fixed-width tables in Outlook while allowing responsive behavior elsewhere
- Outlook-only background images via VML `<v:rect>` or `<v:image>`

### `<o:OfficeDocumentSettings>` to prevent zoom

Outlook 2007+ may zoom content. Add this to `<head>`:

```html
<!--[if gte mso 9]>
<xml>
  <o:OfficeDocumentSettings>
    <o:AllowPNG/>
    <o:PixelsPerInch>96</o:PixelsPerInch>
  </o:OfficeDocumentSettings>
</xml>
<![endif]-->
```

Missing this is 🔴 有風險(看情況會出事 — Outlook 才會放大).

## iOS Mail gotchas

### Dark mode (all iOS versions)

iOS Mail has the most complete dark-mode support of any major client (partial inversion, full `prefers-color-scheme` honor). For transactional EDM where dark mode is forced off, the 4-layer defense is what makes this work — see `visual-styling.md § Dark mode forcing` for the canonical implementation.

Common failure: skipping just one of the layers. iOS 13 and earlier are the worst offenders if the meta tag is missing; newer iOS versions still need `color-scheme: only light` in `<head>` or CSS to prevent unwanted inversion.

### Auto-detection of dates, phones, addresses

iOS Mail auto-links text that looks like a phone number, date, or address — applying its own blue underlined style and making it tappable. Disable globally with:

```html
<meta name="format-detection" content="telephone=no, date=no, address=no, email=no, url=no">
```

**Important caveat about what actually triggers auto-detection:**

In practice, iOS's auto-detection is more conservative than commonly described. It primarily catches:
- Phone numbers with standard formats: `02-1234-5678`, `0912-345-678`, `+886 912 345 678`
- Full dates with separators: `2025/05/26`, `May 26, 2025`
- Email addresses (always)
- URLs (always)

Taiwan license plate formats like `ABC-1234` or `1234-AB` **may or may not** trigger detection — testing varies. Numeric ID strings without separators usually don't trigger.

**When reviewing:**

- If the template contains concrete text (not Mailgun `{{}}` placeholders) matching the formats above, and the `format-detection` meta is missing → 🔴 有風險
- If the template only has Mailgun placeholders and no concrete examples → recommend adding the meta as defensive practice, but note as 🟢 可以更好 since the actual trigger depends on what data Mailgun substitutes
- If the meta is already present → OK, no flag

Defense in depth: wrap ambiguous text with explicit style to override any auto-styling that slips through:

```html
<span style="color: #1a1a1a; text-decoration: none;">2026-05-26</span>
```

## Branch deeplinks (only when used)

Branch deeplinks (e.g. `https://yourapp.test-app.link/...`) are app-aware links that open the native app when installed, and fall back to a web page otherwise. **They are optional, not required** — templates may use either Branch or direct web URLs depending on the CTA's purpose. Do NOT flag a CTA for using a web URL instead of Branch; that's a product decision.

**Only when a template uses Branch**, check these:

1. **Desktop fallback configured** — When a desktop user clicks the link, Branch's web SDK runs and decides where to send them. If `desktop_url` is not configured in the Branch dashboard for that link, the user lands on Branch's default landing page (looks generic, not branded). When reviewing a template with Branch links, ask the user to confirm desktop fallback is set in the Branch dashboard — this is outside the HTML but worth flagging once per review.

2. **No tracking params appended naively** — Branch handles its own tracking. Don't append `?utm_source=...` to a Branch URL; use Branch's `~customData` or `~tags` params instead. If you see UTM params on a `test-app.link` URL, flag as 🔴 有風險(寄出去可能會出事).

3. **Link looks unbranded** — Branch URLs like `yourapp.test-app.link/4QdgXzF0r3b` look like spam to some users. Verify the CTA text and surrounding copy provide context.

## Outlook.com (web) and `[data-ogsc]`

Outlook.com prefixes elements with `data-ogsc` (foreground color override) and `data-ogsb` (background) when dark mode is on. This is the hook for dark-mode opt-out (covered in `visual-styling.md`). If a template has `@media (prefers-color-scheme: dark)` rules but no `[data-ogsc]`/`[data-ogsb]` selectors, flag as 🔴 有風險(寄出去可能會出事) — Outlook.com won't respect the media query.

## Yahoo Mail

Yahoo blocks `background-image` URLs from some CDNs (rarely Iconify, more often custom CDNs). If a hero image is essential, test in Yahoo or accept the risk.

Yahoo also sometimes adds margin to `<table>` elements. Setting `margin: 0` on the outermost table is defensive practice.

## Quick scan greps for client compat

When reviewing, run these mental searches:

1. `<svg` — inline SVG (🔴 有風險,Gmail 看不到)
2. `<img src="` followed by something **not** starting with `https://` — local/relative/insecure image source (🔴 有風險,寄出去抓不到圖)
3. `srcset="` — check every URL in the list, same rules as `src`
4. `background-image:` and `background:` (in `<style>` or inline `style=`) — check the `url(...)` value with the same rules
5. `<v:image` and `<v:fill` (inside MSO conditional comments) — Outlook-only image references, same rules
6. `display: flex` / `display: grid` — Outlook layout failure
7. `position: absolute` — broken in many clients
8. `<script` / `<form` / `<link rel="stylesheet"` — stripped everywhere
9. `border-radius` on `<td>` — Outlook + nested-table fix needed
10. `test-app.link` — Branch link, check for fallback + no UTM
11. Custom font `@import` or `<link>` — strip, only system fonts work
12. `background:` (shorthand) on critical elements — use longhand instead

## References

Last validated 2026-05-26 against the following sources:

- [The Complete Guide to Email Client Rendering Differences in 2026 — dev.to/mailpeek](https://dev.to/mailpeek/the-complete-guide-to-email-client-rendering-differences-in-2026-243f)
- [New Outlook rendering issues: What breaks and why — Customer.io](https://customer.io/learn/message-composing/new-outlook-rendering-issues)
- [HTML Email Best Practices 2026 — Markaplugin](https://markaplugin.com/blog/html-email-best-practices-2026)
- [Email Client Market Share — Litmus (2026)](https://www.litmus.com/email-client-market-share)
- [Dark Mode Email Design Best Practices for 2026 — Enchant Agency](https://www.enchantagency.com/blog/dark-mode-email-design-best-practices-css-guide-2026)
- [Understanding Gmail and CSS — Litmus](https://www.litmus.com/blog/understanding-gmail-and-css-part-1)
- [Can I email… border-radius](https://www.caniemail.com/features/css-border-radius/)
