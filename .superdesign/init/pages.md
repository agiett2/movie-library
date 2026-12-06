# Page dependency trees

Angular components. Templates and styles are sibling files, not TypeScript imports. Service imports are data-only and omitted from the visual tree.

## / (Home)
Entry: `src/app/components/home/home.component.ts`
Render branch: the full template (no responsive fork; caption hides under `md` via Bootstrap classes).
Dependencies:
- `src/app/components/home/home.component.html`
- `src/app/components/home/home.component.scss`
- `src/app/app.component.html` (shell navbar, always present)
  - `src/app/app.component.scss`
  - `src/app/app.component.ts` (scroll background only)
- `src/styles.scss`
- `src/index.html` (Bootstrap 5.2.3 + Ubuntu font)

## /search (Search)
Entry: `src/app/components/search/search.component.ts`
Render branch: full template. Empty until submit, then a poster grid filtered to items with `backdrop_path`.
Dependencies:
- `src/app/components/search/search.component.html`
- `src/app/components/search/search.component.scss`
- `src/app/app.component.html`
  - `src/app/app.component.scss`
  - `src/app/app.component.ts`
- `src/styles.scss`
- `src/index.html`

## /movie/:id (Movie details)
Entry: `src/app/components/movie-details/movie-details.component.ts`
Render branch: full template. Poster column only if `poster_path` is set. Cast headshot only if `profile_path` is set.
Dependencies:
- `src/app/components/movie-details/movie-details.component.html`
- `src/app/components/movie-details/movie-details.component.scss`
- `src/app/app.component.html`
  - `src/app/app.component.scss`
  - `src/app/app.component.ts`
- `src/styles.scss`
- `src/index.html`
