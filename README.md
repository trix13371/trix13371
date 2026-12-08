# Александр Петров | Junior QA Engineer

Ручное тестирование веб-приложений и API, тест-дизайн и автоматизация на Python. В проектах проверяю пользовательские сценарии, права доступа и сохранность данных. Рассматриваю удалённую работу на полный день.

## QA-портфолио

### 1. Odoo Community: согласованность заказа, склада и расчётов

Сквозной бизнес-кейс на сторонней ERP: заказ на 5 единиц, отгрузка 3, отмена оставшихся 2, возврат 1 и отдельная credit note. Проверяются резерв, остаток, чистая отгрузка и сумма к оплате; код продукта не меняется.

22 автоматизированных теста: 6 малых тестов клиента/запуска стенда, 14 интеграционных и 2 сценария Chromium. Отдельно проверяются политики счёта по заказанному/доставленному количеству, повторные действия, права продавца, склада и бухгалтера. Состояние независимо сверяется read-only SQL. В репозитории есть источники бизнес-правил, таблица решений, риски, реальные снимки и JSON-отчёт. Ручной исследовательский маршрут подготовлен отдельно и пока не выполнен.

Стек: Python, pytest, requests, Odoo JSON-2, PostgreSQL, Playwright, Docker Compose, GitHub Actions.

[Репозиторий](https://github.com/trix13371/odoo-order-to-cash-qa) | [Бизнес-правила](https://github.com/trix13371/odoo-order-to-cash-qa/blob/main/docs/business-rules.md) | [Результаты](https://github.com/trix13371/odoo-order-to-cash-qa/blob/main/docs/results.md) | [CI](https://github.com/trix13371/odoo-order-to-cash-qa/actions/workflows/business-tests.yml)

### 2. EspoCRM: процесс продаж, UI/API-регрессия и диагностика доступа

Проверка реального открытого CRM-продукта на собственном стенде Docker: заявка, компания, контакт, сделка и доступ сотрудников. В проекте есть бизнес-кейс, матрица ролей, тест-план, журнал и скриншоты.

Исторический ручной прогон: 18 из 24 кейсов. Шесть оставшихся областей дополнительно проверены автоматизированно с отдельной трассировкой. Расширенный набор содержит 16 UI- и 21 параметризованную API-проверку: own/team-доступ, независимый запрет изменения и удаления, сохранность данных, административные ограничения. Добавлен воспроизводимый разбор ожидаемого 403 через Chromium DevTools Protocol с контрольными ответами 200/401/404.

Расширение прошло [GitHub Actions на Linux 7 декабря](https://github.com/trix13371/espocrm-qa-portfolio/actions/runs/47815344435): JUnit содержит 37 успешных запусков; диагностический JSON и снимок доступны в артефактах. Исторические ручные проверки и текущие автотесты не складываются в число уникальных сценариев.

Стек: Python, pytest, requests, Playwright, Chromium DevTools Protocol, Docker Compose, MariaDB, GitHub Actions.

[Репозиторий](https://github.com/trix13371/espocrm-qa-portfolio) | [Кейсы](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/manual-cases.md) | [Результаты и доказательства](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/run-log.md) | [Успешный CI-прогон расширения](https://github.com/trix13371/espocrm-qa-portfolio/actions/runs/47815344435)

[Матрица REST API](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/access-api.md) | [Новая трассировка и результаты](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/growth-results.md) | [Диагностика 403](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/access-diagnostic.md)

### 3. Task API: проверка API и целостности данных

Учебный сервис личных задач. Регистрация, авторизация, CRUD, фильтрация, пагинация, отзыв токенов и разграничение доступа двух пользователей. Отдельный акцент на неизменности данных после отклонённого запроса и сохранении после перезапуска.

114 автоматизированных проверок с учётом параметризации, контрольные SQL-запросы и Postman-коллекция из 30 последовательных запросов с динамическими токенами и ID. pytest и Newman запускаются в GitHub Actions. Описан обнаруженный и исправленный дефект с регрессионной проверкой.

[Диагностический разбор](https://github.com/trix13371/api-qa-practice/blob/main/docs/diagnostic-guide.md): HTTP 500 на U+0000, разница в проверке длины Python/SQLite, исправление и проверки неизменности данных.

Стек: Python, pytest, requests, Postman, Newman, SQL, SQLite, Flask, GitHub Actions.

[Репозиторий](https://github.com/trix13371/api-qa-practice) | [Тест-план](https://github.com/trix13371/api-qa-practice/blob/main/docs/test-plan.md) | [Postman](https://github.com/trix13371/api-qa-practice/tree/main/postman) | [Баг-репорт](https://github.com/trix13371/api-qa-practice/blob/main/docs/bug-report-001.md)

### 4. SauceDemo: ручное тестирование интернет-магазина

19 документированных проверок авторизации, каталога, корзины и оформления заказа: 16 Passed и 3 Failed. Подготовлены тест-план, тест-кейсы, итоговый отчёт и 3 баг-репорта со скриншотами и видео. Дефекты относятся к намеренно проблемному учебному аккаунту; поведение сравнивалось со стандартным аккаунтом.

Отчёты дополнены предлагаемой учебной оценкой серьёзности и приоритета, обоснованной влиянием на выбор и покупку товара. Нового ручного прогона при этой доработке не заявляется.

Навыки: функциональное и негативное тестирование, тестовая документация, воспроизведение дефектов, сравнение данных между этапами пользовательского пути.

[Репозиторий](https://github.com/trix13371/manual-qa-practice) | [Тест-кейсы](https://github.com/trix13371/manual-qa-practice/blob/main/ru/test-cases.md) | [Баг-репорты](https://github.com/trix13371/manual-qa-practice/blob/main/ru/bug-reports.md) | [Доказательства](https://github.com/trix13371/manual-qa-practice/tree/main/evidence)

## Инструменты и практика

Ручное тестирование, чек-листы, тест-кейсы, баг-репорты, позитивные и негативные сценарии. HTTP, REST API, JSON, Postman. Python, pytest, requests, Playwright. SQL и SQLite, локальный стенд MariaDB. Git, Docker Compose и GitHub Actions.

Все работы являются самостоятельными учебными проектами. Фактические результаты и ограничения приведены в репозиториях; коммерческий стаж ими не подменяется.
