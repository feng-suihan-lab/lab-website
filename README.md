# Feng Lab Website

This is a self-contained HugoBlox-derived site. The theme and integrations are
stored locally, so the build does not use Hugo Modules, Go, or the discontinued
Hugo Extended edition.

## Run locally

Install Hugo 0.171.0 or newer, then run:

```powershell
hugo server --disableFastRender
```

The site's custom styles live in `assets/css/custom.css`. The former theme Sass
source has been precompiled to `assets/css/wowchemy.css`, so no Sass/SCSS
transpiler is needed.

## Build

```powershell
hugo --minify
```
