Приглашаю русскоязычных пользователей к нам в сообщество [Just4Fun Community](https://dis.just4fun.com.ru/)

## Установка готовой сборки
1. Выберите готовую сборку со [страницы релизов](https://github.com/Stairdeck/discordMBM/releases)
2. Разместите исполняемый файл в удобном для Вас месте
3. Настройте конфигурационный файл(инструкция ниже)
4. (Для ОС Linux) Не забудьте сделать бинарный файл исполняемым ```$ sudo chmod +x discordMBM```
5. Запустите

## Из исходников
1. ```$ go get```
2. ```$ go build -ldflags "-s -w" -o discordMBM main.go```

## Создание сервиса (ОС Linux)
1. ```$ sudo nano /etc/systemd/system/discordmbm.service```
2. Вставьте текст ниже, измените ```WorkingDirecory``` на папку, в которой содержится исполняемый файл, таким же образом измените ```ExecStart``` , не забудьте про имя исполняемого файла в последнем случае, а также про имя пользователя, от имени которого будет запускаться на строке User=user
```
[Unit]
Description=DiscordMBM
After=network.target

[Service]
Type=simple
WorkingDirectory=/home/usr/discordMBM
ExecStart=/home/usr/discordMBM/discordMBM
Restart=always
User=user

[Install]
WantedBy=multi-user.target
```
3. Ctrl+O чтобы сохранить
4. ```$ sudo systemctl daemon-reload ```
5. ```$ sudo systemctl enable discordmbm.service```
6. ```$ sudo service discordmbm start```
7. ```$ sudo service discordmbm status``` чтобы проверить работу сервиса

# Конфигурация
1. Переименуйте ```config.example.yml``` на ```config.yml```]
2. Отредактируйте ```config.yml``` по образцу ниже


```yaml
logger: false # Выводить ли в лог дополнительную информацию
scpslConfig: # Конфиг для SCP:SL. Необходимо заполнить в том случае, если у Вас есть хотя бы один сервер SCP:SL
  accountID: 123 # ID аккаунта, можно найти тут: https://servers.scpslgame.com/ (Кликните по СВОЕМУ серверу, там будет AccountID)
  APIKey: "SecretKey" # Введите !api в консоли Вашего scp:sl сервера
  refreshDelay: 30 # Время обновления и запроса к Nortwood API. Не выставляйте слишком низкие значения, а то забанят
servers: # Сектор для игровых серверов, может быть сколько угодно. На 1 сервер 1 дискорд бот
  scpclassic: # Уникальное имя для сервера, какое - не имеет значение
    name: "SCP:SL Classic" # Имя Вашего сервера, будет отображаться в логах
    game: "scpsl" # Тип сервера, из доступных: scpsl, source (CS:GO, TF2 и.т.п.), mc, 7d2d, ut3
    botToken: "SecretToken" # Токен бота Discord
    botID: "1234" # ID бота дискорд
    enabled: true # Включить бота и мониторинг, false - выключить
    info: # Дополнительная информация о сервере, для каждого типа нужны свои данные
      serverID: 55000 # Для SCP:SL необходим serverID, можно найти тут: https://servers.scpslgame.com/ (по аналогии с AccountID, только serverID)
  csgoclassic:
    name: "CS:GO Classic"
    game: "source"
    botToken: "SecretToken"
    botID: "1234"
    refreshDelay: 30 # Время обновления статуса онлайна
    enabled: true
    info: # Для серверов на Source нужны ip и mapInfo
      ip: "127.0.0.1:27015" # Source server ip with port
      mapInfo: true # Если значение true, бот будет отображать также текущую карту. Пример: 0/20 on de_dust2
  minecraft:
    name: "Minecraft Hardcore"
    game: "mc"
    botToken: "SecretToken"
    botID: "1234"
    refreshDelay: 30
    enabled: true
    info: # Для Minecraft ip и maxPlayers(кол-во слотов)
      ip: "127.0.0.1:25565" # IP и порт
      maxPlayers: 20
  7d2d:
    name: "7Days"
    game: "7d2d"
    botToken: "SecretToken"
    botID: "1234"
    refreshDelay: 30
    enabled: true
    info: # Для серверов 7 Days To Die telnetIP, telnetPassword, maxPlayers
      telnetIP: "192.168.228.69:8081" # TELNET IP и порт. Советую защитить сервис TELNET фаерволлом
      telnetPassword: "CHANGEME" # TELNET пароль
      maxPlayers: 32 # Кол-во слотов
  ut3:
    name: "Unreal Tournament 3"
    game: "ut3"
    botToken: "SecretToken"
    botID: "1234"
    refreshDelay: 30
    enabled: true
    info: # Для серверов на Unreal Engine 3 ip
      ip: "127.0.0.1:123" # IP и порт
```

## Доступные типы игр
**!!! Каждый тип требует свою секцию ```info``` в файле конфигурации. Примеры в ```config.example.yml```**
| Option | Game |
| ------ | ------ |
| ```scpsl``` | SCP: Secret Laboratory | 
| ```source``` | For source servers, для примера CS:GO, TF2 и.т.п. |
| ```mc``` | Minecraft | 
| ```7d2d``` | 7 Days To Die |
| ```ut3``` | Для серверов на Unreal Engine 3 |