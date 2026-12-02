# jiahao-0909.github.io

Personal homepage of Jiahao Hu (胡珈豪), served by GitHub Pages at https://jiahao-0909.github.io.

Plain HTML/CSS/JS with no build step.

- `index.html` — all page content (edit text here)
- `assets/css/style.css` — styles (light/dark colors are the variables at the top)
- `assets/js/main.js` — theme toggle and nav highlighting
- `assets/notes/`, `assets/teaching/` — PDFs linked from the page

## Preview locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Publish

```sh
git add -A && git commit -m "Update homepage" && git push
```

GitHub Pages redeploys automatically within a minute or two.

## Add a photo

Save it as `assets/img/photo.jpg` (square, ~400×400) and, in `index.html`, replace
`<span>JH</span>` inside `.avatar` with `<img src="assets/img/photo.jpg" alt="">`.
