# What works

One line per thing that works today. Keep the details that matter — the detail is
what gets silently "improved" in a rewrite.

After every change, read this list and check each line still holds. That is the
whole test suite for a small project.

<!-- Replace the examples below with your own. -->

- Navigation menu, collapses on mobile
- Search box, filters as you type
- Column filters, combine with AND
- Table sorting, click a header, second click reverses
- Export to CSV, exports the filtered rows only, not all of them
- Settings persist between visits

## Deliberate decisions

Things that look odd on purpose. Write down why, so nobody "fixes" them.

- Dates are parsed by hand rather than with a library: the library broke in Safari
- The toolbar is not a flex container: the old layout is needed for printing
