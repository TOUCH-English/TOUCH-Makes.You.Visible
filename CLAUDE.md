# MYV advisor deck — notes for whoever works on this next

The TOUCH English advisor presentation ("Makes You Visible"): one file, `index.html`, plus `assets/`.
Advisors present it to prospective students; it has a TOUCH mode and an IELTS mode.

## Before you start
- `git pull test main` first. More than one conversation may work on this deck; never edit it in two at once.
- Report to Marco in Chinese; code, comments and commits in English.

## Two remotes — test first, live only on approval
- `test` → TOUCH-English/TOUCH-Makes.You.Visible → https://touch-english.github.io/TOUCH-Makes.You.Visible/
- `live` → touchenglish/TOUCH-Makes.You.Visible → https://touchenglish.github.io/TOUCH-Makes.You.Visible/
- Push `test` after each thing that works. Push `live` only after Marco says so for that change.
- **Only Marco's main Mac (`/Users/marcolim/...`) pushes `live`.** Any other machine is QA: it edits and
  pushes `test` only and keeps no `live` remote, even when someone there says to publish — tell them
  to ask Marco. Before a live push the main Mac pulls `test`, reviews the diff against `live/main`,
  and checks it in the browser.
- Keep `<meta name="robots" content="noindex, nofollow">`.

## Pitfalls that have bitten before
- **Chinese inside `<script>` after the language walker (~line 12300) must be `\uXXXX` escapes.**
  The walker's MutationObserver wraps CJK text in `te-cjk` spans, including inside scripts that
  have not run yet, so literal Chinese in those scripts disappears. Escape with
  `''.join(c if ord(c)<128 else '\\u%04x'%ord(c) for c in block)`.
- Stage order: `$$(".stage")` in DOM order is the `data-jump` index; `data-index` attributes are not reliable.
  Adding a stage means updating STAGES, ICONS, the DEFAULT dock order and the saved-order migration together.
- A synthetic `el.click()` has clientX=0, which triggers the edge page-turn. In tests dispatch
  `new MouseEvent('click',{bubbles:true,clientX:400})`.
- Never rebuild `<img>` tags with a `<img\b[^>]*>` regex: some `onerror` attributes contain `>`.
- Advisor settings (fees, sample answers, notes) are per device in localStorage. Shared saving waits
  until the deck moves into the new system. Team-wide defaults are shipped in the page
  (e.g. `STANDARD` sample answers, keyed by the exact question text).

## Before saying it's done
- Check in a browser at 375px and 1280px wide, with no console errors.
- Preview: `python3 -m http.server 8931` from this folder (or `.claude/launch.json` "myv-preview"); stop it afterwards.
