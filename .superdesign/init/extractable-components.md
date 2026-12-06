# Extractable components

## NavBar
- Source: `src/app/app.component.html`
- Styles: `src/app/app.component.scss`
- Category: layout
- Description: Fixed top bar with the "Movie Library" wordmark and Home / Search links.
- Extractable props: activeItem (string, default: "home"), solid (boolean, default: false — true paints the bar `#000000`)
- Hardcoded: brand text "Movie Library", link labels "Home" and "Search", brand and link color `#E50914`, Bootstrap navbar classes

## PosterRow
- Source: inline in `src/app/components/home/home.component.html` (repeated per genre)
- Styles: `src/app/components/home/home.component.scss` (`.rowposter`, `.rowimg`, `.largeposter`)
- Category: basic
- Description: Horizontal scroll of tall posters under a white section title.
- Extractable props: title (string), posters (array of image urls)
- Hardcoded: white `h5`, hidden scrollbar, 10px radius, hover scale 1.09

No Footer, Sidebar, Header besides NavBar, or shared Button component.
