# Add heading anchors and rename ids with a rule sheet

Use this when you publish documents and each heading needs a stable id and a link to it.

## Install

```sql
INSTALL markdown FROM community;
LOAD markdown;
INSTALL duck_block_utils FROM community;
LOAD duck_block_utils;
INSTALL dmb FROM community;
LOAD dmb;
```

## Make the input

```bash
printf '# Field guide\n\nDucks are birds.\n\n## Comments\n\nFirst.\n\n## Comments\n\nSecond.\n' > guide.md
cat > anchors.dcs <<'EOF'
h2 { -dcs-id: "sec-" slug(text()); }
h2::after { content: " [¶](#" attr(id) ")"; -dcs-content-as: markdown; }
EOF
```

## Query

```sql
CREATE TABLE d AS
SELECT list(b ORDER BY element_order) AS doc FROM read_markdown_blocks('guide.md') b;

CREATE TABLE sheet AS SELECT content AS s FROM read_text('anchors.dcs');

.mode list
.headers off
SELECT duck_blocks_to_md(dcs_apply(doc, (SELECT s FROM sheet))) FROM d;

.mode box
.headers on
SELECT u.attributes['id'] AS id, u.content
FROM (SELECT unnest(dcs_apply(doc, (SELECT s FROM sheet))) AS u FROM d)
WHERE u.element_type = 'heading';
```

## Output

```text
# Field guide

Ducks are birds.

## Comments [¶](#sec-comments) {#sec-comments}

First.

## Comments [¶](#sec-comments-1) {#sec-comments-1}

Second.


┌────────────────┬─────────────┐
│       id       │   content   │
├────────────────┼─────────────┤
│ field-guide    │ Field guide │
│ sec-comments   │ Comments    │
│ sec-comments-1 │ Comments    │
└────────────────┴─────────────┘
```

## Notes and limits

- `"sec-" slug(text())` replaces the id that the reader set. Repeats get `-1`, `-2`.
- Keep the prefix. On this input, `auto` and a plain `slug(text())` left both `Comments` headings with the id `comments`, because the Markdown reader had already set it.
- `::after` with `-dcs-content-as: markdown` adds the link as a Markdown row. `duck_blocks_to_md` writes it out.
- Change `h2` to `heading` to do the same for every heading level (not tested on this page).

Combines with: [Remove the menus and footer from a web page](remove-page-chrome-from-html.md), to clean the page first.

Tested on DuckDB 2.0.1, dmb 0.1.0 (markdown 1.11.0 reads and writes the file).
