# Review

**What I tested:** the same data through chat, a coded dashboard and file organisation, with every page opened in a browser.

**What worked**
- The Chart.js dashboard rendered both charts (both canvases drew) and carried the "data is invented" note.
- The folder layout and summary.md were sensible.

**What didn't**
- The inline-SVG chart has five bars that are all the same width, so it doesn't show the salaries at all.
- Both pages contain doubled `{{ }}` braces in the CSS, so some styles are ignored.
- The dashboard uses an old Chart.js option (`yAxes`), which logs an error in the browser.
- The cheat sheet is generic and doesn't refer back to what we actually did.

**Verdict:** partial. Opening the output in a browser was the most useful step: the SVG chart looked fine as code but was wrong.
