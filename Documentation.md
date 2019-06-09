# Требование к системе 
* ОС - строго Ubuntu 14.04 
* vCPU - не меньше 2 ядер 
* RAM - рекомендуется 1гб 
* 1гб свободного места на диске 
* Apache2.4, mysql-server, mysql-client, phpmyadmin, php5.5 
# Инструкция по установке на облачный сервер
* установить систему контроля версия git ($sudo apt-get install git) 
* установить apache2, mysql-server, mysql-client, phpmyadmin, php5.5 
* настроить phpmyadmin для apache и php 
* в папке проекта инициализировать пустой репозиторий ($git init) 
* выкачать свежую версию проекта с гитхаба($git pull https://github.com/v4str/vit.git) 
* перезагрузите Apache2 
# Описание api 
1. Регистрация - post запрос вида {username: str, password1:str, password2:str} save_user.php 
2. Авторизация - post запрос вида {username: str, password:str} check_user.php 
3. Добавление таска - post запрос вида {addMessage: str} на del.php 
4. Получение всех заданий - пустой post запрос на add_all.php