# take five!

Минималистичный сайт студии take five! на Astro + Tailwind CSS v4 (статика, готов к Cloudflare Pages).

## Шрифты

- **Onest** — основной шрифт (заголовки, навигация, текст), кириллица из Google Fonts.
- **Cormorant Garamond** — акцидентный serif для крупных названий на обложках проектов.

Оба подключены в `src/layouts/Base.astro`, токены — в `src/styles/global.css`.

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

## Локально

```bash
npm install
npm run dev
npm run build
```

## Cloudflare Pages

1. Залейте репозиторий в GitHub/GitLab.
2. Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Настройки: **Framework preset** `Astro`, **Build command** `npm run build`, **Build output directory** `dist`, переменная `NODE_VERSION=22`.
4. **Save and Deploy**.

Или через Wrangler:

```bash
npm run build
npx wrangler pages deploy dist --project-name take-five-site
```

Перед запуском замените контакты (`hello@takefive.dev`, `t.me/takefive`) и проекты в `src/data/projects.ts`.
