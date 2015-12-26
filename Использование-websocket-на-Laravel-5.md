## Необходимо
* redis
* node
* socket.io
* немножко усилий...

## Установка

Для того чтобы работало динамическое обновление всего и вся, т.е. вебсокеты нужно сделать каждому следующие манипуляции (брал отсюда, [laravel-5-and-socket-io-tutorial](https://www.codetutorial.io/laravel-5-and-socket-io-tutorial/):
* Ну естественно pull последних изменений ветки master и делаем composer update.
* Скачиваем [redis](http://redis.io/download). Если Windows, то следует качать zip архив [отсюда](https://github.com/MSOpenTech/redis/releases).
* Запускаем redis. Если скачан архив для Windows, то просто запустить redis-server.exe и redis-cli.exe (клиент для проверки - если написать в консоль ping, должно прийти pong - значит работает).
* Устанавливаем node.js и пакет менеджер npm, это не больно - куча инструкций. Если Windows, то к примеру, [http://blog.teamtreehouse.com/install-node-js-npm-windows](http://blog.teamtreehouse.com/install-node-js-npm-windows), [https://www.npmjs.com/package/npm](https://www.npmjs.com/package/npm).
* В корне проекта скачиваем nodejs пакеты - npm install --save
* Переходим в папку /server/ и запускаем в консоле node server.js
* Все теперь маленький сервер на порте 8080. Он отлавливает коннекты веб-сокетов браузера по каналам и рассылает им данные через redis.

## Использование.

### PHP
```
$redis = LRedis::connection();
$redis->publish('message', Request::input('message'));
```
### JS
```
var socket = io.connect('http://localhost:8890');
socket.on('message', function (data) {
            $( "#messages" ).append( "<p>"+data+"</p>" );
          });
```
Пример использования есть `/resources/views/layout/master_header.php` - клиентский код Js для получения сообщений, `/Events/Listners/GameListner.php` - код для отправки сообщений на каналы.