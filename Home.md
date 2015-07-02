Welcome to the gamification wiki!
================================

##Class User


| Параметр            | Тип                  | Описание                    |
| -------------       | ---------------------|----------------------------------|
| `id`                | int                  | Индивидуальный номер             |
| `passwordHesh`      | String               | Захешированный пароль            |
| `login`             | String               | email для аутентификации         |
| `firstName`         | String               | Имя                              |
| `lastName`          | String               | Фамилия                          |
| `patronymic`        | String               | Отчество                         |
| `rating`            | double               | Рейтинг пользователя в системе   |
| `birthday`          | String               | Дата рождения пользователя       |
| `publicTasks`       | ArrayList of Task    | Список открытых задач            |
| `privateTasks`      | ArrayList of Task    | Список скрытых задач             |
| `post`              | String               | Должность                        |
| `role`              | String               | Админ или пользователь           |
| `foto`              | URL                  | URL адрес аватарки               |
