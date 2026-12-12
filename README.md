# Как выложить сайт через GitHub Pages

1. Зарегистрируйтесь на github.com (если ещё нет аккаунта).
2. Создайте репозиторий: кнопка New, имя `tior-store`, тип Public.
3. Нажмите «uploading an existing file» и загрузите все файлы из этой папки (index.html, robots.txt, sitemap.xml).
4. Settings → Pages → Source: Deploy from a branch → ветка main, папка / (root) → Save.
5. Через 1-2 минуты сайт откроется по адресу `https://ВАШ-ЛОГИН.github.io/tior-store/`.
6. Замените `YOUR-USERNAME` на ваш логин в index.html (canonical, og:url, JSON-LD), в robots.txt и sitemap.xml.

## Чтобы сайт попал в Google
1. Зайдите в Google Search Console (search.google.com/search-console), добавьте сайт (тип «Префикс URL»).
2. Подтвердите владение (проще всего HTML-тегом: вставьте его в `<head>` в index.html).
3. В разделе Sitemaps добавьте `sitemap.xml`, а в «Проверке URL» запросите индексацию главной.
Индексация занимает от пары дней до недель, и выдача по названию «Tior» не гарантирована.
