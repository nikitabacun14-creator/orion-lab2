# Лабораторная работа №2 — вёрстка по БЭМ

Тема макета: сайт клуба любителей астрономии «Орион».

## Структура проекта

```
lab2/
├── index.html
├── css/
│   ├── reset.css      — сброс стилей браузера
│   └── style.css      — основные стили (БЭМ)
├── img/
│   ├── hero-nebo.jpg  — фон первого экрана
│   ├── saturn.jpg
│   ├── luna.jpg
│   ├── teleskop.jpg
│   └── planety.jpg
└── README.md
```

## Логические секции страницы (5 шт.)

1. `header` — шапка с логотипом и навигацией;
2. `hero` — первый экран с заголовком и кнопками;
3. `about` — три карточки «Чем мы занимаемся»;
4. `gallery` — галерея фотографий;
5. `events` — таблица ближайших наблюдений;
6. `footer` — подвал с контактами.

## БЭМ

Блоки: `header`, `logo`, `nav`, `hero`, `about`, `card`, `gallery`, `photo`, `events`, `events-table`, `footer`.
Элементы: `header__inner`, `nav__list`, `hero__title`, `card__text`, `photo__img` и т.д.
Модификаторы: `button--main`, `button--ghost`, `section-title--light`, `events-table__head`.

## Шрифты

Подключены с Google Fonts: `Unbounded` (заголовки) и `Manrope` (текст).
В CSS прописаны запасные шрифты, поэтому без интернета страница тоже читается.

## Git и GitHub Pages

Проект загружен на GitHub, страница опубликована:

- репозиторий: https://github.com/nikitabacun14-creator/orion-lab2
- GitHub Pages: https://nikitabacun14-creator.github.io/orion-lab2/

Pages настроен на ветку `main`, папка `/` (корень репозитория), поэтому `index.html`
из корня становится главной страницей сайта.

Обновление после правок:

```bash
git add .
git commit -m "правки вёрстки"
git push
```

