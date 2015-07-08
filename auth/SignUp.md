#Регистрация пользователя



## Запрос

```
#!html
POST: /users
```
### Пример тела запроса

```json
{
    "authData": {
      "email": "named@example.com",
      "passwordHash": "vgkdht626",
    },
    "PersonInfo": {
      "firstName": "Иван",
      "lastName": "Иванов",
      "patronymic": "Иванович",
      "birthday": "10.02.1997",
      "posts": {
        "id": 6,
        "name": "big boss",
        "description": "very good job",
      },
      "role":"user",
      "photo":"URL path"
    },
}
```
####Примечание
**password** - не захешированный пароль, который в дальнейшем хешируеться и сохраняется в **passwordHash** созданной сущности [authData](https://github.com/1SEP/gamification/wiki/Models#%D0%A1%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D1%8C-authdata).
##Ответ сервера
### Статусы
* **201** - Пользователь удачно зарегистрирован (запись создана).
* **400** - Не удалось зарегистрировать пользователя.



###Ответ без ошибки


```json
{
    "meta":{
      "code": "201",
      "status": "success",
    },
    "data":{
        "authData": {
            "email": "named@example.com",
          },
          "PersonInfo": {
            "firstName": "Иван",
            "lastName": "Иванов",
            "patronymic": "Иванович",
            "birthday": "10.02.1997",
            "posts": {
              "id": 6,
              "name": "big boss",
              "description": "very good job",
            },
            "role":"user",
            "photo":"URL path"
          },
    }
  }
```

### Ответ с ошибкой
```json
{
    "meta": {
        "code": "400",
        "status": "error",
        "message": "Bad email"
    },
    "data": {
      "authData": {
          "email": "named@example.com",
        },
        "PersonInfo": {
          "firstName": "Иван",
          "lastName": "Иванов",
          "patronymic": "Иванович",
          "birthday": "10.02.1997",
          "posts": {
            "id": 6,
            "name": "big boss",
            "description": "very good job",
          },
          "role":"user",
          "photo":"URL path"
        },
      }
}
```
В поле "message" могут содержатся следующие варианты ответов:

* **Empty email/pass/first_name/last_name/patronymic/gender/birthday/places/phone/year** - означает, что данное поле не введено пользователем.
* **Email is already in use** - имеется пользователь, зарегестрированный под данной электронной почтой.
* **Email is invalid** - некоректно введена почта.
* **Pass is too long (maximum is 20 characters)** - большая длина пароля, максимальная длина, на данный момент, состовляет 20 символов.
* **Pass is too short (minimum is 6 characters)** - слишком маленький пароль, минимальная длина состовляет 6 символов.
* **First_name is too long (maximum is 50 characters)** - имя слишком длинное, максимальная длина имени равна 50 символам.
* **Last_name is too long (maximum is 50 characters)** - фамилия слишком длинная, максимальная длина фамилии равна 50 символам.
* **Patronymic is too long (maximum is 50 characters)** - отчество слишком длинное, максимальная длина отчесства равна 50 символам.
* **Wrong format specified birthday/gender/phone/year** - неверные форматы введенных данных.
* **Incorrect date of birth** - дата рождения больше текущего года
