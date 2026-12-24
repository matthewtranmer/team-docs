# test-documentation
Test Run of Documentation Site

## Editing the docs

The site is built by GitHub Pages (Jekyll) straight from this repository — there is nothing to install or build.

- **Pages** live in `documentation/` as Markdown files.
- **Page headings** come from the **Title** field in Pages CMS (`title` in Markdown front matter).
  Start the body with your content and use `##` for section headings.
- **Application guides** live in `documentation/inbox/`, `documentation/access/`,
  `documentation/enterprise/`, and `documentation/workbench/`. Each folder's
  `index.md` is its landing page.
- **Developer docs** live in `documentation/developer/`. Shared guides can live
  directly under `documentation/`, and `documentation/holding/` contains
  unlisted material and redirects for moved guides.
- **The overview welcome** is edited in `documentation/index.md`. Application
  summaries are in [`_data/doc_sections.yml`](_data/doc_sections.yml).
- **Section links** use the existing `<a class="offset" name="..."></a>` lines placed just above a heading;
  link to them with `page-name#name`.
- **Tip / Remember boxes** are blockquotes followed by `{: .alert.alert-info}` on its own line.
- **Screenshots** can be clicked to enlarge. Leave a blank line between an image and a `---` line below it,
  otherwise the image is turned into a heading.
- **Support details** (phone, email, hours) shown in the header, sidebar and footer are set once in
  [`_config.yml`](_config.yml).

### Adding a page to the menu

Put the Markdown file in the appropriate application or Developer folder.
Jekyll assigns the section from the folder. Files directly under
`documentation/` are shared guides. The application labels, landing URLs,
and display order are in [`_data/doc_sections.yml`](_data/doc_sections.yml).
Choose **Navigation group** when editing a guide in Pages CMS to list it in
grouped navigation and search. To add a choice, open **Navigation groups** in
Pages CMS and save a new row with a unique **Group ID** and a **Display title**.
Keep the ID stable when renaming a group's display title.
When editing Markdown directly, set `nav_group` to an ID from
[`_data/nav_groups.yml`](_data/nav_groups.yml).
Use `nav_group: overview` on a shared guide to list it directly below Overview.
Application and Developer guides with no `nav_group` appear at the top of
their sidebar section. Ungrouped shared guides appear directly below Overview,
before guides in the overview group. Landing-page cards and search use grouped guides.
Use a numeric `nav_order` to sort pages within a group or among ungrouped
guides. Use gaps such as 10, 20, and 30 so you can insert pages between them later.

```yaml
---
title: Example Guide
nav_group: using-labtrac
nav_order: 30
description: A short summary for the page metadata.
---
```

Jekyll supplies the page URL. Use `nav_title` if the menu label should differ
from the page title.
The sidebar generates section links from level-two headings (`##`).
Existing anchors immediately before those headings take precedence over
generated heading IDs.
The sidebar, breadcrumbs, landing cards, previous/next links, and search all
use this front matter. Previous/next navigation stays within the application,
Developer, or shared guides. Search covers all three.

### Theme files

| File | Purpose |
| --- | --- |
| `_layouts/default.html` | Page shell: header, sidebar, footer |
| `_layouts/overview.html` | Documentation home: search, applications, developer links |
| `_layouts/section.html` | Application and Developer landing pages |
| `_layouts/article.html` | Documentation pages: breadcrumbs, "On this page", previous/next |
| `_includes/` | Header, sidebar, cards, icons and other pieces |
| `stylesheets/docs.css` | All styling, including dark mode and mobile layout |
| `javascripts/docs.js` | Search, menu, "On this page" tracking, screenshot zoom |
| `search.json` | Search index, generated automatically on each build |
