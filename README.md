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
