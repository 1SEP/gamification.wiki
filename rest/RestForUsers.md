# API для работы с сущностью user
## Получить сведения о пользователе
```
#!html
GET: user/1.json
auth_token: 1T2O3K4E5N
```

### Ответ сервера в формате json
#### Сущность User

| Параметр            | Тип                  | Описание                         |
| -------------       | ---------------------|----------------------------------|
| `id`                | int                  | Идентификатор пользователя       |
| `personInfo`        | PersonInfo           | Информация о пользователе        |
| `tasks`             | List of Task         | Список задач                     |

##### Сущность PersonInfo

| Параметр            | Тип                  | Описание                         |
| -------------       | ---------------------|----------------------------------|
| `firstName`         | String               | Имя                              |
| `lastName`          | String               | Фамилия                          |
| `rating`            | double               | Рейтинг пользователя в системе   |
| `birthday`          | String               | Дата рождения пользователя       |
| `posts`             | List of Post         | Должности                        |
| `role`              | String               | Роль ползователя в системе       |
| `photo`             | URL                  | URL-адрес аватара                |

##### Сущность Post

| Параметр            | Тип                  | Описание                         |
| -------------       | ---------------------|----------------------------------|
| `id`                | int                  | Идентификатор должности          |
| `name`              | String               | Название должности               |
| `description`       | String               | Описание                         |

##### Сущность Task

| Параметр            | Тип                  | Описание                         |
| -------------       | ---------------------|----------------------------------|
| `id`                | int                  | Идентификатор задачи             |
| `privated`          | boolean              | Метка о приватности задачи       |
| `description`       | String               | Описание задачи                  |
| `dueDate`           | Date                 | До какого числа следует выполнить|
| `steps`             | List of Step         | Шаги выполнения                  |
| `finished`          | boolean              | Метка о завершении задачи        |

##### Сущность Step

| Параметр            | Тип                  | Описание                         |
| -------------       | ---------------------|----------------------------------|
| `id`                | int                  | Идентификатор шага               |
| `taskId`            | int                  | Идентификатор задачи             |
| `description`       | String               | Описание шага                    |
| `finished`          | boolean              | Метка о завершении шага          |

#### Статусы
* **200** - Запрос прошел удачно
* **400** - Синтаксическая ошибка
* **401** - Не авторизирован
* **403** - Нет прав доступа

####Пример ответа без ошибок
```json
{  
    "meta":{
      "code": "200",
      "status": "success",
    },
    "data":{
          "PersonInfo": {
            "firstName": "Big",
            "lastName": "Russian",
            "birthday": "10.02.1987",
            "posts": {
              "id": 6,
              "name": "Big Russian Boss",
              "description": "very good job",
            },
            "rating": "6.66",
            "role":"user",
            "photo":"URL path",
            "tasks":[{
              "id": "1",
              "privated": "true",
              "description": "написать контроллеры",
              "dueDate": "03.04.1994",
              "steps":[ {
                  "id": "1",
                  "taskId": "1",
                  "description": "написать контроллер",
                  "finished": "false"
                } ],
              "finished": "true"
              }]
          },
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
* **You are not logged in** - попытка получения данных без авторизации
* **User with ID is not found** - пользователь с запрашиваемым id не может быть найден
* **You do not have permissions** - не хватает привилегий
* **Syntax error** - синтаксическая ошибка в запросе

# Обновление данных пользователя
```
#!html
PUT: user/1.json
auth_token: 1234n45n
```


###Пример тела запроса
```json
{  
    "meta":{
      "code": "200",
      "status": "success",
    },
    "data":{
          "PersonInfo": {
            "firstName": "Big",
            "lastName": "Russian",
            "birthday": "10.02.1987",
            "posts": {
              "id": 6,
              "name": "Big Russian Boss",
              "description": "very good job",
            },
            "rating": "6.66",
            "role":"user",
            "photo":"URL path",
            "tasks":[{
              "id": "1",
              "privated": "true",
              "description": "написать контроллеры",
              "dueDate": "03.04.1994",
              "steps":[ {
                  "id": "1",
                  "taskId": "1",
                  "description": "написать контроллер",
                  "finished": "false"
                } ],
              "finished": "true"
              }]
          },
    }
}
```


### Ответ сервера в формате json
#### Сущность User

| Параметр            | Тип                  | Описание                         |
| -------------       | ---------------------|----------------------------------|
| `id`                | int                  | Идентификатор пользователя       |
| `personInfo`        | PersonInfo           | Информация о пользователе        |
| `tasks`             | List of Task         | Список задач                     |

##### Сущность PersonInfo

| Параметр            | Тип                  | Описание                         |
| -------------       | ---------------------|----------------------------------|
| `firstName`         | String               | Имя                              |
| `lastName`          | String               | Фамилия                          |
| `rating`            | double               | Рейтинг пользователя в системе   |
| `birthday`          | String               | Дата рождения пользователя       |
| `posts`             | List of Post         | Должности                        |
| `role`              | String               | Роль ползователя в системе       |
| `photo`             | URL                  | URL-адрес аватара                |

##### Сущность Post

| Параметр            | Тип                  | Описание                         |
| -------------       | ---------------------|----------------------------------|
| `id`                | int                  | Идентификатор должности          |
| `name`              | String               | Название должности               |
| `description`       | String               | Описание                         |

##### Сущность Task

| Параметр            | Тип                  | Описание                         |
| -------------       | ---------------------|----------------------------------|
| `id`                | int                  | Идентификатор задачи             |
| `privated`          | boolean              | Метка о приватности задачи       |
| `description`       | String               | Описание задачи                  |
| `dueDate`           | Date                 | До какого числа следует выполнить|
| `steps`             | List of Step         | Шаги выполнения                  |
| `finished`          | boolean              | Метка о завершении задачи        |

##### Сущность Step

| Параметр            | Тип                  | Описание                         |
| -------------       | ---------------------|----------------------------------|
| `id`                | int                  | Идентификатор шага               |
| `taskId`            | int                  | Идентификатор задачи             |
| `description`       | String               | Описание шага                    |
| `finished`          | boolean              | Метка о завершении шага          |

#### Статусы
* **200** - Запрос прошел удачно
* **400** - Синтаксическая ошибка
* **401** - Не авторизирован
* **403** - Нет прав доступа

####Пример ответа без ошибок
```json
{  
    "meta":{
      "code": "200",
      "status": "success",
    },
    "data":{
          "PersonInfo": {
            "firstName": "Big",
            "lastName": "Russian",
            "birthday": "10.02.1987",
            "posts": {
              "id": 6,
              "name": "Big Russian Boss",
              "description": "very good job",
            },
            "rating": "6.66",
            "role":"user",
            "photo":"URL path",
            "tasks":[{
              "id": "1",
              "privated": "true",
              "description": "написать контроллеры",
              "dueDate": "03.04.1994",
              "steps":[ {
                  "id": "1",
                  "taskId": "1",
                  "description": "написать контроллер",
                  "finished": "false"
                } ],
              "finished": "true"
              }]
          },
    }
}
```

В случае успешного обновления клиенту посылаються обратно данные, которые он изменил

#### Пример ответа с ошибкой
```json
{
  "meta":{
    "code": 403,
    "status":"error",
    "message": "description error",
  },
"data": "AuthorizationException"
}
```

Поле "message" может принимать следующие варианты значений:

* **You are not logged in** - попытка изменения без авторизации
* **User with ID is not found** - пользователь с запрашиваемым id не может быть найден
* **You do not have permissions** - не хватает привилегий
* **Syntax error** - синтаксическая ошибка в запросе

Поле "data" может принимать следующие варианты значений:

* **AuthorizationException** - ошибка доступа
* **UserNotFoundException** - пользователь не найден
* **PermissionsException** - не хватает привилегий



# Удаление пользователя
```
#!html
DELETE: user/1
auth_token: 1T2O3K4E5N
```


### Ответ сервера в формате json
#### Статусы

* **200** - Запись удалена
* **401** - Попытка удаления без авторизации
* **400** - Пользователя не существует
* **403** - Не хватает привилегий на это

#### Пример ответа без ошибки

```json
{
    "meta": {
        "code": "200",
        "status": "success"
    },
    "data": {
        "id": "1",
        "email": "mail@example.com"
    }
}
```
После удаления сервер возвращает id удаленного пользователя и его email.


#### Пример ответа с ошибкой

```json
{
    "meta": {
        "code": "401",
        "status": "error",
        "message": "You are not logged in"
    },
    "data": "AuthorizationException"
}
```

Поле "message" может принимать следующие варианты значений:

* **You are not logged in** - попытка изменения без авторизации
* **User with ID is not found** - пользователь с запрашиваемым id не может быть найден
* **You do not have permissions** - не хватает привилегий
* **Syntax error** - синтаксическая ошибка в запросе


Поле "data" может принимать следующие варианты значений:

* **AuthorizationException** - ошибка доступа
* **UserNotFoundException** - пользователь не найден
* **PermissionsException** - не хватает привилегий
