# Resume (`public/resume.html`)

The resume is a public page served at `/resume`. Its print target is exactly one US Letter page.

## Content

- Write **plain** bullets: one concrete claim each, in the words a person would use. Every claim must match work the user actually did. When a claim can't be traced to their work, ask them rather than writing it.
- Describe the role and the outcome only. Airbnb-internal tool names, data sources, methods and internal numbers stay off the page.
- Suggest new content (bullets, sections, skill pills) to the user before adding it. A skill pill needs evidence of the user's own work, not just a technology their team's systems use.

## Print layout

- After any change, render the page to PDF and confirm it is one page. Run this from the repo root. `--user-data-dir` keeps headless Chrome from hanging when the user's Chrome is open, and `timeout` stops it if it stalls anyway:

  ```bash
  S=$(mktemp -d); timeout 60 "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --no-pdf-header-footer --user-data-dir="$S/chrome" --print-to-pdf="$S/resume.pdf" "file://$PWD/public/resume.html"; python3 -c "import re,sys;print(len(re.findall(rb'/Type\s*/Page[^s]',open(sys.argv[1],'rb').read())))" "$S/resume.pdf"
  ```

  Look at the rendered page too (for example `sips -s format png` on the PDF), not just the count.
- The page fills the sheet. The print `.page` height and `:root` font size are tuned for this, and the comments beside them in `@media print` explain how. When content grows or shrinks, retune the font size as its comment says. When the `@page` margins change, recompute the height.
- When the page overflows, win the space back by tightening wording so wrapped lines fit on one, before cutting content. Ask the user before removing anything.
- Keep a bullet's last line longer than a single word.
