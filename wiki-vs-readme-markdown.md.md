## Features that work in repo files (README.md, etc.) but **not** in Wiki pages

**Footnotes** — GitHub's own docs explicitly state "Footnotes are not supported in wikis." The `[^1]` syntax simply renders as literal text in wiki pages.

**Interactive task list checkboxes** — This is the one you noticed. GitHub added *read-only* task list rendering to wikis back in 2014, so the `- [ ]` syntax *should* render as disabled (non-clickable) checkboxes in wiki pages. If you're seeing them not render at all, that may be a rendering regression. In repo `.md` files, they reliably render as visual checkboxes (read-only). Checkboxes are truly interactive (clickable) only in Issues and PR descriptions.

**Autolinked references to issues/PRs** — In repo files, typing `#123` or a full issue URL auto-links to that issue with hover previews. Wiki pages have limited or inconsistent support for this.

**Relative file links** — In a README, you can link to `./docs/guide.md` and it resolves within the repo tree. In wikis, the link syntax requires the full URL of the wiki page, since the wiki is a separate git repository with a flat file structure. Relative paths behave differently and often break.

## Features that work in Wiki pages but **not** in repo files

**Double-bracket wiki links** — Wiki pages support the `[[Page Name]]` syntax for linking between wiki pages, and `[[url|alt text]]` for images. This syntax does nothing in a README.

**Sidebar and footer files** — Wikis support special `_Sidebar.md` and `_Footer.md` files that auto-render on every page. No equivalent exists for repo markdown.

**Multiple markup formats** — Wikis can use Markdown, MediaWiki, AsciiDoc, Textile, and other formats via a file extension–based converter system, selectable from an "Edit mode" dropdown. Repo files are limited to Markdown (and a few others like `.rst` for rendering).

## Features with **different behavior** between the two

**Line breaks** — In issues, PRs, and discussions, GitHub renders a single line break automatically. In `.md` files, you need two trailing spaces, a backslash, or an HTML `<br>` to create a line break. Wiki pages (being `.md` files under the hood) follow the stricter `.md` file behavior.

**Alerts/admonitions** — The `> [!NOTE]`, `> [!WARNING]`, etc. syntax has had inconsistent support across contexts. Some sources report they now work in wikis, but historically they were limited to issues, PRs, discussions, and repo files. It's worth testing in your specific wiki.

**Mermaid diagrams** — GitHub's docs now list diagram rendering as available in "issues, discussions, pull requests, wikis, and Markdown files." However, Mermaid support was added to wikis later than to repo files, and some users still report inconsistencies.

**Image handling** — In repo files, standard Markdown image syntax (`![alt](path)`) works with relative repo paths. In wikis, relative image paths are unreliable — the double-bracket syntax `[[images/file.jpg]]` or absolute URLs tend to work more consistently, and `<img>` HTML tags work but only with relative paths.

**HTML sanitization** — Both contexts sanitize HTML, but wikis tend to be slightly more restrictive. For instance, `<input type="checkbox">` HTML doesn't render in either context, but wikis may strip additional HTML elements that repo files allow.

## The underlying reason

The root cause of most of these differences is that GitHub uses its open-source Markup library to convert wiki content to HTML, which is powered by the Gollum wiki engine (a separate rendering pipeline). Repo `.md` files go through GitHub's main Markdown rendering pipeline, which tends to get new GFM features first. The wiki pipeline often lags behind or implements features differently.
