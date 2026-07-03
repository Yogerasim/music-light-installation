# Music Light Installation

Одностраничный сайт-описание световой инсталляции из 8 светильников, реагирующих на музыку.

## Состав

- `index.html` — основной сайт
- Встроенные CSS-стили
- Адаптивная верстка для телефона и десктопа

## Как запустить локально

Просто открой `index.html` в браузере.

## Как залить на GitHub Pages

```bash
git init
git add .
git commit -m "Initial installation website"
gh repo create music-light-installation --public --source=. --remote=origin --push
gh repo edit --enable-pages
gh api repos/Yogerasim/music-light-installation/pages -X POST -f source[branch]=main -f source[path]=/
```

После публикации сайт будет доступен по адресу:

```text
https://yogerasim.github.io/music-light-installation/
```
