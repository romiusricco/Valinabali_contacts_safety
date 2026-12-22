# Valinabali — страницы контактов и безопасности

Статический сайт с разделами «Контакты» и «Безопасность» для проекта Valinabali.

## Ссылка на проект

Опубликованное демо не указано. [Репозиторий на GitHub](https://github.com/romiusricco/Valinabali_contacts_safety.git).

## Быстрый старт

1. Откройте папку проекта в VS Code.
2. Откройте `contacts.html` или `safety.html` через расширение Live Server.

## Стек

- HTML
- CSS

## Основные разделы

- Страница контактов с контактными данными, адресом офиса и изображением карты.
- Страница безопасности с памяткой туриста, информацией о страховых рисках и ссылками на документы.
- Подвал страницы «Контакты», доработанный по макету Figma; детали указаны в журнале изменений.

## Структура проекта

├── contacts.html
├── safety.html
├── css/
│ ├── style.css # точка входа (@import)
│ ├── global/ # fonts, reboot, container, visually-hidden
│ └── blocks/ # header, breadcrumbs, btn, social,
│ # contacts, safety, aside, docs, footer
├── fonts/ # Exo-2: Regular, Medium, SemiBold, Bold
└── images/ # фото офиса, карта, trip_things.jpg

## О доработке

Исходник находится в `base/original` (тег `original-source`).
Краткий журнал — в [CHANGES.md](CHANGES.md).
Сравнение: `compare/original-source...main`.

## Лицензия

Код принадлежит заказчику VALINABALI. Условия использования и распространения — по договорённости с заказчиком.
