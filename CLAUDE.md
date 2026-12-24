# Cattle vaccination UCD prototype

GOV.UK Prototype Kit (Express and Nunjucks, govuk-frontend 5) for the bovine TB vaccination service. Custom routes are in `app/routes.js`; views are in `app/views/vax/`.

## Versions

- Each prototype version has its own folder under `app/views/vax/` (for example `v1-6`, `v1-7`, `v1-8`) and its own URLs (`/vax/v1-8/…`).
- Work on one version must not change another. Earlier versions are used in research and demos.
  - Copy templates and includes rather than sharing them.
  - Add new routes, or options a screen opts into, rather than changing existing behaviour.
  - In `app/routes.js`, check that a line is not used by an older version before editing it.
- v1-8:
  - Routes start at `const VAX_V18` in `app/routes.js`.
  - Its answers are under its own session keys (`v18-…`).
  - It always uses Pinecone Grove Farm (CPH 12/390/6810).
  - The header service name is "Manage Bovine TB", from its own includes (`includes/vax/header-v1-8.html`, `contact-us-for-help-v1-8.html`).
- Every new screen needs a URL and a page title (`<title>`, written as "[Page name] – Manage Bovine TB", with "Error: " in front when there is an error). Ask if either is missing.

## UX notes (`app/views/vax/v1-8/ux-notes.html`)

Update the notes whenever the prototype changes, in the same piece of work. Write them as follows.

### Each screen's section

Sections in this order: Purpose; **Page parts: what shows, when, and what happens**; Where data comes from; Validation; Data saved; Accessibility.

**Page parts** has one item per part of the page, top to bottom. Each item has:

1. The part's name in bold.
2. Links to its GOV.UK Design System components, in `<span class="ds-links">`. MoJ add another and accessible autocomplete link to their own documentation. Print layouts (the printed list, the report) have no links.
3. Sub-bullets:
   - *When:* when the part shows, if not always.
   - *Shows:* every variation of its content, what shows when nothing was given ("Not set", "0", "None") and formats ("DD Month YYYY", "April 2033").
   - What happens when it is used: where each button or link goes, and what changes.

Errors and Buttons are parts of their own. Buttons says where Back and "Save and continue later" go. A screen with several states can have a one-line summary of the states above the list.

Don't list everything visible on the screen. Say what each part is for, how it behaves and how it varies, all in one place, so nothing about one thing is split across sections.

### Writing rules

- Refer to screens by URL, in `<code>/slug</code>`, for example `<code>/cattle-on-the-farm</code>`. Don't use screen numbers (4a, 8b) or loose names. Section headings keep the screen name, with the path under them. `/vaccination-task` is called the "CPH task list".
- Keep quoted interface text (button labels, headings, messages) in quotes, word for word.
- Never write `{{ }}` or `{% %}` in the notes. The page is rendered by Nunjucks, so they come out empty. Use placeholders instead, such as `[CPH number]` or `[date list created: DD Month YYYY]`.
- Code snippets (mostly in Accessibility) go in `<pre class="snippet"><code>…</code></pre>`, with the HTML escaped. Use placeholders, not the test farm's values.
- Take the content and its variations from the templates and `app/routes.js`, not from memory.
- Design decisions are D1, D2… and open questions U1, U2…, in the Decisions and Unknowns sections. Refer to them by number. Prototype shortcuts go in a `<div class="proto">` box.
