# SK-Classic — Furniture Factory Website

**Production:** [mebel-sk-classic.ru](https://mebel-sk-classic.ru)  
**Location:** Pushkino, Moscow Region  
**Project type:** corporate website + furniture catalog + admin panel

Corporate website of the "SK-Classic" furniture factory: collection showcase, an online catalog with product cards, favorites and a quote cart, contact forms, and a full-featured PHP admin panel for managing content without touching code.

---

## Tech Stack

| Layer | Stack |
|------|------|
| **Frontend** | HTML5, CSS3, Vanilla JavaScript (no React/Vue) |
| **Fonts** | Google Fonts — Cormorant, Inter (`display=swap`) |
| **Backend** | PHP 8+, PDO, MySQL |
| **Images** | WebP, Sharp (Node.js), PHP GD/Imagick (`ImageConverter`) |
| **Build & SEO** | Node.js scripts (`scripts/`) |
| **Analytics** | Yandex.Metrica |
| **Hosting** | Apache, `.htaccess` (HTTPS, caching, routing) |

> The PHP part (admin panel, API, mail) runs on hosting with MySQL. Static HTML/CSS/JS can be viewed locally; the catalog and slider are loaded via the API or the fallback `*-data.js` files.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                       Public site                           │
│  index.html · pages/ · layout.js · shop.js · catalog.js     │
└──────────────────────────┬──────────────────────────────────┘
                           │
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
   api/catalog.php   api/slider.php    api/lead.php
         │                 │                 │
         └─────────────────┼─────────────────┘
                           ▼
              ┌────────────────────────┐
              │   admin/ + MySQL       │
              │   ProductRepository    │
              │   SliderRepository     │
              │   CatalogExporter      │
              └───────────┬────────────┘
                          │ publish
                          ▼
              catalog-data.js · slider-data.js
              image-thumbs.js · seo-config.js
```

**How the catalog works:** products are stored in MySQL, and the admin panel publishes JSON/JS snapshots for the frontend. In production, the frontend first reads `api/catalog.php` / `api/slider.php`; if the API is unavailable, it falls back to the static files.

---

## What Was Built

### Catalog and Shop

- Catalog by collection (Living, Hermes, Dante, Chantal Milord, Jamaica, Scarlett, Teseo, Turin, Dionis, and others)
- Product cards with filters: price, width, type, mechanism, new arrivals
- Product page: gallery, specifications, similar models, request form
- **Favorites** and **quote cart** (`localStorage`, `shop.js`)
- Prices in the catalog and on the product card are prefixed with **"from"**
- Note on the cards: *"All furniture is made to order…"*
- "Our New Arrivals" block on the home page — random selection from `isNew`
- Removed the obsolete Baxter category from navigation, SEO, and the catalog

### Admin Panel (`admin/`)

- Product CRUD: photos, gallery, prices, collection, mechanism, SEO fields
- Home page slider management with resizing and export
- Editor for job vacancies and the **privacy policy**
- Conversion of uploaded images to **WebP**
- Publishing the catalog to `catalog-data.js` and the API
- CSRF protection, login rate limiting, configuration in `config.php` (not in git)

### Images and Media

- **Full migration to WebP** — product photos, slider, about, works
- **`img/thumbs-480/`** folder — lightweight previews for catalog cards
- Thumbnail map **`image-thumbs.js`** (`window.CK_IMAGE_THUMBS`)
- **Fallback chains** for the slider and cards: thumb → full → decoded path → `.jpg`
- Beige background (`--color-bg-alt`) instead of white when a photo fails to load
- Slider: loads from the API first, preloads the hero slide, no static HTML slide

### Performance (Core Web Vitals)

- **Critical CSS** inlined on the home page (slider, header, card skeletons)
- Deferred loading of `style.css` and `catalog.css` (`media="print" onload`)
- Synchronous Google Fonts (`display=swap`) — no font-face "flicker"
- "Our New Arrivals" card skeletons — reduced CLS
- `fetchpriority="high"` for the first slide, lazy-loading for the rest
- `shop.css` merged into `style.css` — removed the render-blocking `@import`

### SEO

- Meta tags, Open Graph, Twitter Card on all pages
- `robots.txt`, `sitemap.xml`, custom **404**
- Google Search Console and Yandex.Webmaster verification
- SEO data in `scripts/seo-data.js`, synchronized via `sync-seo-html.js`
- Dynamic SEO for the product card (`seo.js`, `CK_applyProductSeo`)

### Content and UX

- Shared header/footer via `layout.js`
- Request forms sent by email (`api/lead.php`) with a `localStorage` fallback
- Pages: About, contacts, vacancies, fabrics and decor, our interiors
- "Fabrics and Decor" page — text only, no photo catalog

### Infrastructure and Scripts

| Script | Purpose |
|--------|------------|
| `generate-catalog-pages.js` | Generates HTML pages for collections |
| `generate-catalog-thumbs.js` | 480px previews + `image-thumbs.js` |
| `migrate-site-to-webp.js` | Bulk conversion to WebP |
| `sync-seo-html.js` | SEO blocks, critical CSS, async CSS |
| `sync-shop-css.js` | Inlines `shop.css` → `style.css` |
| `build-sitemap.js` | Updates `sitemap.xml` |
| `optimize-slider-images.js` | Responsive slider variants (-640w, -1280w, -1920w) |

---

## Project Structure

```
ckclassic/
├── index.html              # Home: slider, new arrivals, blocks
├── pages/                  # Catalog, product, cart, about, works…
├── api/                    # catalog.php, slider.php, lead.php, privacy.php
├── admin/                  # Admin panel
│   ├── lib/                # Repository, Exporter, ImageConverter…
│   └── config.example.php  # Configuration template (MySQL, site_root)
├── img/
│   ├── photo-mebeli/       # Product photos (WebP)
│   ├── slider/             # Home page slider
│   └── thumbs-480/         # Catalog thumbnails
├── scripts/                # Node.js: SEO, thumbs, migrations
├── sql/schema.sql          # Database schema
│
├── layout.js               # Header, footer, menu, forms
├── shop.js                 # Catalog, cart, favorites, cards
├── catalog.js              # Catalog filters and grid
├── product.js              # Product page
├── index.js                # Home page carousel
├── home-catalog.js         # "Our New Arrivals" block
├── catalog-data.js         # Catalog snapshot (generated)
├── image-thumbs.js         # Thumbnail map (generated)
├── style.css               # Main styles (+ shop)
└── catalog.css             # Catalog styles
```

---

## Deploying to Hosting

After changes in the admin panel or locally:

1. Publish the catalog and slider from the admin panel
2. For new photos: `node scripts/generate-catalog-thumbs.js`
3. Upload to the server:
   - `catalog-data.js`, `image-thumbs.js`, `slider-data.js`
   - `img/thumbs-480/` (when there are new previews)
   - changed HTML, CSS, JS
   - `admin/` and `api/` when the backend changed

---

## Local Development

```bash
# Dependencies for the image-processing scripts
npm install sharp

# Generate catalog thumbnails
node scripts/generate-catalog-thumbs.js

# Sync SEO across all HTML files
node scripts/sync-seo-html.js

# Generate collection pages
node scripts/generate-catalog-pages.js
```

The PHP admin panel requires a local server (OpenServer, XAMPP, `php -S`) and MySQL with `sql/schema.sql` imported.

---

## English summary

**SK-Classic** is a furniture factory website with a PHP/MySQL admin panel, product catalog, favorites, quote cart, lead forms, and homepage slider management. The frontend is vanilla HTML/CSS/JS; images are served as WebP with responsive thumbnails and multi-URL fallbacks. SEO, sitemap, and Core Web Vitals optimizations (critical CSS, deferred stylesheets, CLS skeletons) are built in. Admin publishes catalog snapshots to JS/API for the static frontend.

Author: [Pavel (Drikkii)](https://github.com/Drikkii), full-stack JS/TS developer.

---

## Русская версия (Russian version)

# Ск-классик — сайт мебельной фабрики

**Продакшн:** [mebel-sk-classic.ru](https://mebel-sk-classic.ru)  
**Локация:** Пушкино, Московская область  
**Тип проекта:** корпоративный сайт + каталог мебели + админ-панель

Корпоративный сайт мебельной фабрики «Ск-классик»: презентация коллекций, онлайн-каталог с карточками товаров, избранное и корзина заявок, формы обратной связи и полноценная PHP-админка для управления контентом без правок кода.

---

## Технологии

| Слой | Стек |
|------|------|
| **Фронтенд** | HTML5, CSS3, Vanilla JavaScript (без React/Vue) |
| **Шрифты** | Google Fonts — Cormorant, Inter (`display=swap`) |
| **Бэкенд** | PHP 8+, PDO, MySQL |
| **Изображения** | WebP, Sharp (Node.js), PHP GD/Imagick (`ImageConverter`) |
| **Сборка и SEO** | Node.js-скрипты (`scripts/`) |
| **Аналитика** | Яндекс.Метрика |
| **Хостинг** | Apache, `.htaccess` (HTTPS, кэш, маршрутизация) |

> PHP-часть (админка, API, почта) работает на хостинге с MySQL. Статические HTML/CSS/JS можно просматривать локально; каталог и слайдер подтягиваются через API или fallback-файлы `*-data.js`.

---

## Архитектура

```
┌─────────────────────────────────────────────────────────────┐
│                     Публичный сайт                          │
│  index.html · pages/ · layout.js · shop.js · catalog.js     │
└──────────────────────────┬──────────────────────────────────┘
                           │
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
   api/catalog.php   api/slider.php    api/lead.php
         │                 │                 │
         └─────────────────┼─────────────────┘
                           ▼
              ┌────────────────────────┐
              │   admin/ + MySQL       │
              │   ProductRepository    │
              │   SliderRepository     │
              │   CatalogExporter      │
              └───────────┬────────────┘
                          │ publish
                          ▼
              catalog-data.js · slider-data.js
              image-thumbs.js · seo-config.js
```

**Принцип работы каталога:** товары хранятся в MySQL, админка публикует JSON/JS-снимки для фронтенда. На продакшене фронт сначала читает `api/catalog.php` / `api/slider.php`, при недоступности API — статические fallback-файлы.

---

## Что сделано

### Каталог и магазин

- Каталог по коллекциям (Ливинг, Гермес, Данте, Шантал Милорд, Ямайка, Скарлет, Тесео, Турин, Дионис и др.)
- Карточки товаров с фильтрами: цена, ширина, тип, механизм, новинки
- Страница товара: галерея, характеристики, похожие модели, форма заявки
- **Избранное** и **корзина заявок** (`localStorage`, `shop.js`)
- Цены в каталоге и на карточке товара с префиксом **«от»**
- Примечание на карточках: *«Вся мебель изготавливается под заказ…»*
- Блок «Наши новинки» на главной — случайный выбор из `isNew`
- Удалена устаревшая категория Baxter из навигации, SEO и каталога

### Админ-панель (`admin/`)

- CRUD товаров: фото, галерея, цены, коллекция, механизм, SEO-поля
- Управление слайдером главной страницы с ресайзом и экспортом
- Редактор вакансий и **политики конфиденциальности**
- Конвертация загружаемых изображений в **WebP**
- Публикация каталога в `catalog-data.js` и API
- CSRF-защита, rate limit входа, конфиг в `config.php` (не в git)

### Изображения и медиа

- **Полная миграция на WebP** — фото товаров, слайдер, about, works
- Папка **`img/thumbs-480/`** — лёгкие превью для карточек каталога
- Карта миниатюр **`image-thumbs.js`** (`window.CK_IMAGE_THUMBS`)
- **Цепочки fallback** для слайдера и карточек: thumb → full → decoded path → `.jpg`
- Бежевый фон (`--color-bg-alt`) вместо белого при ошибке загрузки фото
- Слайдер: загрузка из API в первую очередь, preload hero-слайда, без статичного HTML-слайда

### Производительность (Core Web Vitals)

- **Critical CSS** inline на главной (слайдер, шапка, скелетоны карточек)
- Отложенная загрузка `style.css` и `catalog.css` (`media="print" onload`)
- Синхронные Google Fonts (`display=swap`) — без «мигания» начертания
- Скелетоны карточек «Наши новинки» — снижение CLS
- `fetchpriority="high"` для первого слайда, lazy-load для остальных
- Объединение `shop.css` в `style.css` — убран render-blocking `@import`

### SEO

- Мета-теги, Open Graph, Twitter Card на всех страницах
- `robots.txt`, `sitemap.xml`, кастомная **404**
- Верификация Google Search Console и Яндекс.Вебмастер
- SEO-данные в `scripts/seo-data.js`, синхронизация через `sync-seo-html.js`
- Динамический SEO карточки товара (`seo.js`, `CK_applyProductSeo`)

### Контент и UX

- Единый header/footer через `layout.js`
- Формы заявок с отправкой на почту (`api/lead.php`) и fallback в `localStorage`
- Страницы: О компании, контакты, вакансии, ткани и декор, наши интерьеры
- Страница «Ткани и декор» — текстовая, без фото-каталога

### Инфраструктура и скрипты

| Скрипт | Назначение |
|--------|------------|
| `generate-catalog-pages.js` | Генерация HTML-страниц коллекций |
| `generate-catalog-thumbs.js` | Превью 480px + `image-thumbs.js` |
| `migrate-site-to-webp.js` | Массовая конвертация в WebP |
| `sync-seo-html.js` | SEO-блоки, critical CSS, async CSS |
| `sync-shop-css.js` | Inline `shop.css` → `style.css` |
| `build-sitemap.js` | Обновление `sitemap.xml` |
| `optimize-slider-images.js` | Responsive-варианты слайдера (-640w, -1280w, -1920w) |

---

## Структура проекта

```
ckclassic/
├── index.html              # Главная: слайдер, новинки, блоки
├── pages/                  # Каталог, товар, корзина, about, works…
├── api/                    # catalog.php, slider.php, lead.php, privacy.php
├── admin/                  # Админ-панель
│   ├── lib/                # Repository, Exporter, ImageConverter…
│   └── config.example.php  # Шаблон конфигурации (MySQL, site_root)
├── img/
│   ├── photo-mebeli/       # Фото товаров (WebP)
│   ├── slider/             # Слайдер главной
│   └── thumbs-480/         # Миниатюры каталога
├── scripts/                # Node.js: SEO, thumbs, миграции
├── sql/schema.sql          # Схема БД
│
├── layout.js               # Шапка, подвал, меню, формы
├── shop.js                 # Каталог, корзина, избранное, карточки
├── catalog.js              # Фильтры и сетка каталога
├── product.js              # Страница товара
├── index.js                # Карусель главной
├── home-catalog.js         # Блок «Наши новинки»
├── catalog-data.js         # Снимок каталога (генерируется)
├── image-thumbs.js         # Карта миниатюр (генерируется)
├── style.css               # Основные стили (+ shop)
└── catalog.css             # Стили каталога
```

---

## Деплой на хостинг

После изменений в админке или локально:

1. Опубликовать каталог и слайдер из админки
2. При новых фото: `node scripts/generate-catalog-thumbs.js`
3. Залить на сервер:
   - `catalog-data.js`, `image-thumbs.js`, `slider-data.js`
   - `img/thumbs-480/` (при новых превью)
   - изменённые HTML, CSS, JS
   - `admin/` и `api/` при правках бэкенда

---

## Локальная разработка

```bash
# Зависимости для скриптов обработки изображений
npm install sharp

# Генерация превью каталога
node scripts/generate-catalog-thumbs.js

# Синхронизация SEO по всем HTML
node scripts/sync-seo-html.js

# Генерация страниц коллекций
node scripts/generate-catalog-pages.js
```

Для PHP-админки нужен локальный сервер (OpenServer, XAMPP, `php -S`) и MySQL с импортом `sql/schema.sql`.

---

## English summary

**SK-Classic** is a furniture factory website with a PHP/MySQL admin panel, product catalog, favorites, quote cart, lead forms, and homepage slider management. The frontend is vanilla HTML/CSS/JS; images are served as WebP with responsive thumbnails and multi-URL fallbacks. SEO, sitemap, and Core Web Vitals optimizations (critical CSS, deferred stylesheets, CLS skeletons) are built in. Admin publishes catalog snapshots to JS/API for the static frontend.
