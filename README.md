# Shuffle UI

HTML and CSS playlist cards for teaching permutations. Labels stay visible when cards move. Open index.html locally for an offline demo. No JavaScript or build step is required.

Link shuffle.css and place cards in a .shuffle-row. Use --size for the edge length and --tone for the artist color.

```html
<link rel="stylesheet" href="shuffle.css">
<div class="shuffle-row" style="--size:140px">
  <figure class="shuffle-card" style="--tone:#24e279">
    <img class="figure-img" src="cover.jpg" alt="Your album title">
    <figcaption class="figure-caption">A1</figcaption>
  </figure>
</div>
```

Supply your own cover.jpg. The demo uses original inline SVG records. Album artwork is excluded.

MIT license. Figure styles adapted from [Bootstrap 5.3.3](https://github.com/twbs/bootstrap/blob/v5.3.3/scss/_images.scss). See LICENSE.
