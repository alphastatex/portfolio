# Портфолио · Иван (Alphastatex)

Минималистичная страница-визитка в стиле редакционного дизайна (Editorial Minimalism). Философия — безопасная разработка, сложный интерактив и CI/CD.

**Live:** [https://alphastatex.github.io/portfolio/](https://alphastatex.github.io/portfolio/)  
**Обновлено:** 30.11.2026 — добавлен кейс FORM & SPACE.

## 🚀 Фишки и Интерактив

В проекте реализованы премиальные микровзаимодействия без использования тяжелых фреймворков:

- 🎯 **Кастомный курсор:** Квадратная рамка с эффектом `mix-blend-mode: difference`. Реагирует на интерактивные элементы (сжатие/расширение).
- 🌊 **Кинетическая бегущая строка:** Две строки с типографическим контрастом. Скорость и наклон (skew) зависят от скорости скролла пользователя (GSAP ScrollTrigger).
- 🖼️ **Ховеры карточек:** Плавный переход из ч/б в цвет с легким зумом и появлением тени.
- 🧲 **Магнитные кнопки:** Элементы слегка притягиваются к курсору при наведении.
- 📜 **Плавный скролл:** Кастомная реализация прокрутки к якорям с учетом фиксированной навигации.

## 📂 Проекты

- ☕ **[Кофейня Омбре](https://alphastatex.github.io/ombre-coffee/)** — лендинг с системой бронирования, CRM-админкой и Telegram-ботом. Защита Zero Trust, Cloudflare Turnstile.
- 💈 **[Барбершоп BRUTAL STYLE](https://alphastatex.github.io/barbershop/)** — бруталистичный лендинг с Telegram Mini App и защитой форм от спама.
- 🎮 **[NEON ARENA](https://alphastatex.github.io/neon-arena/)** — продающий лендинг киберспортивного клуба. Премиум-интерактив: Canvas 2D частицы, Web Audio API, кастомный курсор, GSAP ScrollTrigger.
- 🪑 **[PAZZ](https://alphastatex.github.io/pazz/)** — демо-кейс вымышленного бренда мебели. Editorial-сетка, каталог на 8 позиций и 2.5D-сцена шип-паза на CSS/GSAP: бруски сходятся по скроллу, лаймовый выезд и заливка. QA через Playwright и Lighthouse-бюджеты.
- **[FORM & SPACE](https://alphastatex.github.io/form-space/)** — портфолио-кейс вымышленного архитектурного бюро. MPA на Vite + Three.js: WebGL-hero со scroll-орбитой и fallback, RU/EN, WebP/AVIF на сборке, page transitions, интерактивный SVG-план и a11y. Изображения — концепт-визуализации.

## 🛠 Стек

- **Портфолио:** HTML5 / CSS3, Vanilla JS (ES6+), GSAP (ScrollTrigger), GitHub Actions.
- **Кейсы в портфолио:** Cloudflare Workers / KV / Turnstile, Telegram Bot API, Zero Trust (HMAC-SHA256), Vitest, Playwright, Wrangler.
- **Инструменты:** Git, GitHub Actions (CI/CD), Biome, JSDoc-типизация.

## ⚙️ Деплой

Статика размещена на GitHub Pages. Автоматизация сборки и деплоя настроена через GitHub Actions (срабатывает при пуше в ветку `main`).

## 🔗 Смотрите также

- [ALPHASTATES 3D Portfolio](https://alphastatex.github.io/alpha-3d/) — те же кейсы в 3D-витрине со scroll-превью карточек.
