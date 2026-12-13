# ФОРМА — практические работы

Учебный проект онлайн-записи в студию волос.

## Этапы

Frontend 1: семантическая страница расписания. Frontend 2: выбор дня и времени на JavaScript. Frontend 3: компоненты и состояние React. Frontend 4: асинхронная работа с учебным API.

Backend 1: объект записи и рабочее время. Backend 2: категории услуг. Backend 3: мастера в SQLite. Backend 4: валидация и создание услуги.

Команды запуска приведены в README каждой папки. Нужны Node.js 22.12+ и Python 3.12+. Сервер и конфигурация четвёртого Frontend-этапа сохранены из заготовки курса.

Проверки: `python -m pytest tests/test_backend.py`, `node --test tests/dates.test.mjs tests/api.test.mjs`.

Источник задания: https://github.com/tensor-school/learn-web-dev, commit 77573f078e57dcb5dd4ab92fcc1e6a2bd09d2b89.

## Прототип

[Открыть ФОРМУ в Figma Present](https://www.figma.com/proto/e7shXB4BwWnuUT8h9pnfAh/ФОРМА-—-запись-в-студию?node-id=1-144&scaling=scale-down-width&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A144). Доступ: просмотр по ссылке.

11 экранов: основной путь записи, ошибка телефона, отсутствие времени, загрузка, отмена и успешная запись. Figma показывает подготовленные состояния; в макете задан основной пример записи.
