# Архитектура REST
## Сущность Task

### Создание задачи

@Post /tasks/assignments

```
{
  "userId": "1",
  "taskId": "1"
}
```

### Получить список задач

@Get /tasks/1.json

```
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

### Обновить задачи

@Put /tasks/1
```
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

### Удалить задачи

@Delete /task/1

```
{
  "userId": "1",
  "taskId": "1"
}
```


### Получить список задач по фильтру privated.

Значения могут быть равными true или false

@Get /tasks/1.json?privated=true
```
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
```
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

### Получить список задач по дате.

@Get /tasks/1.json?dueData=03.04.1994
```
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

@Post task/1/step/1
```
{
  "userId": "1",
  "taskId": "1",
  "stepId": "1"
}
```

### Получить имеющиеся шаги выполнения задач

@Get task/1/step/1.json
```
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
```
{
  "id": "1",
  "taskId": "1",
  "description": "написать контроллер",
  "finished": "false"
}
```

### Удалить шаг

@Delete task/1/step/1
```
{
  "userId": "1",
  "taskId": "1",
  "stepId": "1"
}
```

### Обновить шаг

@Put task/1/step/1
```
{
  "id": "1",
  "taskId": "1",
  "description": "написать контроллер",
  "finished": "false"
}
```
