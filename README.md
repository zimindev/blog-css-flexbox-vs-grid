# Flexbox vs Grid: Which One to Choose? ⚖️

![Flexbox vs Grid: Which One to Choose?](cover.png)

> The real difference between Flexbox and Grid, the same cards built both ways, and a short rule for choosing quickly.

📖 Read on the blog: [blog.zimin.dev/flexbox-vs-grid-which-one-to-choose](https://blog.zimin.dev/flexbox-vs-grid-which-one-to-choose/)

▶️ Live demo: [zimindev.github.io/blog-css-flexbox-vs-grid](https://zimindev.github.io/blog-css-flexbox-vs-grid/)

Hi, friends! "Is Grid better than Flexbox?" No, they solve different problems, and on most pages they work together.

## The main difference

- **Flexbox** works in one direction: a row *or* a column. The size comes from the content.
- **Grid** works in two: rows *and* columns. First you draw the grid, then put the content in it.

## The same cards, two results

```html
<h3>Flexbox</h3>
<div class="flex">
  <div>One</div><div>Two</div><div>Three</div><div>Four</div><div>Five</div>
</div>

<h3>Grid</h3>
<div class="grid">
  <div>One</div><div>Two</div><div>Three</div><div>Four</div><div>Five</div>
</div>
```

```css
.flex {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.flex > div { flex: 1 1 180px; }

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 12px;
}
```

When the items do not fill the last row, Flexbox stretches them, because every row is independent. In Grid they stay in their columns. For a catalogue Grid is usually what you want, for tags or buttons choose Flexbox.

## Choose Flexbox for

- a menu, a toolbar, a row of buttons;
- an icon next to text;
- centring one element;
- tags of different width.

## Choose Grid for

- the layout of the whole page;
- a catalogue or a gallery with even columns;
- blocks that overlap;
- forms with aligned labels and fields.

## Together

Grid lays out the cards, and Flexbox arranges the inside of each card:

```css
.catalogue {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 24px;
}

.catalogue .card {
  display: flex;
  flex-direction: column;
}

.catalogue .card .button { margin-top: auto; }
```

## A quick rule

Ask yourself: should the items line up both in rows **and** in columns? If yes, take Grid. If no, take Flexbox.

Cheat sheets: [Flexbox](https://blog.zimin.dev/flexbox-cheat-sheet-all-properties-with-examples/) and [Grid](https://blog.zimin.dev/css-grid-cheat-sheet-all-properties-with-examples/).

## Code examples

The demo is in `index.html` and `style.css`. All snippets from the article as separate files:

- [01-the-same-cards-two-results.html](examples/01-the-same-cards-two-results.html)
- [02-the-same-cards-two-results.css](examples/02-the-same-cards-two-results.css)
- [03-together.css](examples/03-together.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
