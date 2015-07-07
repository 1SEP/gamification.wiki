## Добавление задачи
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
## Получить задачу по id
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
## Обновить задачи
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

## Удалить задачи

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

## Получить задачи по фильтрe privated.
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
=======

### Получить список задач по дате.

@Get /tasks/1.json?dueData=03.04.1994
>>>>>>> aeea40da8a1ee9045441fe14833403eb13a86b9e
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
