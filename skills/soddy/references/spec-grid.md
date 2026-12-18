# Spec grid

Read this when the user runs `soddy grid`. It writes one HTML file so the spec can be scanned and filtered. The shell at the bottom is the page. Copy it and fill the slots from the spec. Do not restyle it: the colors, type, spacing, column order, and fixed copy are the page.

## Contents

- [Command](#command)
- [Read only](#read-only)
- [Output](#output)
- [Which spec](#which-spec)
- [Per-component specs](#per-component-specs)
- [Page title](#page-title)
- [Rows](#rows)
- [Areas](#areas)
- [Cells](#cells)
- [Counts and copy](#counts-and-copy)
- [Shell](#shell)

## Command

`soddy grid` takes no arguments and has no aliases. Recognize it the same way as the other commands in [CATALOG.md](../CATALOG.md): the user message is the command, with or without surrounding words (`run soddy grid`).

It is not an intake question and does not count against the question budget. It does not advance, reset, or exit the workflow, and it does not change the workflow checklist. It works whether a workflow is active or not.

## Read only

Specs, tests, and production code are inputs. Do not create, edit, rename, or delete them. Do not add missing ids to tests, tighten a spec, or fix coverage while building the grid.

The only write in the target project is `docs/spec-grid.html`. Creating `docs/` when that directory is missing is part of that write. Replacing an existing `docs/spec-grid.html` is the same write, not an edit to a spec, a test, or production code. If no spec has an `AC-n`, write nothing.

## Output

`<project-root>` is the nearest ancestor directory that contains `.git`. If none does, it is the current working directory. Create `<project-root>/docs/` if it is missing. Write `<project-root>/docs/spec-grid.html`. If that file already exists, replace it. Do not ask, back it up, or merge.

## Which spec

Still one HTML file. Pick sources in this order. Name any spec file you skip.

1. If a soddy run is active and intake locked a spec path, use that one file, even when other component specs exist. Do not fall through. If that file has no `AC-n`, write nothing and say that no spec was found, naming the locked path.
2. Otherwise `SPEC.md` when it contains at least one `AC-n` (a whole-project spec). Do not also pull `docs/*-spec.md`. In the reply, name any `docs/*-spec.md` files that were skipped.
3. Otherwise the per-component layout below: every `docs/*-spec.md` that contains an `AC-n`. Skip `SPEC.md` when it is only an index (shared scope, links, no acceptance criteria). Skip a component file that has no `AC-n`.
4. If no file has an `AC-n`, do not write the HTML. Say that no spec was found and name the paths you checked: `SPEC.md` and `docs/*-spec.md`, plus the locked path when a run is active.

## Per-component specs

This is step 3, or step 1 when the locked path is one component file. Do not write one HTML file per component.

A single locked component file is a single-component spec. The page title is that file's H1 plus ` spec grid`. It has one area, named from that same H1. If the file has no H1, use the basename without the extension as the title and as the area label. The row `id` is the bare criterion id (`AC-1`), so `#AC-1` works. The intro and the caption name that file's path.

Several component files become one combined grid. Finish one component before the next. Do not interleave `AC-1` from every file. Component order is the order the index `SPEC.md` links those files. Append any contributing component spec the index does not link, sorted by path. If there is no index, sort all of the paths.

The combined page title is the index `SPEC.md` H1 plus ` spec grid` when that index exists. If that index has no H1, use its basename without the extension. If there is no index, use the project directory name. Do not join the component titles.

Each component file is one area. The area label is that file's H1. If the file has no H1, the area label is the basename without the extension. `data-area` is the slug of that label, under [Areas](#areas). Chips after Edge cases follow component order.

Component specs each restart at `AC-1` and `EC-1`. The visible ID cell stays the bare id (`AC-1`). The row `id` and every constrains `href` are prefixed with that area slug (`id="home-AC-1"`, `href="#home-AC-7"`) so two components do not share an anchor. When two areas collide and the later ones are suffixed `-2`, `-3`, `ROW_ID` and every Constrains `href` use that final deduplicated `data-area` slug so anchors stay unique. An edge case's "constrains AC-n" link points at the acceptance criterion in the same file only.

A row is covered only when a Test mapping line for that id names the test file (`- AC-1 → tests/path/to/file.test.ts`; repeat the id for each file) and the test title or an adjacent comment contains that id as a whole token. The Test mapping line is authoritative over the Test path(s) field when they differ. Title extraction is under [Cells](#cells). `AC-1` in another component's tests does not cover this row. If two specs name the same test file for the same id, show that test on both rows.

The intro and the caption list the component spec paths that contributed rows, in component order, each in its own `<code>`. Do not list the index there. The index contributes the page title only.

## Page title

For one source file (a locked path, or a whole-project `SPEC.md`), the document `<title>` and the `<h1>` are that file's H1 plus ` spec grid`. If the file has no H1, use its basename without the extension as the title, and as the area label when the spec has no component grouping.

## Rows

One row per `AC-n` and `EC-n`. Do not drop or renumber them. Inside one spec file, write each acceptance criterion in numeric order, and immediately after that criterion the edge cases that constrain it, in numeric order. An edge case that constrains nothing, or that names an acceptance criterion not in that same file, comes after that file's acceptance criteria, in numeric order.

Kind text is `Acceptance` or `Edge`. `data-kind` is `ac` or `ec`. On a single-file grid the row `id` is the criterion id. On a combined grid, prefix it as described above.

## Areas

`data-area` is the slug of the area label: lowercase; replace each run of non-alphanumeric characters with a single `-`; trim leading and trailing `-`. `Home` is `home`. `App Router` is `app-router`. If the slug is empty, use the slug of the file's basename. If two areas slug the same, suffix the later ones `-2`, `-3`, in order. When a suffixed slug (for example `home-2`) would collide with another area's slug, keep suffixing (`home-2-2`) until unique.

A single-component spec has one area, its H1. If that file has no H1, the area label is the basename without the extension.

When a whole-project `SPEC.md` does not group criteria by component, use that file's H1 as the single area label. If it has no H1, use the basename without the extension. When it does group them, the area is the component name that spec already uses for that criterion. Prefer an interface or heading label that groups it. If the only name is the test-file mapping line that cites the id, use the name written there. Do not coin a shorter label. Chip order after Edge cases is the order areas first appear in the row list. Router, Home, Collection, and Model are one project's data, not a fixed chip list. Row ids on this grid stay unprefixed.

On a combined grid, each component file is one area, as above.

## Cells

Behavior is the criterion text. Escape `&`, `<`, and `>`. Render text that was in Markdown backticks as `<code>`. Escape test names, area labels, and paths the same way when they land in the page. Also escape `"` and `'` in anything inserted into an attribute.

Constrains, for an edge case that names an acceptance criterion, is a link whose visible text is the bare id (`AC-7`). The `href` is `#AC-7` on a single-file grid and `#<area-slug>-AC-7` on a combined grid. An edge case that constrains the Errors contract shows the text `Errors`. An acceptance criterion, or an edge case that names no acceptance criterion and does not constrain Errors, shows an em dash (`—`).

The test cell is the repo-relative test path, then a line break, then the test title that cites the id. A row's tests are read from every Test mapping line for that id (`- AC-1 → tests/path/to/file.test.ts`). That line is authoritative over the Test path(s) field when they differ. The title or an adjacent comment must contain the id as a whole token. A comment counts as adjacent when it sits directly above the test, or above its decorators or annotations, with no blank line between. A blank line breaks adjacency. An id in a describe or group title applies to every test inside it. For a non-JS framework, use the test function name. `AC-1` does not match `AC-10` or `AC-11`. Show the test title, never the comment. When several tests cite one id, put each title on its own line. When they sit in different files, finish one file (path, then its titles) before the next. Insert `<wbr>` after each `/` and once immediately before the extension, so the path wraps only at those points. A trailing `.test.*` or `.spec.*` is the extension (`tests/<wbr>AppRouter<wbr>.test.ts`). Otherwise break before the last dot. Do not break a word in the middle.

Covered means a test cites the id. Open means none does. When no test cites the id, the test cell is an em dash and the status is Open:

```html
<span class="status open">Open</span>
```

When at least one test cites the id, the status is Covered:

```html
<span class="status">Covered</span>
```

## Counts and copy

The four summary numbers are the count of acceptance criteria, the count of edge cases, the count of distinct test files that cite at least one row, and Rows shown. The Test files count counts each distinct file once, even when several components cite it. Rows shown starts as the total row count. The script updates it when the filter runs.

Keep this copy. Replace only the spec path:

- Intro: `Traceability for <code>SPEC_PATH</code>. Each row is one acceptance criterion or edge case, the test that cites it, and the area it covers.`
- Summary labels: `Acceptance criteria`, `Edge cases`, `Test files`, `Rows shown`.
- Caption: `Source of truth is <code>SPEC_PATH</code>. Status means a test cites the id. Test run results are not checked.`
- Search placeholder: `Filter by id, behavior, or test`.
- Empty state: `No rows match this filter.`
- Chip labels: `All`, `Acceptance`, `Edge cases`, then one chip per area.

On a combined grid, `SPEC_PATH` is the contributing component spec paths in component order, each wrapped in `<code>` and separated by a comma and a space. On a single file, it is that file's repo-relative path inside one `<code>`.

## Shell

Write the document below. Replace every token (`SPEC_TITLE`, `SPEC_PATH`, `AC_COUNT`, `EC_COUNT`, `TEST_FILE_COUNT`, `ROW_COUNT`) and delete the HTML comment in `<tbody>`. Do not leave a token in the file. Add one area chip after Edge cases for each area, in chip order:

```html
<button type="button" data-filter="area:AREA_SLUG" aria-pressed="false">Area label</button>
```

`data-filter` is `area:` plus that row's `data-area`. Rows still use `data-area="AREA_SLUG"`. `All` starts pressed. One chip is pressed at a time.

Row markup, one `<tr>` per criterion:

```html
<tr data-kind="ac" data-area="AREA_SLUG" id="ROW_ID">
  <th class="id" scope="row">AC-1</th>
  <td><span class="kind">Acceptance</span></td>
  <td>Area label</td>
  <td>Behavior with <code>backticks</code> already rendered.</td>
  <td>—</td>
  <td><code>tests/<wbr>Name<wbr>.test.ts</code><br />first test title<br />second test title</td>
  <td><span class="status">Covered</span></td>
</tr>
<tr data-kind="ec" data-area="AREA_SLUG" id="ROW_ID">
  <th class="id" scope="row">EC-1</th>
  <td><span class="kind">Edge</span></td>
  <td>Area label</td>
  <td>Behavior.</td>
  <td><a href="#TARGET_ID">AC-7</a></td>
  <td>—</td>
  <td><span class="status open">Open</span></td>
</tr>
```

`ROW_ID` is `AC-1` or `EC-1` on a single-file grid, and `<area-slug>-AC-1` on a combined grid. `TARGET_ID` is the row `id` of the acceptance criterion in the same file. The visible link text stays the bare id. A second test file in the same cell repeats the path pattern after the previous file's titles.

A row's tag is `new`, `changed`, or `preserved` when it is the first item in the parenthesized group after the id (items separated by `; `). The Constrains value is the item starting with `constrains ` in that same group. When the criterion has such a tag, put `<span class="tag">new</span>` (or `changed`, or `preserved`) immediately after the kind span in the Kind cell. Untagged rows get no tag span. Do not add a column or a filter for tags.

The page is one self-contained file. Do not add external CSS, fonts, images, or scripts. Use the shell's styling, including `.status.open`, `.tag`, and `.visually-hidden`. Do not add other rules.

`all`, `ac`, and `ec` are kind filters. A filter that starts with `area:` matches `data-area` (the slug after `area:`). Search is case-insensitive on the row's text and combines with the active chip. A hidden row uses the `hidden` attribute. `#empty` gets class `visible` only when zero rows remain.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>SPEC_TITLE spec grid</title>
    <style>
      :root {
        color-scheme: light;
        --bg: #f3f0e8;
        --paper: #fffdf8;
        --ink: #1c1915;
        --muted: #5e584f;
        --line: #e2dbcf;
        --accent: #1f5c40;
        --accent-soft: #e5f2eb;
        --chip: #fff;
        --shadow: 0 1px 0 rgba(28, 25, 21, 0.04);
      }

      * {
        box-sizing: border-box;
      }

      body {
        margin: 0;
        background: var(--bg);
        color: var(--ink);
        font: 16px/1.45 "Segoe UI", system-ui, sans-serif;
      }

      main {
        width: min(1120px, calc(100% - 2rem));
        margin: 0 auto;
        padding: 2rem 0 3rem;
      }

      header h1 {
        margin: 0 0 0.35rem;
        font-size: 1.75rem;
        letter-spacing: -0.02em;
      }

      header p {
        margin: 0;
        max-width: 68ch;
        color: var(--muted);
      }

      .summary {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 0.75rem;
        margin: 1.5rem 0;
      }

      .summary article {
        background: var(--paper);
        border: 1px solid var(--line);
        border-radius: 10px;
        padding: 0.85rem 1rem;
        box-shadow: var(--shadow);
      }

      .summary strong {
        display: block;
        font-size: 1.5rem;
        line-height: 1.1;
      }

      .summary span {
        color: var(--muted);
        font-size: 0.85rem;
      }

      .toolbar {
        display: flex;
        flex-wrap: wrap;
        gap: 0.5rem;
        align-items: center;
        margin-bottom: 0.75rem;
      }

      .toolbar input {
        flex: 1 1 16rem;
        min-width: 12rem;
        border: 1px solid var(--line);
        background: var(--paper);
        border-radius: 999px;
        padding: 0.45rem 0.85rem;
        font: inherit;
      }

      .chips {
        display: flex;
        flex-wrap: wrap;
        gap: 0.35rem;
      }

      .chips button {
        border: 1px solid var(--line);
        background: var(--chip);
        color: var(--ink);
        border-radius: 999px;
        padding: 0.3rem 0.7rem;
        font: inherit;
        cursor: pointer;
      }

      .chips button[aria-pressed="true"] {
        background: var(--ink);
        border-color: var(--ink);
        color: #fff;
      }

      .table-wrap {
        overflow-x: auto;
        background: var(--paper);
        border: 1px solid var(--line);
        border-radius: 12px;
        box-shadow: var(--shadow);
      }

      table {
        width: 100%;
        border-collapse: collapse;
        table-layout: fixed;
      }

      th:nth-child(1) { width: 9%; }
      th:nth-child(2) { width: 12%; }
      th:nth-child(3) { width: 12%; }
      th:nth-child(4) { width: 25%; }
      th:nth-child(5) { width: 13%; }
      th:nth-child(6) { width: 19%; }
      th:nth-child(7) { width: 10%; }

      caption {
        caption-side: bottom;
        text-align: left;
        padding: 0.75rem 1rem 1rem;
        color: var(--muted);
        font-size: 0.85rem;
      }

      th,
      td {
        padding: 0.65rem 0.5rem;
        text-align: left;
        vertical-align: top;
        border-bottom: 1px solid var(--line);
      }

      th {
        background: #faf7f1;
        font-size: 0.75rem;
        letter-spacing: 0.02em;
        text-transform: uppercase;
        color: var(--muted);
      }

      tr:last-child td {
        border-bottom: 0;
      }

      tr[hidden] {
        display: none;
      }

      .id {
        font-variant-numeric: tabular-nums;
        font-weight: 650;
        white-space: nowrap;
      }

      .id a {
        color: inherit;
      }

      .kind {
        display: inline-block;
        border-radius: 999px;
        padding: 0.1rem 0.45rem;
        font-size: 0.75rem;
        background: #efeae1;
      }

      tr[data-kind="ec"] .kind {
        background: #e7eef8;
      }

      .status {
        color: var(--accent);
        background: var(--accent-soft);
        border-radius: 999px;
        padding: 0.1rem 0.45rem;
        font-size: 0.75rem;
        font-weight: 650;
      }

      .status.open {
        color: var(--muted);
        background: var(--paper);
        border: 1px solid var(--line);
      }

      code {
        font-family: ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace;
        font-size: 0.84em;
      }

      td .tag {
        display: inline-block;
        margin-left: 0.35rem;
        border: 1px solid var(--line);
        color: var(--muted);
        border-radius: 999px;
        padding: 0.1rem 0.45rem;
        font-size: 0.75rem;
      }

      .visually-hidden {
        position: absolute;
        width: 1px;
        height: 1px;
        padding: 0;
        margin: -1px;
        overflow: hidden;
        clip: rect(0, 0, 0, 0);
        white-space: nowrap;
        border: 0;
      }

      .empty {
        display: none;
        margin: 0.75rem 0 0;
        color: var(--muted);
      }

      .empty.visible {
        display: block;
      }

      @media (max-width: 720px) {
        .summary {
          grid-template-columns: 1fr 1fr;
        }
      }
    </style>
  </head>
  <body>
    <main>
      <header>
        <h1>SPEC_TITLE spec grid</h1>
        <p>
          Traceability for <code>SPEC_PATH</code>. Each row is one acceptance criterion or edge case, the
          test that cites it, and the area it covers.
        </p>
      </header>

      <section class="summary" aria-label="Counts">
        <article>
          <strong>AC_COUNT</strong>
          <span>Acceptance criteria</span>
        </article>
        <article>
          <strong>EC_COUNT</strong>
          <span>Edge cases</span>
        </article>
        <article>
          <strong>TEST_FILE_COUNT</strong>
          <span>Test files</span>
        </article>
        <article>
          <strong id="shown-count">ROW_COUNT</strong>
          <span>Rows shown</span>
        </article>
      </section>

      <div class="toolbar">
        <label class="visually-hidden" for="filter-text">Filter the grid</label>
        <input id="filter-text" type="search" placeholder="Filter by id, behavior, or test" />
        <div class="chips" role="group" aria-label="Filter by kind and area">
          <button type="button" data-filter="all" aria-pressed="true">All</button>
          <button type="button" data-filter="ac" aria-pressed="false">Acceptance</button>
          <button type="button" data-filter="ec" aria-pressed="false">Edge cases</button>
        </div>
      </div>

      <div class="table-wrap">
        <table>
          <caption>
            Source of truth is <code>SPEC_PATH</code>. Status means a test cites the id. Test run
            results are not checked.
          </caption>
          <thead>
            <tr>
              <th scope="col">ID</th>
              <th scope="col">Kind</th>
              <th scope="col">Area</th>
              <th scope="col">Behavior</th>
              <th scope="col">Constrains</th>
              <th scope="col">Test</th>
              <th scope="col">Status</th>
            </tr>
          </thead>
          <tbody id="grid">
            <!-- One row per AC-n and EC-n. Delete this comment. -->
          </tbody>
        </table>
      </div>
      <p class="empty" id="empty">No rows match this filter.</p>
    </main>
    <script>
      const rows = [...document.querySelectorAll("#grid tr")];
      const input = document.querySelector("#filter-text");
      const chips = [...document.querySelectorAll(".chips button")];
      const shown = document.querySelector("#shown-count");
      const empty = document.querySelector("#empty");
      let active = "all";

      function apply() {
        const query = input.value.trim().toLowerCase();
        let count = 0;
        for (const row of rows) {
          const isKind = active === "all" || active === "ac" || active === "ec";
          const kindOk = !isKind || active === "all" || row.dataset.kind === active;
          const areaOk = isKind || (active.startsWith("area:") && row.dataset.area === active.slice(5));
          const textOk = query === "" || row.textContent.toLowerCase().includes(query);
          const visible = kindOk && areaOk && textOk;
          row.hidden = !visible;
          if (visible) count += 1;
        }
        shown.textContent = String(count);
        empty.classList.toggle("visible", count === 0);
      }

      for (const chip of chips) {
        chip.addEventListener("click", () => {
          active = chip.dataset.filter;
          for (const other of chips) other.setAttribute("aria-pressed", other === chip ? "true" : "false");
          apply();
        });
      }

      input.addEventListener("input", apply);
    </script>
  </body>
</html>
```
