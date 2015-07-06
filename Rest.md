## Архитектура REST
### Сущность Task


@Post /tasks/1

```json
{
  {
    "userId": "1",
    "taskId": "1"
  }
}
```


@Get /tasks/1.json

```
{
  "id": "1",
  "privated": "true",
  "description": "написать контроллеры",
  "dueDate": "03.04.1994",
  "steps": "1",
  "finished": "true"
}
```


@Put /tasks/1
```
{
  "id": "1",
  "privated": "true",
  "description": "написать контроллеры",
  "dueDate": "03.04.1994",
  "steps": "1",
  "finished": "true"
}
```


@Delete /task/1

```
{
  "userId": "1",
  "taskId": "1"
}
```



@Get /tasks/1.json?privated=true
```
{
  "id": "1",
  "privated": "true",
  "description": "написать контроллеры",
  "dueDate": "03.04.1994",
  "steps": "1",
  "finished": "true"
}
```


@Get /tasks/1.json?finished=true
```
{
  "id": "1",
  "privated": "true",
  "description": "написать контроллеры",
  "dueDate": "03.04.1994",
  "steps": "1",
  "finished": "true"
}
```


@Get /tasks/1.json?dueData=03.04.1994
```
{
  "id": "1",
  "privated": "true",
  "description": "написать контроллеры",
  "dueDate": "03.04.1994",
  "steps": "1",
  "finished": "true"
}
```


### Сущность Step
@Post task/1/step/1
```
{
  "userId": "1",
  "taskId": "1",
  "stepId": "1"
}
```


@Get task/1/step/1.json
```
{
  "id": "1",
  "taskId": "1",
  "description": "написать контроллер",
  "finished": "false"
}
```


@Get task/1/step/1.json?finished=true
```
{
  "id": "1",
  "taskId": "1",
  "description": "написать контроллер",
  "finished": "false"
}
```


@Delete task/1/step/1
```
{
  "userId": "1",
  "taskId": "1",
  "stepId": "1"
}
```


@Put task/1/step/1
```
{
  "id": "1",
  "taskId": "1",
  "description": "написать контроллер",
  "finished": "false"
}
```