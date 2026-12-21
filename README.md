# Лабораторная работа №3
## Маршрутизация, параметры пути и query-параметры

---

| Параметр | Значение |
|---|---|
| **Вариант** | 1  |
| **Уровень** | Средний |
| **Технология** | Node.js + Express |
| **ФИО** | _Авдеев Никита Викторович_ |
| **Группа** | _ПИЖ-б-о-25-2_ |

---

## 📑 Оглавление

1. [Цель работы](#1-цель-работы)
2. [Теоретическое обоснование](#2-теоретическое-обоснование)
3. [Структура проекта](#3-структура-проекта)
4. [Установка и запуск](#4-установка-и-запуск)
5. [Модель данных](#5-модель-данных)
6. [Эндпоинты API](#6-эндпоинты-api)
7. [Примеры запросов](#7-примеры-запросов)
8. [Обработка ошибок](#8-обработка-ошибок)
9. [Скриншоты](#9-скриншоты)
10. [Ответы на контрольные вопросы](#10-ответы-на-контрольные-вопросы)
11. [Вывод](#11-вывод)
12. [Источники](#12-источники)

---

## 1. Цель работы

Освоить различные способы передачи данных через URL; научиться строить гибкие маршруты с параметрами пути и query-параметрами, комбинировать их, обрабатывать вложенные ресурсы и валидировать входные данные. Понять разницу между `req.params`, `req.query` и `req.body`.

---

## 2. Теоретическое обоснование

**Маршрутизация** — механизм сопоставления HTTP-запроса (метод + URL) с кодом-обработчиком на сервере. В Express маршрут описывается как `app.METHOD(PATH, HANDLER)`.

**Три источника данных в запросе:**

| Источник | Где находится | Express | Flask |
|---|---|---|---|
| Параметры пути | Часть URL: `/tasks/42` | `req.params.id` | `<int:task_id>` |
| Query-параметры | После `?`: `/tasks?done=true` | `req.query.done` | `request.args.get('done')` |
| Тело запроса | Тело POST/PUT/PATCH | `req.body` | `request.json` |

**Валидация параметров** необходима, потому что все параметры приходят строками. Для числовых полей используется `parseInt` + проверка `isNaN`, для полей сортировки — белый список допустимых значений, для `limit` — ограничение сверху (защита от DoS).

---

## 4. Установка и запуск

### 4.1. Создание проекта

```bash
mkdir lab3-routing-params
cd lab3-routing-params
npm init -y

### 4.2. Установка зависимостей
bash
npm install express
npm install --save-dev nodemon

### 4.3. package.json
json
{
  "name": "lab3-tasks",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
  "dependencies": {
    "express": "^4.19.2"
  },
  "devDependencies": {
    "nodemon": "^3.1.0"
  }
}
### 4.4. Запуск сервера
bash
npm run dev
Сервер: http://localhost:3000

## 5. Модель данных
Сущность: tasks (задачи).

Поле	Тип	Описание
id	number	Уникальный идентификатор
title	string	Название задачи
priority	string	high / medium / low
deadline	string	Дата дедлайна (ISO)
done	boolean	Выполнена ли задача
Поля сортировки: id, title, priority, deadline
Поля фильтрации: done, priority

## 6. Эндпоинты API
### 6.1. Сводная таблица
Метод	Путь	Описание
GET	/tasks	Список задач с поиском, сортировкой, пагинацией, фильтрацией
GET	/tasks/:id	Одна задача по id
*	*	Wildcard-обработчик 404
### 6.2. Query-параметры для GET /tasks
Параметр	Описание	Пример	Валидация
search	Поиск по подстроке в title	?search=отчёт	—
sort	Поле сортировки	?sort=deadline	Белый список
order	Направление	?order=desc	asc / desc
page	Номер страницы	?page=2	≥ 1
limit	Размер страницы	?limit=5	1…100
filter	Фильтр field:value	?filter=done:true	Поле из списка
### 6.3. Формат ответа GET /tasks
json
{
  "count": 7,
  "page": 1,
  "limit": 10,
  "totalPages": 1,
  "items": [
    { "id": 1, "title": "...", "priority": "high", "deadline": "...", "done": false }
  ]
}
## 7. Примеры запросов
### 7.1. Базовые
№	Запрос	Результат
1	GET /tasks	Все 7 задач
2	GET /tasks/1	Задача с id=1
3	GET /tasks/999	404 Not Found
4	GET /tasks/abc	400 Bad Request
### 7.2. Поиск, сортировка, пагинация
№	Запрос	Результат
5	GET /tasks?search=отчёт	1 задача «Подготовить отчёт»
6	GET /tasks?sort=priority&order=asc	Сортировка по приоритету
7	GET /tasks?sort=deadline&order=desc	Сортировка по дедлайну (убыв.)
8	GET /tasks?page=2&limit=3	Вторая страница по 3 записи
### 7.3. Фильтрация
№	Запрос	Результат
9	GET /tasks?filter=done:true	Только выполненные (2 шт.)
10	GET /tasks?filter=priority:high	Только high (3 шт.)
### 7.4. Комбинированный
text
GET /tasks?filter=priority:high&sort=deadline&order=asc&page=1&limit=2
Ответ:

json
{
  "count": 3,
  "page": 1,
  "limit": 2,
  "totalPages": 2,
  "items": [
    { "id": 3, "title": "Позвонить клиенту", "priority": "high", "deadline": "2025-02-07", "done": false },
    { "id": 1, "title": "Сделать лабораторную работу", "priority": "high", "deadline": "2025-02-10", "done": false }
  ]
}
## 8. Обработка ошибок
### 8.1. 400 Bad Request — невалидные параметры
Запрос	Причина
GET /tasks?sort=wrong	sort не из белого списка
GET /tasks?order=up	order не asc/desc
GET /tasks?page=0	page < 1
GET /tasks?limit=500	limit > 100
GET /tasks?filter=title:abc	title не входит в фильтруемые
GET /tasks?filter=done:maybe	done не true/false
GET /tasks?filter=done	Нет разделителя :
GET /tasks/abc	id не число
Пример ответа:

json
{ "error": "limit должен быть от 1 до 100" }
### 8.2. 404 Not Found
Запрос	Причина
GET /tasks/999	Задачи с таким id нет
GET /unknown	Маршрут не существует
Пример ответа:

json
{ "error": "Задача не найдена" }
### 9. Скриншоты
Все скриншоты в папке screenshots/:

Файл	Что показывает
tasks-all.png	Список всех задач
tasks-search.png	Поиск по названию
tasks-sort.png	Сортировка
tasks-pagination.png	Пагинация
tasks-filter-done.png	Фильтр по done
tasks-filter-priority.png	Фильтр по priority
tasks-invalid-sort.png	400 на невалидный sort
tasks-invalid-limit.png	400 на limit=500
tasks-404.png	404 на /tasks/999
tasks-400-id.png	400 на /tasks/abc
### 10. Ответы на контрольные вопросы

### 11. Вывод
В ходе лабораторной работы были освоены механизмы маршрутизации в Express:

✅ реализованы базовые эндпоинты с параметрами пути (/tasks/:id);

✅ реализованы query-параметры: поиск, сортировка, пагинация, фильтрация;

✅ настроена валидация параметров → 400 Bad Request с понятными сообщениями;

✅ реализован wildcard-обработчик для 404;

✅ настроено консольное логирование запросов (метод + URL + время + IP);

✅ настроен автоперезапуск через nodemon.

Трудности: корректное комбинирование фильтрации, сортировки и пагинации в одном обработчике без дублирования маршрута /tasks; приведение строк "true"/"false" к boolean для done.

Новое: разница между req.params, req.query, req.body; важность порядка объявления маршрутов (wildcard — последним); белый список полей как мера безопасности.

### 12. Источники
№	Источник	Ссылка
1	Express — Routing	https://expressjs.com/en/guide/routing.html
2	Express — Request API	https://expressjs.com/en/4x/api.html#req
3	MDN — HTTP-методы	https://developer.mozilla.org/ru/docs/Web/HTTP/Methods
4	REST API Tutorial	https://restfulapi.net/
5	Postman Learning Center	https://learning.postman.com/
### 13. Ответы на контрольные вопросы

**1. Что такое маршрутизация?**
Маршрутизация — это механизм сопоставления HTTP-запроса (метод + URL) с кодом-обработчиком на сервере. В Express маршрут описывается как `app.METHOD(PATH, HANDLER)`.

**2. Как описывается маршрут в Express?**
`app.METHOD(PATH, HANDLER)`, где METHOD — HTTP-метод (`get`, `post`, `put`, `delete`, `patch`), PATH — путь URL (может содержать параметры), HANDLER — функция-обработчик `(req, res)`.

**3. Как задаётся маршрут во Flask?**
Декоратором `@app.route('/path', methods=['GET'])` над функцией-обработчиком.

**4. Назовите три источника данных в запросе.**
1) Параметры пути (`/tasks/42`) → `req.params.id` в Express;
2) Query-параметры (`/tasks?done=true`) → `req.query.done` в Express, `request.args.get('done')` во Flask;
3) Тело запроса (POST/PUT/PATCH) → `req.body` в Express, `request.json` во Flask.

**5. Что такое параметр пути?**
Именованная часть URL, извлекаемая сервером и передаваемая в обработчик. Пример: `GET /tasks/42`, где `id = 42`. В Express доступен через `req.params.id`.

**6. Какого типа параметр пути в Express?**
Всегда строка, поэтому нужно приводить к числу через `parseInt`.

**7. Как указать тип параметра во Flask?**
В маршруте: `<int:task_id>`, `<string:name>`, `<float:price>`.

**8. Может ли быть несколько параметров пути?**
Да: `/posts/:postId/comments/:commentId` (Express) или `@app.route('/users/<int:user_id>/posts/<int:post_id>')` (Flask).

**9. Как сделать параметр пути необязательным?**
В Express 4.x+: `/users/:id?`. Во Flask: `@app.route('/users/', defaults={'id': None})`.

**10. Что такое query-параметры?**
Пары «ключ=значение» после `?` в URL. Используются для фильтрации, сортировки, пагинации, поиска. Пример: `/tasks?search=отчёт&sort=deadline&order=desc&page=1&limit=5`.

**11. Какого типа query-параметры в Express и Flask?**
Всегда строки (нужно приводить типы). В Express — `req.query`, во Flask — `request.args.get(...)` с параметрами `default` и `type`.

**12. Могут ли query-параметры иметь несколько значений?**
Да: `?tag=js&tag=node` — множественные значения.

**13. Что возвращается, если query-параметр отсутствует?**
В Express — `undefined`, во Flask — `None`. Значения по умолчанию задаются явно.

**14. Что такое вложенные маршруты?**
Маршруты, отражающие иерархию ресурсов: один ресурс принадлежит другому. Примеры: `GET /users/42/posts`, `GET /users/42/posts/7`, `GET /posts/7/comments/3`.

**15. Что такое wildcard-маршрут и когда он используется?**
Маршрут, соответствующий любому пути. Используется для обработки 404 или для SPA. В Express — `app.use((req, res) => ...)` в конце; во Flask — `@app.errorhandler(404)`.

**16. Каково правило приоритета маршрутов?**
Более специфичные маршруты должны идти раньше более общих. Express проверяет маршруты в порядке объявления, поэтому wildcard-обработчик 404 ставится последним.

**17. Зачем нужна валидация параметров?**
Параметры приходят как строки, поэтому нужно проверять: `id` — целое положительное число (`parseInt`, `isNaN`, `id < 1`); `page`, `limit` — целые положительные, `limit ≤ 100`; `sort` — из белого списка полей; `order` — `asc` или `desc`; `search` — строка, не слишком длинная. При ошибке — `400 Bad Request`.

**18. Какие статус-коды используются при валидации и отсутствии ресурса?**
`400 Bad Request` — некорректный параметр (например, `id=abc`); `404 Not Found` — ресурс не найден; `201 Created` — при создании; `204 No Content` — при удалении.

**19. В чём разница между `req.params`, `req.query` и `req.body`?**
- `req.params` — в пути URL, идентификация ресурса, методы GET/PUT/DELETE, всегда строка, часто обязателен.
- `req.query` — после `?`, фильтрация/поиск, метод GET, всегда строка, обычно опционален.
- `req.body` — в теле запроса, создание/обновление, методы POST/PUT/PATCH, любой тип (JSON), зависит от метода.
