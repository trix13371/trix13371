# Александр Петров | Junior QA Engineer

Ручное тестирование веб-приложений и API, тест-дизайн и автоматизация на Python. В проектах проверяю пользовательские сценарии, права доступа и сохранность данных. Рассматриваю удалённую работу на полный день.

## QA-портфолио

### 1. EspoCRM: процесс продаж, ручные проверки и UI-автоматизация

Проверка реального открытого CRM-продукта на собственном стенде Docker: заявка, компания, контакт, сделка и доступ сотрудников. В проекте есть бизнес-кейс, матрица ролей, тест-план, журнал и скриншоты.

Подготовлены 24 кейса: 18 выполнены успешно, 6 пока не выполнены. Написаны 12 UI-автотестов на Python, pytest и Playwright; они прошли локально и на чистом стенде в GitHub Actions. Автотесты и проверки по чек-листу частично пересекаются, их количество не складывается.

Стек: Python, pytest, Playwright, Docker Compose, MariaDB, GitHub Actions.

[Репозиторий](https://github.com/trix13371/espocrm-qa-portfolio) | [Кейсы](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/manual-cases.md) | [Результаты и доказательства](https://github.com/trix13371/espocrm-qa-portfolio/blob/main/docs/run-log.md) | [Успешный CI-прогон](https://github.com/trix13371/espocrm-qa-portfolio/actions/runs/41627758379)

### 2. Task API: проверка API и целостности данных

Учебный сервис личных задач. Регистрация, авторизация, CRUD, фильтрация, пагинация, отзыв токенов и разграничение доступа двух пользователей. Отдельный акцент на неизменности данных после отклонённого запроса и сохранении после перезапуска.

114 автоматизированных проверок с учётом параметризации, контрольные SQL-запросы и Postman-коллекция из 30 последовательных запросов с динамическими токенами и ID. pytest и Newman запускаются в GitHub Actions. Описан обнаруженный и исправленный дефект с регрессионной проверкой.

Стек: Python, pytest, requests, Postman, Newman, SQL, SQLite, Flask, GitHub Actions.

[Репозиторий](https://github.com/trix13371/api-qa-practice) | [Тест-план](https://github.com/trix13371/api-qa-practice/blob/main/docs/test-plan.md) | [Postman](https://github.com/trix13371/api-qa-practice/tree/main/postman) | [Баг-репорт](https://github.com/trix13371/api-qa-practice/blob/main/docs/bug-report-001.md)

### 3. SauceDemo: ручное тестирование интернет-магазина

19 документированных проверок авторизации, каталога, корзины и оформления заказа: 16 Passed и 3 Failed. Подготовлены тест-план, тест-кейсы, итоговый отчёт и 3 баг-репорта со скриншотами и видео. Дефекты относятся к намеренно проблемному учебному аккаунту; поведение сравнивалось со стандартным аккаунтом.

Навыки: функциональное и негативное тестирование, тестовая документация, воспроизведение дефектов, сравнение данных между этапами пользовательского пути.

[Репозиторий](https://github.com/trix13371/manual-qa-practice) | [Тест-кейсы](https://github.com/trix13371/manual-qa-practice/blob/main/ru/test-cases.md) | [Баг-репорты](https://github.com/trix13371/manual-qa-practice/blob/main/ru/bug-reports.md) | [Доказательства](https://github.com/trix13371/manual-qa-practice/tree/main/evidence)

## Инструменты и практика

Ручное тестирование, чек-листы, тест-кейсы, баг-репорты, позитивные и негативные сценарии. HTTP, REST API, JSON, Postman. Python, pytest, requests, Playwright. SQL и SQLite, локальный стенд MariaDB. Git, Docker Compose и GitHub Actions.

Все работы являются самостоятельными учебными проектами. Фактические результаты и ограничения приведены в репозиториях; коммерческий стаж ими не подменяется.
