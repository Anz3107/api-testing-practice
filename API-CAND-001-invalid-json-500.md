# API-CAND-001 — Некорректный JSON вызывает HTTP 500

**Статус:** Candidate Bug — требует проверки требований API  
**Проект:** API Testing Practice  
**Сервис:** JSONPlaceholder  
**Метод:** POST  
**Endpoint:** `/users`

## 1. Предусловия

Открыта коллекция Postman `API Testing Practice`.

## 2. Шаги воспроизведения

1. Выбрать метод POST.
2. Указать URL: `https://jsonplaceholder.typicode.com/users`.
3. Открыть Body → raw → JSON.
4. Отправить следующий некорректный JSON:

```json
{
  "name": "Anzor QA",
  "email": "anzor.qa@example.com",
}
```


5. Нажать Send.

## 3. Фактический результат

- HTTP Status: **500 Internal Server Error**.
- Сервер возвращает SyntaxError.
- В ответе присутствует подробный Stack Trace.

Текст ошибки:

`SyntaxError: Expected double-quoted property name in JSON at position 62 (line 4 column 1)`

## 4. Ожидаемый результат

Некорректный JSON должен обрабатываться как ошибка входных данных.

Обычно для этого используется HTTP 400 Bad Request. Внутренняя техническая информация сервера не должна раскрываться клиенту.

**Примечание:** ожидаемое поведение необходимо сверить со спецификацией API.

## 5. Результаты автотестирования

| Проверка | Результат |
|---|---|
| Статус ответа — 500 | PASSED |
| Ответ содержит SyntaxError | PASSED |
| Использован метод POST | PASSED |
| Использован endpoint `/users` | PASSED |

**Итого: 4/4 PASSED.**

## 6. Вывод

Обнаружено подозрительное поведение при обработке синтаксически некорректного JSON.

Требуется дополнительная проверка требований API перед регистрацией подтверждённого дефекта.
