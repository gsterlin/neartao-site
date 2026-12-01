# CLAUDE.md

Hugo site for https://neartao.com (theme PaperMod). Pushing to `origin` publishes the site, so
push only when the owner asks.

## Sample pack pages
- `content/licenses/<release-id>/index.md` is **generated** by the sibling repo
  `~/repos/git/nt-sample-tags`: `nts release license-page releases/<id>.yaml --strict --out ...`.
  Never edit it here; change `licenses/*.txt` or the release YAML there and regenerate. The
  text must stay identical to the LICENSE.txt shipped in each zip, and the URL must not change,
  because shipped zips link to it.
- `content/packs/<release-id>/index.md` is hand-written: where to get each pack. Shipped zips
  link to it too (`links.products`), so keep the URL stable.
