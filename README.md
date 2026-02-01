# Домашнее задание к занятию «Репликация и масштабирование. Часть 1» - `Щербак С.А.`
   
---

### Задание 1

`Master-Slave направлен на масштабирование чтения и бэкап, где запись идет только на один сервер. Master-Master обеспечивает высокую доступность и запись на оба узла.`


### Задание 2

`1 - Разворачиваем инстансы в docker:`
```
docker run -d --name mysql_master -p 3307:3306 -e MYSQL_ROOT_PASSWORD=secret -d mysql:8.4

docker run -d --name mysql_slave -p 3308:3306 -e MYSQL_ROOT_PASSWORD=secret -d mysql:8.4

docker network create replication

docker network connect replication mysql_master 

docker network connect replication mysql_slave
```
![Screenshot_01_01](https://github.com/Astorat/homework-12_06/blob/main/Screenshots/Screenshot_01_01.png)

`2 - Вносим изменения в файл my.cnf на мастере:`
```
log_bin
server_id=1
mysql_native_password=ON
```
![Screenshot_01_01](https://github.com/Astorat/homework-12_06/blob/main/Screenshots/Screenshot_01_02.png)

`3 - Вносим изменения в файл my.cnf на слейве:`
```
server_id=2
read_only=ON
mysql_native_password=ON
```
![Screenshot_01_01](https://github.com/Astorat/homework-12_06/blob/main/Screenshots/Screenshot_01_03.png)

`4 - Создаем пользователя на мастере и даем ему привилегии:`
```
CREATE USER 'repl'@'%' IDENTIFIED WITH mysql_native_password BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%’;
FLUSH PRIVILEGES;
```
![Screenshot_01_01](https://github.com/Astorat/homework-12_06/blob/main/Screenshots/Screenshot_01_04.png)

`5 - Подключаем реплику на слейве:`
```
CHANGE REPLICATION SOURCE TO SOURCE_HOST='mysql_master', SOURCE_USER='repl', SOURCE_PASSWORD='password', RELAY_LOG_POS=828;
START REPLICA;
SHOW REPLICA STATUS \G;
```
![Screenshot_01_01](https://github.com/Astorat/homework-12_06/blob/main/Screenshots/Screenshot_01_05.png)

`6 - Проверяем работу репликации: Создаем БД Test на мастере, и видим, что она появилась на слейве.`

![Screenshot_01_01](https://github.com/Astorat/homework-12_06/blob/main/Screenshots/Screenshot_01_06.png)

---

