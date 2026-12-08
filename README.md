# Александр Петров | Junior QA — Manual + AQA (Python)

Ищу **Junior QA / QA Intern**: ручное тестирование и автоматизация на Python. **Удалённо, полный день · Пенза · английский B1.**

Самостоятельно работаю с **Postman и SQL**. Python, pytest, requests и Playwright изучаю на учебных проектах; автоматизированные наборы и часть инфраструктуры подготовлены с помощью ИИ.

## Два основных проекта

### Task API — API, данные и автоматизация

Регистрация, авторизация и CRUD задач. Проверяются чужой доступ, валидация и неизменность сохранённых данных после отказа. Postman-коллекция из 30 запросов, SQL-контроль и pytest/requests. Набор проекта: **142 passed** с учётом параметризации.

[Проект](https://github.com/trix13371/api-qa-practice) · [Postman](https://github.com/trix13371/api-qa-practice/tree/main/postman) · [HTTP/SQL-тесты](https://github.com/trix13371/api-qa-practice/blob/main/tests/test_workflows.py) · [Разбор дефекта](https://github.com/trix13371/api-qa-practice/blob/main/docs/diagnostic-guide.md)

### EspoCRM — пользовательский путь, роли и UI/API-регрессия

Реальная CRM на локальном стенде: заявка → компания/контакт → сделка. Матрица доступа менеджеров, ручные кейсы и журнал, Playwright и API-проверки. Набор проекта: **39 passed**, отдельно Firefox smoke — **5 passed**; отчёты и диагностика сохраняются в CI.

[Проект](https://github.com/trix13371/espocrm-qa-portfolio) · [Ручные кейсы](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/manual-cases.md) · [Права доступа](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/access-api.md) · [CI и отчёты](https://github.com/trix13371/espocrm-qa-portfolio/actions/workflows/ui-tests.yml)

## Углублённый бизнес-кейс: Odoo

Частичная отгрузка, отмена остатка, возврат и credit note; склад, резерв и задолженность сверяются SQL. **25 passed + 1 strict XFAIL**: открытый дефект резервирования 10 единиц при наличии 8. Интерактивный проход агента и личная ручная практика обозначены отдельно.

[Проект](https://github.com/trix13371/odoo-order-to-cash-qa) · [Бизнес-правила](https://github.com/trix13371/odoo-order-to-cash-qa/blob/main/docs/business-rules.md) · [Результаты](https://github.com/trix13371/odoo-order-to-cash-qa/blob/main/docs/results.md) · [Открытый дефект](https://github.com/trix13371/odoo-order-to-cash-qa/issues/2)

[Все результаты, стек и ограничения](docs/portfolio-details.md) · [Ручной учебный кейс SauceDemo](https://github.com/trix13371/manual-qa-practice)

Все проекты учебные. Количества относятся к сохранённым прогонам проектов; повторные браузерные запуски указаны отдельно.
