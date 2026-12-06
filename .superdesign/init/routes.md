# Routes

Config-based Angular routing. Full router: `src/app/app-routing.module.ts`.

```ts
const routes: Routes = [
  {path:'',component:HomeComponent},
  {path:'search',component:SearchComponent},
  {path:'movie/:id',component:MovieDetailsComponent}
];
```

Layout for every route: `AppComponent` navbar + `router-outlet`.

| URL | Component | What it renders |
| --- | --- | --- |
| `/` | `src/app/components/home/home.component.ts` | Full-bleed backdrop carousel (60vh) with red title and white overview, then horizontal scrolling poster rows: Trending, Action, adventure, Animation, Comedy, Documentary, Science-Fiction, Thriller. Posters link to `/movie/:id`. |
| `/search` | `src/app/components/search/search.component.ts` | Top search form (text input + red Search button). Results are a Bootstrap grid of titles and posters that link to `/movie/:id`. |
| `/movie/:id` | `src/app/components/movie-details/movie-details.component.ts` | Left poster, right title, overview, red "watch trailer" button, then a "Top Cast" grid of headshots, names, and characters. |

No other routes. No 404 page.
