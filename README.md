# Александр Петров | Junior QA — Manual + AQA (Python)

Ищу удалённую работу на полный день на позиции **Junior QA Engineer или QA Intern: Manual + автоматизация на Python**. Практикую тестирование веб-приложений и API: пользовательские сценарии, валидацию, права доступа и сохранность данных.

**Самостоятельная практика — Postman и SQL.** Python, pytest, requests и Playwright изучаю на учебных проектах. Автоматизированные наборы и часть инфраструктуры подготовлены с помощью ИИ; ниже приведены результаты проектов и проверяемые артефакты.

## QA-портфолио

### 1. Odoo Community: согласованность заказа, склада и расчётов

Сквозной бизнес-кейс на сторонней ERP: заказ на 5 единиц, отгрузка 3, отмена оставшихся 2, возврат 1 и отдельная credit note. Проверяются резерв, остаток, чистая отгрузка и сумма к оплате; код продукта не меняется.

Текущий набор: **25 passed + 1 strict XFAIL**; отдельно Firefox smoke — 1 passed. Проверяются политики счёта, повторные действия и права продавца, склада и бухгалтера. Read-only SQL независимо сверяет состояние. Параллельное подтверждение двух заказов воспроизвело резерв 10 при остатке 8: открыт дефект, тест сохраняет исходное ожидание и выполняется как известное падение, не как passed.

Отдельный интерактивный проход агента через UI охватывает три роли, настоящий диалог backorder, возврат и частичную credit note. Семь сверок подтверждают итог: склад 6, резерв 0, чистая отгрузка 2, задолженность 2000 USD. Это отдельное выполнение; личный ручной маршрут владельца остаётся Not run.

Стек: Python, pytest, requests, Odoo JSON-2, PostgreSQL, Playwright, Docker Compose, GitHub Actions.

[Репозиторий](https://github.com/trix13371/odoo-order-to-cash-qa) | [Бизнес-правила](https://github.com/trix13371/odoo-order-to-cash-qa/blob/main/docs/business-rules.md) | [Результаты](https://github.com/trix13371/odoo-order-to-cash-qa/blob/main/docs/results.md) | [CI](https://github.com/trix13371/odoo-order-to-cash-qa/actions/workflows/business-tests.yml)

[Интерактивный UI-кейс](https://github.com/trix13371/odoo-order-to-cash-qa/blob/main/docs/interactive-ui-run.md) | [Открытый дефект резервирования](https://github.com/trix13371/odoo-order-to-cash-qa/issues/2)

### 2. EspoCRM: процесс продаж, UI/API-регрессия и диагностика доступа

Проверка реального открытого CRM-продукта на собственном стенде Docker: заявка, компания, контакт, сделка и доступ сотрудников. В проекте есть бизнес-кейс, матрица ролей, тест-план, журнал и скриншоты.

Исторический ручной прогон: 18 из 24 кейсов. Шесть оставшихся областей дополнительно проверены автоматизированно с отдельной трассировкой. Расширенный набор содержит 16 UI- и 21 параметризованную API-проверку: own/team-доступ, независимый запрет изменения и удаления, сохранность данных, административные ограничения. Добавлен воспроизводимый разбор ожидаемого 403 через Chromium DevTools Protocol с контрольными ответами 200/401/404.

Текущий [CI-прогон 8 декабря](https://github.com/trix13371/espocrm-qa-portfolio/actions/runs/48098246258): **39 passed** (16 UI, 21 API, 2 проверки экспорта диагностики), отдельно Firefox smoke — 5 passed. HTML/JUnit и сокращённые traces со снимками доступны в артефактах; сетевые данные и авторизация из traces исключены. Отдельное ожидаемое падение проверяет сам механизм сохранения диагностики. Исторические ручные проверки и повторные браузерные запуски не складываются в число уникальных сценариев.

Стек: Python, pytest, requests, Playwright, Chromium DevTools Protocol, Docker Compose, MariaDB, GitHub Actions.

[Репозиторий](https://github.com/trix13371/espocrm-qa-portfolio) | [Кейсы](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/manual-cases.md) | [Результаты и доказательства](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/run-log.md) | [Успешный CI-прогон расширения](https://github.com/trix13371/espocrm-qa-portfolio/actions/runs/47815344435)

[Матрица REST API](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/access-api.md) | [Новая трассировка и результаты](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/growth-results.md) | [Диагностика 403](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/access-diagnostic.md)

[Диагностика падений](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/failure-diagnostics.md) | [Исправленный дефект инфраструктуры и ретест](https://github.com/trix13371/espocrm-qa-portfolio/issues/2)

### 3. Task API: проверка API и целостности данных

Учебный сервис личных задач. Регистрация, авторизация, CRUD, фильтрация, пагинация, отзыв токенов и разграничение доступа двух пользователей. Отдельный акцент на неизменности данных после отклонённого запроса и сохранении после перезапуска.

**142 passed** с учётом параметризации: HTTP/SQL, JSON Schema 2020-12 для реальных ответов и негативные проверки схем, ограничения локальной нагрузочной цели. Postman-коллекция: 30 последовательных запросов с динамическими токенами и ID; pytest и Newman запускаются в GitHub Actions с отчётами.

Locust: три независимых локальных профиля на 1/5/10 пользователей по 30 секунд, всего **8702 запроса без ошибок**. Проверяются все этапы CRUD, целостность SQLite и отсутствие оставшихся задач. Время ответа приведено с условиями эксперимента, без заявления production SLA. GitHub Issues связывают требование, исторический дефект U+0000, существующее исправление и свежий ретест.

[Диагностический разбор](https://github.com/trix13371/api-qa-practice/blob/main/docs/diagnostic-guide.md): HTTP 500 на U+0000, разница в проверке длины Python/SQLite, исправление и проверки неизменности данных.

Стек: Python, pytest, requests, Postman, Newman, SQL, SQLite, Flask, GitHub Actions.

[Репозиторий](https://github.com/trix13371/api-qa-practice) | [Тест-план](https://github.com/trix13371/api-qa-practice/blob/main/docs/test-plan.md) | [Postman](https://github.com/trix13371/api-qa-practice/tree/main/postman) | [Баг-репорт](https://github.com/trix13371/api-qa-practice/blob/main/docs/bug-report-001.md)

[Контракты ответов](https://github.com/trix13371/api-qa-practice/blob/main/docs/response-contracts.md) | [Нагрузочный эксперимент](https://github.com/trix13371/api-qa-practice/blob/main/docs/load-experiment.md) | [Цикл дефекта и ретест](https://github.com/trix13371/api-qa-practice/blob/main/docs/issue-lifecycle.md)

### 4. SauceDemo: ручное тестирование интернет-магазина

19 документированных проверок авторизации, каталога, корзины и оформления заказа: 16 Passed и 3 Failed. Подготовлены тест-план, тест-кейсы, итоговый отчёт и 3 баг-репорта со скриншотами и видео. Дефекты относятся к намеренно проблемному учебному аккаунту; поведение сравнивалось со стандартным аккаунтом.

Отчёты дополнены предлагаемой учебной оценкой серьёзности и приоритета, обоснованной влиянием на выбор и покупку товара. Нового ручного прогона при этой доработке не заявляется.

Навыки: функциональное и негативное тестирование, тестовая документация, воспроизведение дефектов, сравнение данных между этапами пользовательского пути.

[Репозиторий](https://github.com/trix13371/manual-qa-practice) | [Тест-кейсы](https://github.com/trix13371/manual-qa-practice/blob/main/ru/test-cases.md) | [Баг-репорты](https://github.com/trix13371/manual-qa-practice/blob/main/ru/bug-reports.md) | [Доказательства](https://github.com/trix13371/manual-qa-practice/tree/main/evidence)

## Инструменты и практика

Ручное тестирование, тест-дизайн, чек-листы, тест-кейсы, баг-репорты, позитивные и негативные сценарии. Самостоятельная практика: HTTP, REST API, JSON, Postman и SQL-проверки данных.

Изучаю автоматизацию и устройство тестового стенда: Python, pytest, requests, Playwright, JSON Schema, Newman, Locust, Git, Docker Compose и GitHub Actions. В проектах используются PostgreSQL, SQLite и MariaDB. Цель — развиваться в роли Manual + AQA на junior/intern уровне.

Все работы являются учебными проектами. Фактические результаты, способы выполнения и ограничения приведены в репозиториях.
