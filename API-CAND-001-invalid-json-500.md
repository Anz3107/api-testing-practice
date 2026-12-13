# API-CAND-001 — Некорректный JSON вызывает HTTP 500

**Статус:** Candidate Bug — требует проверки требований API  
**Проект:** API Testing Practice  
**Сервис:** JSONPlaceholder  
**Метод:** POST  
**Endpoint:** `/users`

## Предусловия
Открыта коллекция Postman `API Testing Practice`.

## Шаги воспроизведения
1. Выбрать метод POST.
2. Указать URL: `https://jsonplaceholder.typicode.com/users`.
3. Открыть Body → raw → JSON.
4. Отправить следующий некорректный JSON:

```json
{
  "name": "Anzor QA",
  "email": "anzor.qa@example.com",
}

5.	Нажать Send.
Фактический результат
•	HTTP Status: 500 Internal Server Error.
•	Сервер возвращает SyntaxError.
•	В ответе присутствует подробный Stack Trace.
Ожидаемый результат
Некорректный JSON должен быть отклонён как ошибка входных данных. Обычно для этого используется HTTP 400 Bad Request. Внутренний Stack Trace не должен раскрываться клиенту.
Примечание: ожидаемое поведение необходимо сверить со спецификацией API.
Доказательства
•	Фактический статус: 500.
•	Текст ошибки: SyntaxError: Expected double-quoted property name.
•	Четыре автотеста Postman прошли успешно.
Вывод
Обнаружено подозрительное поведение обработки некорректного JSON. Требуется дополнительная проверка требований API перед регистрацией подтверждённого дефекта.
