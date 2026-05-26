# Structure & Syntax Checklist

*Last validated against current client behavior: 2026-05-26.*

## Quick checklist

- [ ] HTML comments use `<!-- ... -->` (no `<!- ... ->`, no `<!- ... -->`)
- [ ] No stray closing tags (`</td>`, `</tr>`, `</table>` without matching open)
- [ ] No void-element close abuse (`</br>`, `</hr>`, `</img>` — these are wrong)
- [ ] All `&` in URLs and text are `&amp;` (especially in `href` attributes)
- [ ] All `<table>` have explicit `cellpadding="0" cellspacing="0" border="0"` attributes
- [ ] All `<img>` have `border="0"` and `style="display:block"` (or equivalent inline)
- [ ] No `<div>` used where a `<table>` is needed for Outlook layout
- [ ] No CSS class names that contain `:` or `[]` (some clients break on these)
- [ ] `<head>` contains the five required meta tags (charset, viewport, x-ua-compatible, format-detection, x-apple-disable-message-reformatting)
- [ ] No dev placeholder content (`href="#"`, `href=""`, Lorem ipsum, "TODO", "FIXME", "待補", `placeholder.jpg`)
- [ ] No HTML comments leaking internal info (employee names, internal URLs, sensitive notes)

## Detailed rules

### Broken HTML comments leak markup

The single most damaging structural bug. A malformed comment doesn't fail silently — it dumps the comment content as visible text into the email body.

**Wrong:**
```html
<!- pre-header text ->
<!-- pre-header text ->
<!- pre-header text -->
```

**Right:**
```html
<!-- pre-header text -->
```

When reviewing, search the HTML for `<!-` and `->` as standalone patterns. Any match that isn't part of a valid `<!--` or `-->` is a blocker.

### Stray closing tags

Especially common: extra `</td>` left behind after editing nested tables. Outlook may render this as an empty cell shifting layout; Gmail may swallow it; iOS Mail may show artifacts.

When you see a sequence like `</td></td>` or `</tr></tr></table></table></table>` with one too many of any tag, flag it. Quick mental check: count opens and closes for each tag inside a given table block.

### Void elements don't have closing tags

`<br>`, `<hr>`, `<img>`, `<meta>`, `<link>` are void in HTML5. Closing them as `</br>` is technically an unknown end tag and gets handled inconsistently — some clients render an extra line break, some ignore it.

**Wrong:** `<br></br>`, `</br>`, `<hr></hr>`, `</hr>`
**Right:** `<br>` (HTML5) or `<br />` (XHTML — also fine, both accepted)

### Unescaped `&` in URLs

If a URL contains query string parameters, every `&` between params must be `&amp;` in HTML attribute context. An unescaped `&utm_source=...` makes the parser treat what follows as an entity reference; some clients will drop the rest of the URL.

**Wrong:**
```html
<a href="https://acme.example/activate?id=abc&utm_source=edm">
```

**Right:**
```html
<a href="https://acme.example/activate?id=abc&amp;utm_source=edm">
```

For Branch deeplinks, the URL itself is short and parameter-free (`https://yourapp.test-app.link/4QdgXzF0r3b`) — but if you append UTM params, escape the `&`.

### Required `<head>` meta tags

Every transactional EDM should have these five. Missing any is a 🔴 有風險 issue.

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta http-equiv="X-UA-Compatible" content="IE=edge">
<meta name="format-detection" content="telephone=no, date=no, address=no, email=no, url=no">
<meta name="x-apple-disable-message-reformatting">
```

The fifth tag (`x-apple-disable-message-reformatting`) stops Apple Mail from auto-reformatting the email at small widths — it occasionally rewrites `font-size`, table widths, and link colors otherwise.

Plus the dark-mode opt-out (see `visual-styling.md`):

```html
<meta name="color-scheme" content="only light">
<meta name="supported-color-schemes" content="only light">
```

### Table attributes

Outlook (Word rendering engine) needs explicit attributes, not CSS, for zero spacing. Even if you set `border-collapse: collapse` in CSS, also set the attributes:

```html
<table role="presentation" cellpadding="0" cellspacing="0" border="0" width="100%">
```

The `role="presentation"` is for accessibility (see `accessibility.md`) — tells screen readers this table is layout, not data.

### `<img>` attributes

Every image should have:
- `border="0"` — some old Outlook adds a border around linked images
- `alt="..."` — see `accessibility.md`
- `style="display:block"` — Gmail adds whitespace below inline images otherwise
- Explicit `width` and `height` attributes (as HTML attributes, not just CSS) — Outlook ignores CSS dimensions in some contexts

```html
<img src="..." alt="..." border="0" width="44" height="44" style="display:block">
```

### Class names

Some clients (notably older Outlook.com) choke on CSS selectors containing `:` or `[]`. Avoid class names like `.btn:hover` as a class (the pseudo-class in a selector is fine, but `class="btn:hover"` on an element is not).

Also avoid clashing with common client classes — e.g. `.email-body` is hijacked by some webmail.

## Leftover / dead code

Templates that have been edited multiple times accumulate residue: dead comments, commented-out blocks, unused CSS, dev placeholders, etc. There are two distinct concerns here — handle them differently:

### Group A: Real risks (each item flagged separately as 🔴 有風險)

These actually break things or leak sensitive content. Each gets its own line item in Phase 2.

| Pattern | Why it's 🔴 |
|---|---|
| `href="#"`, `href=""`, `href="javascript:void(0)"` | Dev placeholder. Recipient clicks → nothing happens, looks broken |
| `<img src="placeholder.jpg">`, `<img src="dummy.png">` | Image will be broken when sent |
| Text like "Lorem ipsum", "TODO:", "FIXME:", "待補", "(尚未確認)" | User sees the placeholder text |
| `<!--` comments containing employee names, internal URLs, server paths, sensitive TODO | Leaks internal info — recipient can view-source and read it |
| `<a>` with empty `href` and visible link text | Looks like a link but does nothing |

When reviewing, flag each one separately. Example Phase 2 entry:

> **N. 信件裡有一個按鈕 / 連結點下去不會跳轉**
> - 誰會看到 / 看到的樣子:所有收件者點到該連結時。看起來是可以點的連結,點下去頁面不動
> - 為什麼:`<a href="#">` 是開發時的暫時填空,還沒換成真實的 URL

### Group B: Cleanliness issues (BUNDLE ALL into ONE 🟢 item)

These don't break anything — they're code hygiene. **Combine all detected types into a single 🟢 可以更好 line item.** Don't list each dead comment / unused class separately — that drowns the review in noise.

Things to detect for the bundled item:

- HTML comments that are clearly dead notes (`<!-- TODO ... -->`, `<!-- 設計師 v2 -->`, `<!-- FIXME -->`) — but only flag if there are several, not for one or two
- Whole blocks of commented-out HTML (multi-line `<!-- ... -->` containing tags)
- CSS classes defined in `<style>` but never used in the document
- Empty tags like `<p></p>`, `<span></span>`, `<div></div>` (excluding deliberate spacers)
- Excessive consecutive `<br>` (3+ in a row)
- `<table>` cells with only `&nbsp;` that aren't structural spacers
- Duplicated inline style properties (`style="padding:10px; padding:10px;"`)
- `id` attributes on elements that aren't anchored to (email rarely uses anchors)
- `<meta name="generator">`, `<meta name="author">` (leak internal tooling info)
- Class names referenced on elements but not defined anywhere in `<style>` or external CSS

**Single Phase 2 entry format** (combine all findings into one):

> **N. 這份 template 累積了一些殘留的「沒用的東西」(乾淨度問題)**
> - 看到的樣子:不影響使用者收信顯示,但 HTML 裡有不少冗餘
> - 為什麼:多次編輯後留下的痕跡。例如:
>   - 死掉的註解 X 處
>   - 註解掉的舊版區塊 X 段
>   - 定義了但沒用的 CSS class X 個 (例如 `.btn-old`, `.v1-header`)
>   - 多餘的空 tag / `<br>` X 處
>   - 透露內部工具的 meta tag (Adobe Dreamweaver、作者名稱)
> - 怎麼處理:這些不會壞,但建議清理。可以一次清掉

The user can decide whether to clean up — usually they will, since a clean template is easier to maintain. But it's one decision, not 15.

**Edge cases:**

- **`<meta name="generator">`** containing an internal tool name → if it might leak sensitive info (internal codename, version), promote to 🔴 (info leak). If it's just "Mailgun" or "Adobe" — bundle into Group B.
- **Single dead comment** like one `<!-- header -->` — don't flag at all. People write comments for navigation; only flag when there's a pattern of dead notes.
- **`<table>` cells with `&nbsp;`** that are clearly intentional spacers (e.g. forming a gutter system) — don't flag.
- **`id` on the outer `<table>`** for testing purposes — borderline; flag if there are several unused IDs.

## How to scan quickly

When reviewing a new template, run these mental greps first:

1. `<!-` and `->` standalone — broken comments
2. `</br>`, `</hr>` — wrong void closes
3. `&` not followed by `amp;`, `lt;`, `gt;`, `quot;`, `#` in attribute context — unescaped ampersand
4. `</td></td>` or other double-close patterns — stray tags
5. `<img` without `alt=` — accessibility issue
6. `<table` without `cellpadding=` — missing layout attribute
7. `href="#"`, `href=""`, `javascript:void`, `placeholder`, `lorem ipsum`, `TODO`, `FIXME`, `待補` — dev residue (🔴)
8. `<!--` blocks longer than one line, especially containing tags — commented-out old code (🟢 bundle)
9. `.[class-name] {` in `<style>` then check if `class="[class-name]"` appears anywhere — unused CSS (🟢 bundle)
10. `<meta name="generator"`, `<meta name="author"` — internal tool leak (🟢 bundle, or 🔴 if sensitive)
