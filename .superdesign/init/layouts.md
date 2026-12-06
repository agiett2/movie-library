# Layouts

The app shell is `AppComponent`. It renders a fixed Bootstrap navbar and a `router-outlet`. There is no sidebar, footer, or breadcrumb.

## App shell / top nav

- Path: `src/app/app.component.html`
- Description: Fixed top navbar. Brand text "Movie Library" in Netflix red, links Home and Search, both also red. Background starts transparent and becomes `#000000` after scroll (`navbg` binding).

```html
<!-- navbar start  -->
<nav class="navbar navbar-expand-lg fixed-top" [ngStyle]="navbg">
  <div class="container-fluid">
    <a class="navbar-brand" routerLink="">Movie Library</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNav">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item">
          <a class="nav-link active" aria-current="page" routerLink="">Home</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" routerLink="search">Search</a>
        </li>
      </ul>
    </div>
  </div>
</nav>
<!-- navbar end  -->

<router-outlet></router-outlet>
```

- Path: `src/app/app.component.scss`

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

- Path: `src/app/app.component.ts` (scroll behavior that paints the nav black)

```ts
export class AppComponent {
  title = 'movie library';
  navbg:any;
  @HostListener('document:scroll') scrollover(){
    if(document.body.scrollTop > 0 || document.documentElement.scrollTop > 0)
    {
      this.navbg = {
        'background-color':'#000000'
      }
    }else
    {
        this.navbg = {}
    }
  }
}
```

## Document shell

- Path: `src/index.html`
- Description: Loads Bootstrap 5.2.3 CSS/JS and the Ubuntu Google font. Title "Movie Library - watch movies". Body contains only `<app-root>`.

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Ubuntu:wght@500&display=swap" rel="stylesheet">
```
