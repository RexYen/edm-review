# Visual & Styling Checklist

*Last validated against current client behavior: 2026-05-26.*

## Quick checklist

- [ ] CTA `<a>` has inline `color` and `text-decoration` styles (survives Gmail mobile stripping `<style>`)
- [ ] CTA `<style>` rules use `a.btn, .btn` selector with `!important` on `color` and `text-decoration` (covers Gmail web)
- [ ] Dark mode is forced off via `color-scheme: only light` (meta + CSS)
- [ ] Dark mode opt-out covers `[data-ogsc]` and `[data-ogsb]` (Outlook.com prefix selectors)
- [ ] Force-light rules cover at minimum: shell, frame, btn, table th/td, dividers
- [ ] No inline `<svg>` — all icons are `<img src="...">` (typically Iconify Lucide CDN)
- [ ] Icon sizes are consistent within a visual context (e.g. all step icons 44×44)
- [ ] Icons match semantic intent (refresh = sync, mail = notification, info = explainer, not hamburger or sun)
- [ ] Border-radius is on a wrapping element, not directly on `<td>` (Outlook ignores it)
- [ ] Inline width/height attributes match CSS dimensions
- [ ] Font stack starts with system fonts (no web fonts as required — only as enhancement)

## CTA button: desktop vs mobile color mismatch

The most common CTA bug is a color difference between Gmail desktop and Gmail mobile. This happens because **Gmail mobile strips or partially ignores the `<style>` block**, while Gmail desktop reads it normally.

So a button styled only via `<style>` looks correct on Gmail desktop (the `.btn` class applies) but breaks on Gmail mobile (no class styling reaches the element, so it falls back to Gmail's default blue link color).

**Wrong (works on desktop, breaks on mobile):**
```html
<style>
  .btn { color: #ffffff; text-decoration: none; background: #171e2b; }
</style>
...
<a href="..." class="btn">檢視自動繳設定</a>
```

On Gmail mobile, the `<a>` ends up with default link styling — blue text on the original background.

**Right (works everywhere):**
```html
<style>
  a.btn, .btn { color: #ffffff !important; text-decoration: none !important; }
</style>
...
<a href="..."
   class="btn"
   style="color:#ffffff; text-decoration:none; background-color:#171e2b; display:inline-block; padding:13px 28px; border-radius:8px;">
  檢視自動繳設定
</a>
```

Two safety belts:
1. **Inline style on the `<a>`** — survives `<style>` stripping. This is the primary fix.
2. **`a.btn, .btn` with `!important` in `<style>`** — covers the case where the client respects `<style>` but injects its own `a:link` rule that would otherwise win on specificity. Secondary safety.

**Why both?** Different clients fail in different ways:
- Gmail mobile: strips `<style>` → only inline survives
- Older Gmail web: keeps `<style>` but adds `a:link` defaults → `a.btn` ties specificity, `!important` wins
- Yahoo, Outlook.com: variable behavior depending on version

The combination handles all known cases.

**When reviewing:**
- If a CTA `<a>` has no inline `color` and `text-decoration` → 🔴 有風險 (Gmail mobile breaks)
- If `<style>` has `.btn` but not `a.btn` (or no `!important`) → 🔴 有風險 (older Gmail web breaks)
- If both are present → OK

When reviewing CTAs, also check:
- The CTA has explicit `background-color` on the `<a>`, not just `background` shorthand (some clients strip shorthand)
- The button has padding inside, not margin — margin on inline elements is unreliable
- For Outlook bulletproof buttons, wrap in `<!--[if mso]><v:roundrect>...<![endif]-->` if it's a high-stakes CTA. Not required for every button, but flag as 🔴 有風險 if the button has border-radius and no VML fallback.

## Dark mode forcing (transactional EDM only)

Transactional EDM — bills, activations, alerts — is what this skill assumes. Dark mode auto-inversion breaks brand consistency and can make critical info unreadable (e.g. a brand-color background becoming muddy gray). **Force light mode always.**

This requires multiple layers because different clients respect different signals:

### Layer 1: Meta tags in `<head>`

```html
<meta name="color-scheme" content="only light">
<meta name="supported-color-schemes" content="only light">
```

`only light` is the strongest opt-out (stronger than just `light`). This signals to iOS Mail, Apple Mail, and Outlook.com that the email is not designed for dark mode.

### Layer 2: CSS `color-scheme` declaration

```css
:root {
  color-scheme: only light;
  supported-color-schemes: only light;
}
```

Some clients respect the CSS even if they ignore the meta. Belt and suspenders.

### Layer 3: Override `prefers-color-scheme: dark`

```css
@media (prefers-color-scheme: dark) {
  .shell, .frame, .btn, table th, table td, .divider, .card {
    background-color: #ffffff !important;
    color: #1a1a1a !important;
  }
  /* override every color-bearing element */
}
```

### Layer 4: Outlook.com prefix selectors

Outlook.com adds `[data-ogsc]` to elements when dark mode is active. They also use `[data-ogsb]` for background-specific rules. These are Outlook's escape hatch — use them.

```css
[data-ogsc] .shell, [data-ogsc] .frame, [data-ogsc] .btn,
[data-ogsc] table th, [data-ogsc] table td, [data-ogsc] .divider {
  color: #1a1a1a !important;
}

[data-ogsb] .shell, [data-ogsb] .frame, [data-ogsb] .btn {
  background-color: #ffffff !important;
}
```

### What to cover

Minimum 7 elements: shell, frame, btn, table th, table td, divider, card (or whatever wrapping containers exist). If the dark-mode override only lists 3 (shell/frame/btn), flag as 🔴 有風險(寄出去可能會出事) — table cell text will get inverted.

When reviewing, count distinct selectors in each dark-mode block. Less than 5 distinct elements covered → 🔴 有風險.

## Border-radius and Outlook

Outlook (desktop, Word engine) ignores `border-radius` on `<td>`. If you draw a rounded shape using `border-radius` directly on a table cell, Outlook renders a sharp rectangle. Worse, if the cell has a fixed width but `border-radius` is the only thing constraining the shape, you can get "oval distortion" — the radius interacts weirdly with cell sizing and creates a stretched ellipse in some clients.

**Wrong:**
```html
<td style="background: #FFD700; border-radius: 22px; padding: 10px 20px;">
  Click me
</td>
```

**Right (nested table approach):**
```html
<td>
  <table cellpadding="0" cellspacing="0" border="0">
    <tr>
      <td style="background: #FFD700; border-radius: 22px; padding: 10px 20px;">
        Click me
      </td>
    </tr>
  </table>
</td>
```

Or use VML for bulletproof Outlook support:
```html
<!--[if mso]>
<v:roundrect xmlns:v="urn:schemas-microsoft-com:vml" arcsize="50%" fillcolor="#FFD700">
  <w:anchorlock/>
  <center style="color:#1a1a1a;">Click me</center>
</v:roundrect>
<![endif]-->
<!--[if !mso]><!-->
<!-- regular HTML version -->
<!--<![endif]-->
```

When reviewing, look for `border-radius` directly on a `<td>` with a width constraint. If the cell is meant to be a pill/circle/badge — flag it. The nested table is the minimum fix.

## Icon system: Iconify Lucide CDN

Gmail strips or fails to render inline `<svg>` elements. Always use `<img>` referencing a CDN.

Default stack: **Iconify Lucide CDN.** Swap if your project uses a different icon library or self-hosted PNGs.

### URL recipe

```
https://api.iconify.design/lucide/{icon-name}.svg?color=%23{hex-without-hash}&width={px}&height={px}
```

Examples:
```
https://api.iconify.design/lucide/check.svg?color=%231a1a1a&width=44&height=44
https://api.iconify.design/lucide/refresh-cw.svg?color=%23ffffff&width=20&height=20
```

Notes:
- `%23` is URL-encoded `#`. Don't put a raw `#` in the URL.
- Width and height should match the displayed size. If you display at 44px but request a 24px icon, it'll look blurry.
- Always specify both `width` and `height` — Iconify defaults are not consistent.

### Standard sizes

Use these consistently within a template:
- Step/feature icons (the main content): **44×44**
- Inline accent icons (next to a label): **20–24**
- Header/footer brand mark: as designed (usually 32–40)

If a template has step icons mixing 28×28 and 44×44, flag as 🔴 有風險(寄出去可能會出事) — visual hierarchy is inconsistent.

### Semantic matching

Pick the right icon for the meaning. Common mismatches seen in real transactional templates:

| Don't use | Use instead | When |
|-----------|-------------|------|
| `menu` (hamburger) | `info` | For "explainer" or "details" content |
| `sun` | `refresh-cw` or `zap` | For "renewal", "sync", "auto" |
| `bell` | `mail` | For "notification arrived" / "you have a message" |
| `circle` | `check-circle` | For "completed" / "success" |
| `x` | `alert-circle` | For "error" (red x is destructive; alert is informational) |

When reviewing, ask: does the icon's visual meaning match the text next to it? If a step labeled "重新整理設定" has a sun icon, that's a semantic mismatch — flag as 🟢 可以更好.

### Iconify fallback

Iconify CDN is reliable but not infallible (rare outages, some corporate firewalls block it). For high-stakes icons (CTA-adjacent), note as 🟢 可以更好 — long-term, hosting Lucide PNGs on your own CDN is more bulletproof.

## Font stack

Email web fonts work in Apple Mail, iOS Mail, some Gmail. They don't work in Outlook desktop. Always lead with system fonts as fallback.

### Chinese font fallback: two valid approaches

For Traditional Chinese (zh-TW / zh-Hant) templates, the font stack decision involves a tradeoff. Both approaches are valid — flag the absence of either as 🔴 有風險, but in the review note, explain the choice so the user can confirm intent.

**Approach A: Unified Chinese font across platforms (recommended default)**

Explicitly include Chinese fonts in the fallback chain so all platforms render Chinese in a similar "modern sans-serif" style:

```css
font-family: 'Open Sans',
             -apple-system, BlinkMacSystemFont, "Segoe UI",
             "PingFang TC",          /* Apple platforms */
             "Microsoft JhengHei",    /* Windows */
             "Noto Sans TC",          /* Linux / some Android */
             Verdana, Arial,
             sans-serif;
```

Result: Chinese characters render in a consistent sans-serif look across Mac (PingFang), Windows (微軟正黑體), and Linux (思源黑體). No platform falls back to old serif fonts like 新細明體 (PMingLiU).

**Why this matters for transactional EDM**: Old serif fonts (新細明體) on Windows make financial/transactional emails look "untrustworthy" — users may instinctively flag the message as spam-like.

**Approach B: Platform-native fallback**

Let each platform pick its own default Chinese font. Designer accepts the visual variation:

```css
font-family: 'Open Sans', Verdana, Helvetica, Arial, sans-serif;
```

Result: Chinese characters render as whatever each system defaults to — PingFang on Apple, 新細明體 on Windows, etc.

**When this is valid**: design system has already accepted the variation; or the template has minimal Chinese content where the difference is negligible; or the brand intentionally embraces platform-native typography.

### How to review

When you find a template with a font stack that has no Chinese font (Approach B):

- Flag as 🔴 有風險
- In the finding, write: "This template uses platform-native Chinese fallback. If this is intentional (visual variation between Mac/Windows is acceptable), no change needed. If you want unified Chinese rendering, switch to Approach A."

Don't assume the user wants Approach A — let them confirm.

## Width and dimensions

- Main container: max-width 600px (industry standard, fits all clients without horizontal scroll)
- Set width as both HTML attribute and CSS: `<table width="600" style="width: 600px;">` — Outlook reads the attribute, others read the CSS
- For images: same dual approach — `<img width="44" height="44" style="width: 44px; height: 44px;">`

If a template has CSS-only dimensions on a top-level table, flag as 🔴 有風險(寄出去可能會出事) (Outlook will render full-bleed).

## Inline vs. `<style>` block

Some clients (notably old Gmail, Yahoo) strip `<style>` blocks. Critical styling must also be inline. The `<style>` block is for:
- `:hover` states
- `@media` queries (responsive, dark mode)
- Pseudo-class selectors like `a:link`

Anything that needs to work even after `<style>` is stripped goes inline.

When reviewing, check that every visual rule has an inline equivalent. CTAs especially — if the button background is only in `<style>`, it'll be a transparent box in some clients.
