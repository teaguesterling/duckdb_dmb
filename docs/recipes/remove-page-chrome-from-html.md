# Remove the menus and footer from a web page before you read it

Use this when you want the article text of an HTML page, without its navigation, share links and footer.

## Install

```sql
INSTALL webbed FROM community;
LOAD webbed;
INSTALL markdown FROM community;
LOAD markdown;
INSTALL dmb FROM community;
LOAD dmb;
```

## Make the input

```bash
cat > page.html <<'EOF'
<!DOCTYPE html>
<html><head><title>Field guide</title></head><body>
<nav><ul><li><a href="/">Home</a></li><li><a href="/birds">Birds</a></li></ul></nav>
<main><h1>Field guide</h1><p>Ducks are birds that live near water.</p><h2>Comments</h2><p>Nice guide.</p></main>
<p><a href="/share">Share</a></p>
<footer><p>Copyright 2026</p></footer>
</body></html>
EOF
```

## Query

```sql
CREATE TABLE d AS
SELECT list(b ORDER BY element_order) AS doc FROM read_html_blocks('page.html') b;

CREATE TABLE sheet AS SELECT ':chrome, :meta { display: none; } :main { display: contents; }' AS s;

SELECT e.element_order, e.selector, e.after
FROM (SELECT unnest(dcs_explain(doc, (SELECT s FROM sheet))) AS e FROM d)
ORDER BY e.element_order;

.mode list
.headers off
SELECT duck_blocks_to_md(dcs_apply(doc, (SELECT s FROM sheet))) FROM d;
```

## Output

```text
┌───────────────┬──────────┬───────────┐
│ element_order │ selector │   after   │
├───────────────┼──────────┼───────────┤
│ 0             │ :chrome  │ NULL      │
│ 6             │ :main    │ unwrapped │
│ 11            │ :chrome  │ NULL      │
│ 13            │ :chrome  │ NULL      │
│ 15            │ :meta    │ NULL      │
└───────────────┴──────────┴───────────┘
# Field guide

Ducks are birds that live near water.

## Comments

Nice guide.
```

## Notes and limits

- `:chrome` matches the `nav` and `footer` parts, and a paragraph that holds only a link.
- `:meta` matches the page title and other metadata. `:main { display: contents; }` removes the `main` wrapper and keeps its content.
- `dcs_explain` lists what each rule did. A row whose `after` is `NULL` was removed.
- A page without `nav`, `main` or `footer` tags keeps more of its menus. Add your own selector, for example `h2:contains("Comments") { -dcs-prune: section; }` (not tested on this page).
- `duck_blocks_to_md` comes from the `markdown` extension.

Combines with: `webbed`, which reads the HTML. Its `read_html_blocks` also reads a URL with `httpfs` (not tested here).

Tested on DuckDB 2.0.1, dmb 0.1.0 (webbed 2.18.0 reads the page).
