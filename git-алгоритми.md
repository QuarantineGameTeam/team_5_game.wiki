Тут у нас будут основные две ветки — `master` и `develop`.

## Новая задача — нова ветка

1. Когда начинаем работу, переключаемся на ветку `develop`, делаем `git pull` (нам подтянутся последние изменения, нас много) и уже после этого создаваем свою ветку.
2. Для новой задачи называем новую ветку по схеме `issue_номер_суть_задачи`.
3. После выполнения задачи заходим в [ветки](https://github.com/QuarantineGameTeam/team_5_game/branches) и делаем `Pull Request` и веткой назначения выбираем `develop`.

После того как в ветке `develop` будет что-то готовое, тогда изменения попадут в `master`.


## Разрешение merge-конфликтов

1. Находимся в своей ветке локально.
2. Подтягиваем девелоп `git pull origin develop`.
3. Решаем конфликт.
4. Делаем форс пуш в свою ветку.
5. Идем в [ветки](https://github.com/QuarantineGameTeam/team_5_game/branches) и создаем `Pull Request`, где веткой назначения выбираем `develop`.


### Справка по теме

- [Безболезненное разрешение Merge конфликтов в Git](https://m.habr.com/ru/post/323234/)
- [Решение merge-конфликтов (видео)](https://www.youtube.com/watch?v=sMLazIg9xIY)


## Может быть интересно

- [How to Squash Multiple Commits Into One with Git Squash](https://www.freecodecamp.org/forum/t/how-to-squash-multiple-commits-into-one-with-git-squash/13231)
