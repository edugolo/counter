# counter

A single static page: the current local time of the visitor's browser in large white
digits on black, formatted `HH:mm:ss`, updating every second.

- One file (`index.html`), no external requests, no fonts to download.
- The clock ticks just after each wall-clock second boundary and recomputes from `Date`
  every time, so a throttled background tab never builds up drift.
- The digits are sized to fill the viewport (measured once on load and on resize), with
  tabular figures so nothing shifts while counting.

Served with GitHub Pages: https://edugolo.github.io/counter/
