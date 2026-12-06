# Movie Library — Netflix browse system

Style source: public Netflix tokens extracted from https://www.netflix.com (brand.json). The crawl did not return a portable design.md or logo file. Apply these tokens to Movie Library's three screens. Keep the product name "Movie Library". Do not draw the Netflix N or the word Netflix.

## Product

A dark streaming browser. Home is a billboard plus horizontal title rows. Search is a poster grid. A title page is a backdrop with play, trailer, and cast. Data is movies (posters and backdrops), not a signup marketing page.

## Color

- Page background: `#000000`
- Primary / wordmark / play-adjacent red: `#e50914`
- Red button hover: `#c11119`
- Red button pressed: `#99161d`
- Text and icons: `#ffffff`
- Muted text: `#d2d2d2` on the billboard, `#b3b3b3` for metadata
- Input and elevated surface: `#161616`
- Input border: `#808080`
- Secondary button surface: `rgba(109, 109, 110, 0.7)`
- Secondary button hover: `rgba(109, 109, 110, 0.4)`
- Nav solid: `#000000`
- Error: `#eb3942`
- Do not use blue, green, purple, or serif display colors

## Type

- Family: "Netflix Sans", "Helvetica Neue", "Segoe UI", Roboto, Ubuntu, sans-serif
- Weights: 400 body, 500 nav and buttons, 700 titles
- Billboard title: 3vw to 4vw, weight 700, white, tight line height
- Row title: 1.4vw, weight 700, white
- Body / overview: 1.1vw to 16px, weight 400, white, max about 3 lines on the billboard
- Nav links: 14px, weight 500

## Layout

- Fixed top nav, 68px, black-to-transparent gradient over the billboard. Solid `#000000` after scroll.
- Left: "Movie Library" in `#e50914`, weight 700, about 1.6rem, letter-spacing slight. Not an icon, not initials.
- Right: Home and Search as white text links. Active link is white and slightly bolder. Inactive is `#e5e5e5`.
- Page side inset: 4vw.
- Billboard: about 80vh, full-bleed backdrop, left-aligned title and overview, bottom gradient `linear-gradient(to top, #000000, transparent)`.
- Buttons on the billboard: Play is white with black text and a play glyph. More Info / trailer is the translucent gray secondary button with white text. Radius 4px. Height about 40px. No red filled button on the billboard.
- Rows: horizontal flex, gap about 0.5vw, overflow-x auto, scrollbar hidden. Posters are portrait, radius 4px, object-fit cover. Hover scales to 1.08 and lifts with a soft shadow. Row title sits just above the row.
- Search: dark field `#161616`, white text, gray border, red Search button using the red button tokens.
- Title page: large backdrop with a left-to-right black gradient, poster optional, white title, one-line metadata, overview, white Play and gray trailer buttons, then "Top Cast" as a horizontal row of circular headshots with the name under each.
- No footer, no sidebar, no card chrome, no rounded marketing panels.

## Motion

- Poster hover: transform 300ms ease.
- Row scroll is horizontal only.
- Nav background fades to solid black.
