# take five!

сайт студии на astro 

## Логотип

- `public/logo.svg` — оригинальный логотип, как прислали
- `public/logo-dark.svg` — вариант для тёмной темы (светлый текст)
- `public/mark.svg` / `public/favicon.svg` — отдельный знак (ладошка) из исходного логотипа
- `public/wordmark.svg` — отдельная текстовая часть

## Структура

- `src/pages/index.astro` — главная
- `src/pages/work/index.astro` — портфолио
- `src/pages/work/[slug].astro` — страницы проектов
- `src/data/projects.ts` — данные проектов
- `src/layouts/Base.astro` — общий layout и тема
- `src/styles/global.css` — токены и базовые стили

## Запуск: Локально

```bash
npm install
npm run dev
npm run build
```

## Деплой: Cloudflare Pages

1. Залейте репозиторий в GitHub/GitLab.
2. Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Настройки: **Framework preset** `Astro`, **Build command** `npm run build`, **Build output directory** `dist`, переменная `NODE_VERSION=22`.
4. **Save and Deploy**.

Или через Wrangler:

```bash
npm run build
npx wrangler pages deploy dist --project-name take-five-site
```

