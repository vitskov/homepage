# Style guide

The sticky sidebar holds the portrait, name, affiliation and navigation. Mark the current page with `class="current"`. On phones the sidebar becomes a compact header with wrapping navigation. Use the palette in `style.css`, including the dark content and sidebar backgrounds and teal accents. Body text uses Lato with system fallbacks. Publication buttons use Lato too, with small bold labels on a soft teal tint. Keep formatting in the stylesheet.

## Publications list links

Copy this row into the appropriate `<table class="pubs">`, newest first. Replace the example URLs and citation. The first `lk-row` always reserves three equal button columns in this order.

1. **link** opens the publisher's article page via its DOI, or the abstract page for a preprint.
2. **pdf** opens the published PDF, normally a copy in `papers/`. Omit this anchor if unavailable.
3. **ask AI** points to the paper's question page. Keep the class, capitalization and title exactly as shown. Omit this anchor for papers without a question page.

Never append inline text links or put **ask AI** on a separate line. Leave missing columns empty without placeholder elements. Keep extras such as **supp** on the next line under **pdf** using `under-pdf`. Delete the supplement line when unused.

```html
    <tr>
      <td class="lk">
        <span class="lk-row"><a href="https://doi.org/10.xxxx/your-doi">link</a><a href="papers/your-file.pdf">pdf</a><a class="ask-paper" href="ask/your-paper-id/" title="Ask an AI assistant questions about this paper">ask AI</a></span>
        <span class="lk-row"><a class="under-pdf" href="papers/your-supplement.pdf">supp</a></span>
      </td>
      <td class="ref">
        A. Author, B. Author.
        <em>Title of the paper.</em>
        Journal Name, 12(3):100-120, 2027.
      </td>
    </tr>
```

Keep each button line aligned with one line of the citation on desktop. At 36rem and narrower, the buttons stay together above the full-width citation with taller tap targets. The **link** and **pdf** buttons in the Ask page header share the same size, tint, border, rounded corners, hover and keyboard focus styles. The button width, height and gap are set once by `--btn-w`, `--btn-h` and `--btn-gap` in `style.css`. Check both pages at desktop and phone widths after changing these rules.
