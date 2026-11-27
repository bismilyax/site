# Личная страница-визитка

Небольшая статичная страница: тёмная тема, адаптивные карточки, плавные эффекты.
Собрана руками (HTML + CSS + немного JS), без сборки и зависимостей.

## Локальный просмотр

Просто открыть `index.html` в браузере, либо:

```
npx serve .
```

## Деплой на Vercel

1. Залить проект на GitHub (см. ниже).
2. Зайти на vercel.com, Add New → Project, выбрать репозиторий.
3. Framework Preset: Other. Deploy.
4. Готово: страница доступна по ссылке вида `имя-проекта.vercel.app`.

## Деплой на Render

1. render.com → New → Static Site → подключить репозиторий GitHub.
2. Build Command: оставить пустым. Publish Directory: `.` (корень).
3. Create Static Site.

## Публикация на GitHub

```
git init
git add .
git commit -m "Личная страница"
git branch -M main
git remote add origin https://github.com/ИМЯ_ПОЛЬЗОВАТЕЛЯ/ИМЯ_РЕПОЗИТОРИЯ.git
git push -u origin main
```
