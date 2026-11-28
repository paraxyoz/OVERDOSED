# OVERDOSED

Сайт бренда одежды с каталогом, карточками товаров и лукбуком. Интерфейс доступен на русском и английском языках.

<img width="760" alt="Главная страница сайта OVERDOSED" src="https://github.com/user-attachments/assets/588e6ee8-3439-480e-af87-2a8240b71e4b" />

## Как устроен проект

- Каталог и карточки товаров получают названия, цены и характеристики из MySQL.
- Панель управления позволяет добавлять и редактировать товары, менять цены и удалять позиции.
- JSON API возвращает весь каталог или один товар по его идентификатору.

Стек проекта — PHP, MySQL / MariaDB, JavaScript, HTML и CSS.

## Локальный запуск

1. Помести папку репозитория `overdosed` в каталог `www` в Laragon и запусти Apache и MySQL.
2. Проверь настройки подключения к локальной базе в [`db.php`](db.php).
3. Открой `http://localhost/overdosed/index.php`. Панель управления доступна на странице `admin.php`.

Пошаговый разбор настроек и базы данных есть в [инструкции по Laragon](INSTRUCTIONS_LARAGON.md).

## Основные файлы

| Файл | Назначение |
| --- | --- |
| [`index.php`](index.php) и [`product.php`](product.php) | Каталог и страница товара |
| [`lookbook.html`](lookbook.html) | Лукбук |
| [`admin.php`](admin.php) | Управление ассортиментом |
| [`api/products.php`](api/products.php) | JSON API каталога |
| [`db.php`](db.php) и [`database.sql`](database.sql) | Подключение к базе и начальные данные |
