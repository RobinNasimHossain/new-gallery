# new-gallery

Responsive CSS Grid image gallery.

## Styling

Styles are authored in [Sass](https://sass-lang.com/) and compiled to
`style.css`, which is the file referenced by `index.html`. The source files
live in `styles/` and are organised as small, single-purpose partials:

```
styles/
├── _variables.scss   # Design tokens (grid, breakpoints, spans)
├── _base.scss        # Element-level resets / defaults
├── _gallery.scss     # Grid container + tile layout modifiers
├── _responsive.scss  # Breakpoint overrides
└── main.scss         # Entry point – @use's every partial
```

### Build

```bash
npm install
npm run build:css   # one-off compile to style.css
npm run watch:css   # rebuild on change while developing
```

The generated `style.css` is committed so the site can be opened directly in a
browser without a build step — just open `index.html`.
