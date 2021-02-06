Заходим в psql под пользователем postgres

> ``` $ sudo -u postgres psql ```

Создаём базу

> ``` postgres=#  create database sport4all_db; ```

Проверяем наличие базы в списке

> ``` postgres=# \l ```

Создаём юзера

> ``` postgres=# create user sport4all_user with encrypted password 'sport4all'; ```

Проверяем пользователя в списке

> ``` postgres=# \du ```

Выставляем созданному пользователю привилегии

> ``` postgres=# alter user sport4all_user with SUPERUSER; ```

После этого бэкенд-приложение со стандартными значениями в конфиге сможет приконнектиться к базе




