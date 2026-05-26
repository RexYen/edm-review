# Accessibility Checklist

*Last validated against current client behavior: 2026-05-26.*

## Quick checklist

- [ ] All `<table>` used for layout have `role="presentation"`
- [ ] All `<img>` have `alt=""` attribute (empty for decorative, descriptive for meaningful)
- [ ] Functional icons (CTA-adjacent, status indicators) have meaningful `alt`
- [ ] Decorative icons (background flourishes) have `alt=""` (empty)
- [ ] `<html>` has `lang` attribute matching the template's primary language (e.g. `lang="zh-Hant"` for Traditional Chinese)
- [ ] Headings use semantic tags or `role="heading"` with `aria-level`
- [ ] Color is not the only way to convey information (e.g. error messages have icon + text, not just red)
- [ ] Text-to-background contrast meets WCAG AA (4.5:1 for body text, 3:1 for large text)
- [ ] CTA buttons have text content, not just an image
- [ ] No information conveyed only in `aria-label` (most email clients ignore ARIA)

## Detailed rules

### `role="presentation"` on layout tables

Screen readers announce tables as data tables by default ("table with 4 rows, 2 columns") which is meaningless for layout tables. Mark every layout table:

```html
<table role="presentation" cellpadding="0" cellspacing="0" border="0">
```

When reviewing, every `<table>` should have this role unless it's a genuine data table (e.g. an itemized invoice with rows of products). If a template has 5 tables and none have the role, flag as 🔴 有風險(寄出去可能會出事).

### Alt text discipline

The single biggest accessibility miss in email. Rules:

**Functional icons** (paired with meaningful text and conveying additional info):
```html
<img src="check-icon" alt="已完成" width="44" height="44">
```

**Decorative icons** (visual flourish, the meaning is fully in adjacent text):
```html
<img src="sparkle" alt="" width="20" height="20">
```

Empty `alt=""` is correct for decorative — it tells screen readers to skip the image. Missing `alt` entirely is wrong — screen readers will read out the filename or URL.

**CTAs that are images** (image-only button):
```html
<img src="cta-button.png" alt="立即啟用 Apple Pay">
```

Use the action text as alt — what the user would say to describe the button.

**Brand logos in header**:
```html
<img src="brand-logo" alt="${BRAND_NAME}" width="120" height="40">
```

Brand name as alt (literal text, not a variable — `${BRAND_NAME}` here is a placeholder for your actual brand). Don't add "logo" — screen readers already announce "image".

When reviewing, check every `<img>`:
- Missing `alt` → 🔴 有風險 (若是 CTA 或關鍵狀態圖示則升為 🔴 有風險)
- Has `alt=""` on a meaningful image → 🔴 有風險 (decorative-marked but actually meaningful)
- Has redundant `alt` like "image of check" → 🟢 可以更好 (just "check" or "completed")

### Language declaration

Set `lang` on the root `<html>` element. For Traditional Chinese templates:

```html
<html lang="zh-Hant">
```

If the template is missing `lang`, screen readers may use the user's default language settings and mispronounce non-default-language content. Flag as 🔴 有風險。

For templates with mixed languages (e.g. English brand name in Chinese body), you don't need to mark every language switch — only set the dominant language at the root.

### Data tables: `<th scope>` (optional check)

**Default behavior: do NOT flag missing `scope` attributes** unless the user explicitly says "also check data table a11y" or "do a thorough a11y review".

This project has not adopted `scope` as a required standard. The rule is documented here for completeness, but Claude should treat it as opt-in.

**What `scope` does:**

For genuine data tables (e.g. invoice rows, license-plate / ID-number tables), `<th scope="col">` tells screen readers which header belongs to which direction. Without it, screen readers list all headers, then all cells, with no clear pairing — confusing when data is numeric strings that look similar (license plates, ID numbers, dates).

```html
<table class="svc-table">
  <thead>
    <tr>
      <th scope="col">服務名稱</th>
      <th scope="col">車牌號碼</th>
      <th scope="col">證件號碼</th>
    </tr>
  </thead>
  ...
</table>
```

**Zero rendering impact** — purely semantic, all email clients ignore it visually.

**When to flag (only if user opts in):**
- The table contains data the screen-reader user needs to act on (license plates, ID numbers, amounts owed)
- Multiple rows of similar-looking data where pairing matters

**Why it's optional**: This is an organizational policy decision, not a technical correctness decision. Reviewers should ask the team before adopting it as a standard.

### Heading structure

Email doesn't strictly need a heading hierarchy (it's not a long-form document), but if the template has visual headings, mark them semantically:

```html
<!-- Visual heading using table cell, mark it -->
<td role="heading" aria-level="1" style="font-size: 24px; font-weight: bold;">
  訂閱已啟用
</td>
```

Or use real `<h1>`, `<h2>` tags inside cells. Most clients render them fine if you reset margins inline:

```html
<td>
  <h1 style="margin: 0; font-size: 24px; font-weight: bold;">訂閱已啟用</h1>
</td>
```

Either approach works. Missing heading semantics on a clear visual heading → 🟢 可以更好.

### Color and information

If the only way to know "this is an error" is the color red, blind/low-vision users miss it. Pair color with:
- An icon (`alert-circle` for warning, `x-circle` for error, `check-circle` for success)
- Explicit text ("錯誤:" before the message)
- Both

When reviewing, look at color-coded sections (red boxes, green boxes, yellow boxes). If the content makes sense without the color, fine. If "this is bad news" is conveyed only by the red background, flag as 🔴 有風險(寄出去可能會出事).

### Contrast

Body text: 4.5:1 against background.
Large text (≥24px, or ≥18px bold): 3:1.

Common pitfalls:
- Gray text on white (`#999999` on `#ffffff` is 2.85:1 — fails AA)
- Saturated brand color text or buttons on white (e.g. brand yellow `#FFD700` on white is 1.32:1 — fails badly)
  - Light-background buttons should always have dark text inside (e.g. `#1a1a1a` on `#FFD700` is 14:1 — passes)
- Light gray dividers may be invisible to low-vision users — that's usually OK if they're truly decorative

When reviewing, mentally check the lowest-contrast text. If anything looks washed out, run it through a contrast checker.

### Ignore ARIA (mostly)

Most email clients strip or ignore ARIA attributes (`aria-label`, `aria-describedby`, etc.). Only `role="presentation"` is reliably respected. Don't put critical information into ARIA — put it in actual content.

Counterexample: if a CTA's link text is just "點此" (click here), don't add `aria-label="啟用您的 Apple Pay 自動扣款"` — the aria-label won't be read. Instead, make the link text descriptive:

```html
<a href="...">啟用 Apple Pay 自動扣款</a>
```

### Link text quality

Avoid generic link text like "點此", "這裡", "click here". Screen readers can list all links on a page — generic text gives users no context. Use descriptive text:

**Wrong:**
```
有問題?點此聯繫我們。
```

**Right:**
```
有問題?請聯繫我們的客服團隊。
```

Where "聯繫我們的客服團隊" is the link.

When reviewing, find every `<a>` and check the link text. Generic "點此" → 🟢 可以更好.

## What's worth flagging vs not

Email accessibility is constrained by client support. Don't suggest things clients ignore.

**Worth flagging:**
- Missing `alt` (universally respected)
- Missing `role="presentation"` (respected by screen readers)
- Missing `lang` (respected by screen readers + clients)
- Color-only information (real impact on real users)
- Poor contrast (real impact)
- Generic link text (real impact)

**Not worth flagging:**
- Missing `aria-label` (stripped/ignored by most clients)
- Missing `tabindex` (not how email is navigated)
- Missing skip links (email isn't long-form)
- Missing landmark roles like `<main>`, `<nav>` (email isn't a page)

Keep the review actionable — every flagged item should have a real effect on a real user.
