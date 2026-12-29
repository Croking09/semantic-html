---
name: semantic-html
description: Write, review, and refactor semantic HTML in pages, templates, JSX, Vue, and other web components. Use when simplifying nested divs, choosing native HTML elements, fixing heading hierarchy or landmarks, or replacing simulated controls with accessible native controls.
---

# Semantic HTML

## Understand the page before changing tags

1. Identify what users read, which items repeat, where links lead, and what actions controls perform. Inspect the parent layout and the HTML that components render. Class names such as `card` and `sidebar` are clues only.
2. For a review, report issues and proposed fixes without editing. For an implementation, write or update the markup using the project's syntax. Stay within the requested scope.
3. Check tag selectors, CSS combinators, delegated events, element references, and tests. Preserve copy, URLs, IDs, classes, data attributes, and public interfaces. Update affected dependencies.
4. Choose elements by purpose. Keep a `div` for layout and a `span` for inline styling when no more specific meaning applies. Remove wrappers only after checking layout and behavior.

## Structure the page

- For complete documents, use `<!doctype html>`, set `lang` on `html` to the actual content language, and put page content in `body`. Include UTF-8, a descriptive title, and a responsive viewport in `head`. Preserve relevant metadata, icons, styles, and scripts. Mark language changes with `lang`.
- Use one visible `main` for the page's primary content. Check whether the layout already supplies it. Keep repeated site navigation and other shared page furniture outside it.
- Use `header` for introductory content or navigation aids and `footer` for closing information. Both can belong to a page or an individual article. An article header does not serve as the page banner.
- Use `nav` for major navigation blocks. Give navigation landmarks with different destinations distinct accessible names. Prefer `aria-labelledby` when a visible heading exists and `aria-label` otherwise. Use `search` to group search functionality where appropriate.
- Use `article` for independently distributable content, `section` for a distinct theme that usually merits a heading, and `aside` for tangential material. A sidebar may contain primary navigation. Give a section an accessible name when exposing it as a region helps users navigate.
- Outline headings in reading order. Prefer one `h1` for the page topic. Descend one rank at a time for subtopics and return to the appropriate rank when a branch ends. A `section` does not reset heading ranks. Derive reusable component heading levels from context. Set font sizes in CSS.

## Mark up the content

- Use `p` for paragraphs, `br` for meaningful line breaks such as verse, and `hr` for thematic breaks. Handle spacing with CSS.
- Use `ul` for unordered collections and `ol` for steps or rankings. Wrap each item in `li` and nest sublists inside the relevant item. Use `dl` with `dt` and `dd` for terms and descriptions.
- Distinguish importance (`strong`) from spoken emphasis (`em`). Use `b` to draw attention and `i` for an alternate voice or technical term. Avoid obsolete elements such as `font` and `big`. Use `s` for outdated information and `del` for editorial deletions.
- Use `q` or `blockquote` for quotations. Keep attribution outside the quotation. Use `cite` for the title of a work, `address` for article or document contact details, `time datetime` for machine-readable dates, and `abbr` for abbreviations. Expand unfamiliar acronyms on first use.
- Combine `pre` and `code` to preserve whitespace in code samples. Escape characters that would be parsed as markup. Use `sub`, `sup`, `ruby`, and `rt` when the notation calls for them.
- Use `table` for data related across rows and columns. Add a `caption` when it clarifies the subject. Group `tr` rows in `thead`, `tbody`, and optionally `tfoot`. Distinguish data cells (`td`) from headers (`th` with `scope="row"` or `scope="col"`). Check associations across `rowspan` and `colspan`. Use `id` and `headers` for complex relationships when scope is ambiguous. Use CSS for layout.
- Write `alt` for the information each image contributes. Use `alt=""` for decorative or redundant images. If an image is the only content of a link, convey its destination. Group self-contained media and captions with `figure` and `figcaption`. Preserve dimensions and responsive sources.
- For audio and video, check playback `controls`, alternative `source` elements, caption tracks using `track`, transcripts, and audio descriptions as appropriate. Flag missing resources without inventing them.

## Preserve native behavior

- Use `a` with a real `href` and descriptive text for navigation. Verify relative paths and fragments from the rendered page. Use `button type="button"` for actions and `type="submit"` for submission. Avoid accidental resets. Keep secondary actions outside a card's link.
- Prefer native controls, including `details` with `summary` for disclosures. Remove redundant roles and key handlers that duplicate native activation. Keep necessary ARIA states such as `aria-expanded` synchronized with custom panels. Give icon-only buttons accessible names.
- Associate each field with a visible `label` using `for` and a unique `id`, or valid nesting. A `placeholder` cannot replace a label. Group related options with `fieldset` and `legend`. Connect hints and errors using `aria-describedby` where appropriate.
- Choose the `input` type by data meaning. Keep identifiers with leading zeros as text. Use `textarea` for multiline input and `select` with `option` for fixed choices. Preserve `name`, `value`, radio groups, `action`, method, and submitted data. Disabled controls are omitted from submission. Apply `required`, limits, or `pattern` only when supported by the data contract. Retain server-side validation.

## Example

Each news item beneath the page heading introduces a story and offers a separate save action.

```html
<div class="row">
  <div class="title" onclick="location.href='/news/7'">New opening hours</div>
  <div class="save" onclick="save(7)">Save</div>
</div>
```

Keep the layout wrapper and give each interaction its own native element.

```html
<div class="row">
  <h2 class="title"><a href="/news/7">New opening hours</a></h2>
  <button class="save" type="button" onclick="save(7)">Save</button>
</div>
```

If the parent is a `ul` or `ol`, use an `li` for the row. For a simple list of links without subordinate content, omit the heading. Follow the project's event binding conventions.

## Verify the result

1. Inspect the rendered DOM and reading order. Look for duplicate IDs, paragraphs implicitly closed by the parser, nested forms, and interactive controls inside links or buttons. Run available local checks.
2. Inspect headings, landmarks, and accessible names in the accessibility tree. Test Tab and Shift+Tab, Enter on links and buttons, and Space on buttons. Check visible focus, single activation, destinations, and form submission.
3. Compare layouts at relevant viewport widths. Check heading margins, list indentation, native control styling, and interaction states. Adjust only affected styles.
4. Summarize ambiguous decisions, checks performed, and any remaining gaps. If only a snippet is available, state assumptions about its surroundings.

Consult the [MDN curriculum](https://developer.mozilla.org/en-US/curriculum/core/semantic-html/) for core concepts, the [HTML Standard](https://html.spec.whatwg.org/multipage/sections.html) for structural questions, and the [WAI page regions guide](https://www.w3.org/WAI/tutorials/page-structure/regions/) for landmark selection.
