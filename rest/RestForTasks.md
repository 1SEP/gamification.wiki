## Добавление задачи:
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

### Тело ответа без ошибки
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
### Тело ответа с ошибкой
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
### Получить список задач
###Запрос:
GET /tasks/1

### Тело запроса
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

  ### Тело ответа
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
#### Пример ответа с ошибкой
```json
{
  "meta":{
    "code": 401,
    "status":"error",
    "message": "description error",
  }
}
```
### Обновить задачи

@Put /tasks/1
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

### Удалить задачи

@Delete /task/1

```json
{
  "meta":{
    "code": "200",
    "status": "success",
  },
  "userId": "1",
  "taskId": "1"
}
```


### Получить список задач по фильтру privated.

Значения могут быть равными true или false

@Get /tasks/1.json?privated=true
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

### Получить список задач по фильтру finished.

Значения могут быть равными true или false

@Get /tasks/1.json?finished=true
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

### Получить список по дате.

@Get /tasks/1.json?dueData=03.04.1994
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


## Сущность Step

### Добавить шаг задачи

@Post task/1/steps
{
  description;
}
```json
{
  "userId": "1",
  "taskId": "1",
  "stepId": "1"
}
```

### Получить имеющиеся шаги выполнения задач

@Get task/1/step/1.json
```json
{
  "id": "1",
  "taskId": "1",
  "description": "написать контроллер",
  "finished": "false"
}
```

### Получить шаги по фильтру finished.

Значения могут быть равными true или false

@Get task/1/step/1.json?finished=true
```json
{
  "id": "1",
  "taskId": "1",
  "description": "написать контроллер",
  "finished": "false"
}
```

### Удалить шаг

@Delete task/1/step/1
```json
{
  "userId": "1",
  "taskId": "1",
  "stepId": "1"
}
```

### Обновить шаг

@Put task/1/step/1
```json
{
  "id": "1",
  "taskId": "1",
  "description": "написать контроллер",
  "finished": "false"
}
```
