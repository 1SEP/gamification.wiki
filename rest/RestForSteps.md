

## Сущность Step

## Добавить шаг задачи
### Запрос:
POST /tasks/1/steps
### Тело запроса:
```json
{
  "description": "описание шага"
  }
```

### Ответ сервера
  Статусы:
  * **200** - Запрос прошел удачно
  * **401** - Не авторизирован
  * **403** - Нет прав доступа

### Тело ответа без ошибки:
```json
{  
  "meta":{
    "code": "200",
    "status": "success",
  },
"data":{
        "id": "1",
        "taskId": "1",
        "description": "написать контроллер",
        "finished": "false"
        }
}
```
### Тело ответа с ошибкой:
```json
{
  "meta":{
    "code": 401,
    "status":"error",
    "message": "description error",
  }
}
```

## Получить шаг задачи по id
### Запрос:
GET task/1/steps/1

### Тело запроса:
```json
{
  "id": "1",
  "taskId": "1",
  "description": "написать контроллер",
  "finished": "false"
  }
```

### Ответ сервера
  Статусы:
  * **200** - Запрос прошел удачно
  * **401** - Не авторизирован
  * **403** - Нет прав доступа
  * **404** - Запрос некорректен

### Тело ответа без ошибки:
```json
{  
  "meta":{
    "code": "200",
    "status": "success",
  },
"data":{
        "id": "1",
        "taskId": "1",
        "description": "написать контроллер",
        "finished": "false"
        }
}
```
### Тело ответа с ошибкой:
```json
{
  "meta":{
    "code": 401,
    "status":"error",
    "message": "description error",
  }
}
```

## Получить шаги по фильтру finished.
### Запрос:
GET task/1/steps.json/filter=finished

### Тело запроса:
```json
{
  "id": "1",
  "taskId": "1",
  "description": "написать контроллер",
  "finished": "true"
  }
```

### Ответ сервера
  Статусы:
  * **200** - Запрос прошел удачно
  * **401** - Не авторизирован
  * **403** - Нет прав доступа
  * **404** - Запрос некорректен

### Тело ответа без ошибки:
```json
{  
  "meta":{
    "code": "200",
    "status": "success",
  },
"data":{
        "id": "1",
        "taskId": "1",
        "description": "написать контроллер",
        "finished": "true"
        }
}
```
### Тело ответа с ошибкой:
```json
{
  "meta":{
    "code": 401,
    "status":"error",
    "message": "description error",
  }
}
```

## Обновить шаг
### Запрос:
PUT /tasks/1/steps/1

### Тело запроса:
```json
{
  "id": "1",
  "taskId": "1",
  "description": "написать контроллер",
  "finished": "false"
  }
```

### Ответ сервера
  Статусы:
  * **200** - Запрос прошел удачно
  * **401** - Не авторизирован
  * **403** - Нет прав доступа

### Тело ответа без ошибки:
```json
{  
  "meta":{
    "code": "200",
    "status": "success",
  },
"data":{
        "id": "1",
        "taskId": "1",
        "description": "написать контроллер",
        "finished": "false"
        }
}
```
### Тело ответа с ошибкой:
```json
{
  "meta":{
    "code": 401,
    "status":"error",
    "message": "description error",
  }
}
```
