# Домашнее задание к занятию «Работа с данными (DDL/DML)»
Иванов Владислав

### Задание 1
1.1. Поднимите чистый инстанс MySQL версии 8.0+. Можно использовать локальный сервер или контейнер Docker.
1.2. Создайте учётную запись sys_temp. 
1.3. Выполните запрос на получение списка пользователей в базе данных. (скриншот)
1.4. Дайте все права для пользователя sys_temp. 
1.5. Выполните запрос на получение списка прав для пользователя sys_temp. (скриншот)
1.6. Переподключитесь к базе данных от имени sys_temp.
Для смены типа аутентификации с sha2 используйте запрос: 
```sql
ALTER USER 'sys_test'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
```
1.6. По ссылке https://downloads.mysql.com/docs/sakila-db.zip скачайте дамп базы данных.
1.7. Восстановите дамп в базу данных.
1.8. При работе в IDE сформируйте ER-диаграмму получившейся базы данных. При работе в командной строке используйте команду для получения всех таблиц базы данных. (скриншот)

*Результатом работы должны быть скриншоты обозначенных заданий, а также простыня со всеми запросами.*


### Задание 2
Составьте таблицу, используя любой текстовый редактор или Excel, в которой должно быть два столбца: в первом должны быть названия таблиц восстановленной базы, во втором названия первичных ключей этих таблиц. Пример: (скриншот/текст)
```
Название таблицы | Название первичного ключа
customer         | customer_id


```


###РЕШЕНИЕ

### Задание 1

1.1. Поднимите чистый инстанс MySQL версии 8.0+. Можно использовать локальный сервер или контейнер Docker.

<img width="715" height="224" alt="image" src="https://github.com/user-attachments/assets/4772e2b2-fd30-47b9-a271-6c47ce8ea345" />
<img width="715" height="268" alt="image" src="https://github.com/user-attachments/assets/07fa57b1-63df-4cce-b3e4-9bb18ce6f61f" />

1.2. Создайте учётную запись sys_temp. 

<img width="645" height="74" alt="image" src="https://github.com/user-attachments/assets/02015015-08fa-445a-aff7-98bdd5c8c341" />

1.3. Выполните запрос на получение списка пользователей в базе данных. (скриншот)

<img width="378" height="227" alt="image" src="https://github.com/user-attachments/assets/fa99afd3-10b2-4706-96e8-bf3005935558" />

1.4. Дайте все права для пользователя sys_temp. 

<img width="715" height="326" alt="image" src="https://github.com/user-attachments/assets/dc9e16d3-f251-4af2-bbd9-6432d4f1543b" />

1.5. Выполните запрос на получение списка прав для пользователя sys_temp. (скриншот)

<img width="1280" height="342" alt="image" src="https://github.com/user-attachments/assets/9d1b734e-2150-470a-99d9-ea63bce8123d" />

1.6. Переподключитесь к базе данных от имени sys_temp.

<img width="731" height="284" alt="image" src="https://github.com/user-attachments/assets/4dff97d5-49a6-4860-be12-6bc6545c940b" />

1.6. По ссылке https://downloads.mysql.com/docs/sakila-db.zip скачайте дамп базы данных.

<img width="1280" height="236" alt="image" src="https://github.com/user-attachments/assets/653f1e6a-d7ac-4b98-abbc-b075036316f7" />

1.7. Восстановите дамп в базу данных.

<img width="764" height="126" alt="image" src="https://github.com/user-attachments/assets/61b46d89-a480-4b25-9e00-c59c597d57a9" />

1.8. При работе в IDE сформируйте ER-диаграмму получившейся базы данных. При работе в командной строке используйте команду для получения всех таблиц базы данных. (скриншот)

<img width="712" height="878" alt="image" src="https://github.com/user-attachments/assets/bba4fc17-7c45-4529-8039-f20416df6da4" />


### Задание 2
<img width="637" height="480" alt="image" src="https://github.com/user-attachments/assets/be20eb2f-ef41-451f-a858-9cb44f9ba1ff" />
