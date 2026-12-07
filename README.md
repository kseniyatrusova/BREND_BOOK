# Каркас интерактивного брендбука

## Кто что делает

- Лид: `index.html`, `css/common.css`, `css/palettes.css`, `js/app.js` и своя тема `css/themes/cyberpunk.css`.
- Участник 2: только `css/themes/gothic.css`.
- Участник 3: только `css/themes/neo.css`.

Три CSS-файла тем уже подключены в `index.html`. Переключатель темы и макеты работают через общую разметку. Каждый оформляет свои элементы внутри `body[data-theme="имя-темы"]`, чтобы стили не затрагивали другие направления.

## Начало работы

Сначала лид отправляет общий каркас в `main`. Каждый участник получает репозиторий, обновляет `main`, создаёт личную ветку и меняет только свой файл темы. Пример для готики:

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/gothic
```

Сохранить и отправить работу:

```bash
git add css/themes/gothic.css
git commit -m "Add gothic theme"
git push -u origin feature/gothic
```

Затем открыть PR/MR из `feature/gothic` в `main`. Для остальных замените имя ветки и файл на `neo` или `cyberpunk`. Не редактируйте общий HTML или чужой CSS без договорённости.

## Запуск

Откройте папку в редакторе и запустите `index.html` через Live Server. Если настройки браузера не сохраняются или повреждены, сайт должен продолжать работать без сохранения.

## Общие элементы

Макеты используют классы `.poster`, `.social`, `.business`, `.business-back`, `.ticket`, `.app`. Их общие размеры лежат в `css/common.css`; персональный вид темы — в соответствующем файле `css/themes/`. Настройки и ключ `brandbook-draft` находятся в `js/app.js`.
