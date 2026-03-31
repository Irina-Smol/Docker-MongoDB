# Docker-MongoDB

Технологии реализации распределенных информационных систем

1. Создать виртуальную машину с ОС Linux.
2. Установить docker.
3. С помощью docker поднять три контейнера с MongoDB и 1 контейнер с mongo - express.
4. Настроить репликацию по схеме мастер нода- вторичная нода- нода арбитр.
5. Создать тестовую таблицу и внести в нее запись.
6. Убедиться что репликация прошла успешно.


- все контейнеры (остановленные тоже)
sudo docker ps -a
- запустить их заново
sudo docker start mongo1 mongo2 mongo3 mongo-express
- проверить работу
sudo docker ps
- репликация (показаны PRIMARY, SECONDARY и ARBITER)
sudo docker exec -it mongo1 mongo
- смотрим данные
use testdb
db.students.find().pretty()
- смотрим репликацию
Exit -выйти из PRIMARY
sudo docker exec -it mongo2 mongo -подключиться к SECONDARY
rs.secondaryOk()

use testdb
db.students.find().pretty()
данные реплицируются с primary на secondary

в браузере: http://localhost:8081 
