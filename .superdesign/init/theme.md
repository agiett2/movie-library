# Theme tokens

No Tailwind config. No CSS variables. Bootstrap 5.2.3 utility classes plus the values below.

## Compact token summary

Colors
- Page background: `#000000` (`body`)
- Brand / links / buttons / hero title: `#E50914` (also written `#e50914`)
- Body text, captions, section titles: `#ffffff`
- Nav after scroll: `#000000`
- Nav at top: transparent (no background until scroll)

Typography
- Family: `'Ubuntu', sans-serif` (Google font, weight 500 only)
- Hero title: 30px, bold, `#E50914`
- Section labels: Bootstrap `h5`, white
- Detail title: `h1`, white, bold
- Cast name: `h3`, white

Spacing and shape
- Poster row gap: padding `0 1.2vw` (desktop `0 .2vw` from 750px)
- Poster radius: `10px`
- Poster hover: `transform: scale(1.09)` over `450ms`
- Hero height: `60vh`, image `object-fit: cover`
- Large poster max-height: `500px`
- Page content uses Bootstrap spacing (`mt-3`, `p-4`, `p-5`, `mt-5`)

Breakpoints
- Bootstrap `lg` navbar collapse
- Custom poster padding breakpoint: `750px`
- Hero caption hidden below `md` (`d-none d-md-block`)

Shadows
- None defined

## Raw global styles — `src/styles.scss`

```scss
*{
    margin: 0;
    padding: 0;
}

body{
    font-family: 'Ubuntu', sans-serif;
    background-color: #000000;
    overflow-x: hidden;
}
```

## Raw nav styles — `src/app/app.component.scss`

```scss
.navbar .navbar-brand
{
    color: #E50914;
    font-weight: bold;
}

.navbar-nav .nav-item .nav-link
{
    color: #E50914;
}
```

## Raw home styles — `src/app/components/home/home.component.scss`

```scss
.carousel-inner {
    height: 60vh;
}

.carousel-inner .carousel-item img {
    height: 60vh;
    object-fit: cover;
}

.carousel-caption h2 {
    color: #E50914;
    font-weight: bold;
    font-size: 30px;
}

.carousel-caption p {
    color: #ffffff;
}

.rowposter {
    display: flex;
    overflow-y: hidden;
    overflow-x: scroll;
}

.rowimg {
    box-sizing: border-box;
    display: inline-block;
    padding: 0px 1.2vw;
    position: relative;
    vertical-align: top;
    white-space: normal;
    z-index: 1;
    width: 500px;
    object-fit: contain;
    width: 100%;
    box-sizing: content-box;
    transition: transform 450ms;
    border-radius: 10px;
    @media screen and (min-width: 750px) {
        padding: 0 .2vw;
      }
}

.rowimg:hover {
    transform: scale(1.09);
    border-radius: 10px;
    cursor: pointer;
}

.largeposter {
    max-height: 500px;
}

.rowposter::-webkit-scrollbar {
    display: none;
}
```

## Raw search styles — `src/app/components/search/search.component.scss`

```scss
button {
  background-color: #e50914;
  color: #ffffff;
}

button:hover {
  background-color: #e50914;
  color: #ffffff;
}

img {
  width: 100%;
  cursor: pointer;
}

h5 {
  color: #ffffff;
}

.results {
  display: flex;
  flex-direction: column;
}

.title {
  height: 3rem;
}
```

## Raw details styles — `src/app/components/movie-details/movie-details.component.scss`

```scss
img{
    width: 100%;
    height: auto;
}

h1
{
    color: #ffffff;
    font-weight: bold;
}

p{
    color: #ffffff;
}

a{
    background-color: #E50914;
    color: #ffffff;
    text-decoration: none;
}

a:hover{
    background-color: #E50914;
    color: #ffffff;
    border: 2px solid #ffffff;
}
```
