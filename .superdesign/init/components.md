# Shared UI primitives

Framework: Angular 14. No component library (no Angular Material, no Tailwind, no shared `ui/` folder). Visual primitives come from Bootstrap 5.2.3 loaded by CDN in `src/index.html` plus a few local class rules.

There is no reusable Button, Card, Input, or Dialog component. The only repeated visual unit is the horizontal poster row on the home page (see `layouts.md` and the home page in `pages.md`).

## Poster row (inline, not a component)

Used eight times on the home page. Markup pattern:

```html
<div class="row mt-4">
  <h5 class="text-white">Trending Movies</h5>
  <div class="rowposter mt-3 p-2">
    <ng-container *ngFor="let t of trendingMovieResult">
      <img src="https://image.tmdb.org/t/p/original/{{ t.poster_path }}" class="rowimg largeposter" alt="..."
        [routerLink]="['/movie',t.id]">
    </ng-container>
  </div>
</div>
```

Poster row styles from `src/app/components/home/home.component.scss`:

```scss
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

## Search button (page-local)

`src/app/components/search/search.component.html` uses a Bootstrap `button.btn.btn-md` with no button component. Styles:

```scss
button {
  background-color: #e50914;
  color: #ffffff;
}
button:hover {
  background-color: #e50914;
  color: #ffffff;
}
```

## Trailer link (page-local)

`src/app/components/movie-details/movie-details.component.html` uses `<a class="btn btn-md">watch trailer</a>`. Styles:

```scss
a {
    background-color: #E50914;
    color: #ffffff;
    text-decoration: none;
}
a:hover {
    background-color: #E50914;
    color: #ffffff;
    border: 2px solid #ffffff;
}
```
