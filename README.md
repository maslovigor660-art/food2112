# FoodFlow

This project showcases a food delivery UI built with semantic HTML elements inside a React + Vite + Tailwind setup.

## Highlights
- Semantic HTML layout (header, nav, main, section, article, form, figure)
- Russian + English language toggle
- Light + dark theme toggle
- Profile, favorites, settings, and support chat flow
- Cart, payment, and delivery logic

## Getting started
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

## Deploy to GitHub Pages
1. Create a new repository on GitHub.
2. Run:
   ```bash
   git init
   git add .
   git commit -m "init"
   git remote add origin <URL>
   git push -u origin main
   ```
3. Enable GitHub Pages in repository settings.
 — Food Delivery UI

Полноценное демо‑приложение доставки еды на React + Vite + Tailwind.

## Возможности
- 10 блюд с картинками и ценами в рублях
- Корзина и логика оплаты
- Профиль с редактированием фото, адреса и способа оплаты
- Избранное и настройки
- Переключение языка (RU/EN) и темы (светлая/тёмная)
- Чат поддержки с анимацией печати и ответом оператора

## Запуск проекта
```bash
npm install
npm run dev
```

## Сборка
```bash
npm run build
```

## Публикация на GitHub Pages (через онлайн GitHub)
Если вы пользуетесь **онлайн‑версией GitHub (без локального git)**:
1. Создайте новый репозиторий на GitHub.
2. Загрузите проект через веб‑интерфейс:
   - Нажмите **Add file → Upload files**
   - Перетащите все файлы проекта в репозиторий
   - Нажмите **Commit changes**
3. Откройте вкладку **Actions** и убедитесь, что GitHub Actions включены.
4. Перейдите в **Settings → Pages**.
5. В разделе **Build and deployment** выберите:
   - **Source:** GitHub Actions
6. В корень репозитория добавьте файл `.github/workflows/deploy.yml` со следующим содержимым:
   ```yaml
   name: Deploy Vite to GitHub Pages
   on:
     push:
       branches: [ main ]
   permissions:
     contents: read
     pages: write
     id-token: write
   concurrency:
     group: "pages"
     cancel-in-progress: true
   jobs:
     build:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
           with:
             node-version: 20
         - run: npm install
         - run: npm run build
         - uses: actions/upload-pages-artifact@v3
           with:
             path: ./dist
     deploy:
       needs: build
       runs-on: ubuntu-latest
       environment:
         name: github-pages
         url: ${{ steps.deployment.outputs.page_url }}
       steps:
         - id: deployment
           uses: actions/deploy-pages@v4
   ```
7. После первого пуша откройте **Settings → Pages** и возьмите ссылку на опубликованный сайт.

## Публикация на GitHub Pages (через терминал)
1. Создайте репозиторий на GitHub.
2. В корне проекта выполните:
   ```bash
   git init
   git add .
   git commit -m "init"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```
3. Установите пакет `gh-pages`:
   ```bash
   npm install -D gh-pages
   ```
4. Добавьте в `package.json` скрипты:
   ```json
   "homepage": "https://<username>.github.io/<repo>",
   "scripts": {
     "predeploy": "npm run build",
     "deploy": "gh-pages -d dist"
   }
   ```
5. Выполните:
   ```bash
   npm run deploy
   ```
6. Откройте ссылку: `https://<username>.github.io/<repo>`

## Структура
- `src/App.tsx` — основной UI
- `src/index.css` — Tailwind

---
Made with ❤️