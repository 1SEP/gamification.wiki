## Создать задачу
###Запрос:
POST /tasks/assignments

###Тело запроса:
```json
{
  "userId": "1",
  "taskId": "1"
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
  "data": {
    "userId": "1",
    "taskId": "1"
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
## Получить задачу
###Запрос:
GET /tasks/1

### Тело запроса:
```json
{
  "id": "1",
  "privated": "true",
  "description": "написать контроллеры",
  "dueDate": "03.04.1994",
  "steps": {
      "id": "1",
      "taskId": "1",
      "description": "написать контроллер",
      "finished": "false"
    },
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
        "privated": "true",
        "description": "написать контроллеры",
        "dueDate": "03.04.1994",
        "steps": {
          "id": "1",
          "taskId": "1",
          "description": "написать контроллер",
          "finished": "false"
        },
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

## Получить задачи по фильтру privated.
### Запрос:
GET /tasks.json/filter=privated
### Тело запроса:
```json
{
  "id": "1",
  "privated": "true",
  "description": "написать контроллеры",
  "dueDate": "03.04.1994",
  "steps": {
      "id": "1",
      "taskId": "1",
      "description": "написать контроллер",
      "finished": "false"
    },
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
        "privated": "true",
        "description": "написать контроллеры",
        "dueDate": "03.04.1994",
        "steps": {
          "id": "1",
          "taskId": "1",
          "description": "написать контроллер",
          "finished": "false"
        },
        "finished": "false"
        }
}
```
<<<<<<< HEAD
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

## Получить список задач по фильтру finished.
### Запрос:
GET /tasks.json/filter=finished
### Тело запроса:
```json
{
  "id": "1",
  "privated": "false",
  "description": "написать контроллеры",
  "dueDate": "03.04.1994",
  "steps": {
      "id": "1",
      "taskId": "1",
      "description": "написать контроллер",
      "finished": "false"
    },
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
        "privated": "false",
        "description": "написать контроллеры",
        "dueDate": "03.04.1994",
        "steps": {
          "id": "1",
          "taskId": "1",
          "description": "написать контроллер",
          "finished": "false"
        },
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

## Получить список по дате.

### Запрос:
GET /tasks.json/filter=dueDate
### Тело запроса:
```json
{
  "id": "1",
  "privated": "true",
  "description": "написать контроллеры",
  "dueDate": "03.04.1994",
  "steps": {
      "id": "1",
      "taskId": "1",
      "description": "написать контроллер",
      "finished": "false"
    },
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
        "privated": "true",
        "description": "написать контроллеры",
        "dueDate": "03.04.1994",
        "steps": {
          "id": "1",
          "taskId": "1",
          "description": "написать контроллер",
          "finished": "false"
        },
        "finished": "false"
        }
}
```
### Тело ответа с ошибкой:
```json
{
  "meta":{
    "code": "401",
    "status":"error",
    "message": "description error",
  }
}
```
## Обновить задачу
### Запрос:
PUT /tasks/1

### Тело запроса:
```json
{
  "id": "1",
  "privated": "true",
  "description": "написать контроллеры",
  "dueDate": "03.04.1994",
  "steps": {
      "id": "1",
      "taskId": "1",
      "description": "написать контроллер",
      "finished": "false"
    },
  "finished": "true"
}
```

### Ответ сервера
  Статусы:
  * **200** - Запрос прошел удачно
  * **401** - Не авторизирован
  * **403** - Нет прав доступа
  * **404** - Запрос некорректен

### Тело ответа сервера без ошибки:  
```json
{  
  "meta":{
    "code": "200",
    "status": "success",
  },
"data":{
        "id": "1",
        "privated": "true",
        "description": "написать контроллеры",
        "dueDate": "03.04.1994",
        "steps": {
          "id": "1",
          "taskId": "1",
          "description": "написать контроллер",
          "finished": "false"
        },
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

## Удалить задачу

DELETE /task/1

### Тело запроса:
```json
{
  "userId": "1",
  "taskId": "1"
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
   "data": {
  "userId": "1",
  "taskId": "1",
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
