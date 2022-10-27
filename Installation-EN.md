## From releases
1. Select release for your OS and download it from [releases page](https://github.com/Stairdeck/discordMBM/releases)
2. Place binary with config in some place on your system
3. Configure it (see Configuration below)
4. (For linux) Don't forget to make the binary executable ```$ sudo chmod +x discordMBM```
5. Run it

## From sources
1. ```$ go get```
2. ```$ go build -ldflags "-s -w" -o discordMBM main.go```

## Making service (Linux)
1. ```$ sudo nano /etc/systemd/system/discordmbm.service```
2. Paste text below and change ```WorkingDirecory``` to path where you placed binary, also change ```ExecStart``` the same way, don't forget binary name and username from which name binary will be executed at User=user 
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
3. Ctrl+O to save
4. ```$ sudo systemctl daemon-reload ```
5. ```$ sudo systemctl enable discordmbm.service```
6. ```$ sudo service discordmbm start```
7. ```$ sudo service discordmbm status``` to check

# Configuration
1. Rename ```config.example.yml``` to ```config.yml```]
2. Edit ```config.yml``` by example


```yaml
logger: false # Additional log info
scpslConfig: # SCP:SL Config sector. Optional, need to fill if you have at least 1 scp:sl server in servers section
  accountID: 123 # Your account ID, can be found here: https://servers.scpslgame.com/ (click on your server to expand)
  APIKey: "SecretKey" # Type !api in your scp:sl server console
  refreshDelay: 30 # Time of delay of api requests in seconds, do not set low value or you will be banned from Northwood api
servers: # Servers sector, you can have any amount of it, 1 server per 1 discord bot
  scpclassic: # Unique name, doesn't matter which one
    name: "SCP:SL Classic" # Name of your server, for log purposes
    game: "scpsl" # Type of game, available: scpsl, source (CS:GO, TF2 etc.), mc, 7d2d, ut3
    botToken: "SecretToken" # Discord bot token
    botID: "1234" # Discord bot ID
    enabled: true # true - enable server and bot, false - disable
    info: # Additional info for monitoring
      serverID: 55000 # For SCP:SL needed serverID, can be found here: https://servers.scpslgame.com/ (click on your server to expand)
  csgoclassic:
    name: "CS:GO Classic"
    game: "source"
    botToken: "SecretToken"
    botID: "1234"
    enabled: true
    refreshDelay: 30 # Refresh delay to server request and bot online update
    info: # For Source servers ip and mapInfo required
      ip: "127.0.0.1:27015" # Source server ip with port
      mapInfo: true # If true, bot will show online and current map. Example: 0/20 on de_dust2
  minecraft:
    name: "Minecraft Hardcore"
    game: "mc"
    botToken: "SecretToken"
    botID: "1234"
    refreshDelay: 30
    enabled: true
    info: # For Minecraft servers ip and maxPlayers required
      ip: "127.0.0.1:25565" # Server ip with port
      maxPlayers: 20
  7d2d:
    name: "7Days"
    game: "7d2d"
    botToken: "SecretToken"
    botID: "1234"
    enabled: true
    refreshDelay: 30
    info: # For 7D2D servers telnetIP, telnetPassword and maxPlayers required
      telnetIP: "192.168.228.69:8081" # TELNET IP with port. Recommend you to protect telnet service with firewall rules
      telnetPassword: "CHANGEME" # TELNET password
      maxPlayers: 32
  ut3:
    name: "Unreal Tournament 3"
    game: "ut3"
    botToken: "SecretToken"
    botID: "1234"
    enabled: true
    refreshDelay: 30
    info: # For UT3 servers ip required
      ip: "127.0.0.1:123" # Server ip with port
```

## Avaible game types
**!!! Each of game type requires different properties in ```info``` section of config. See ```config.example.yml```**
| Option | Game |
| ------ | ------ |
| ```scpsl``` | SCP: Secret Laboratory | 
| ```source``` | For source servers, for example CS:GO, TF2 etc. |
| ```mc``` | Minecraft | 
| ```7d2d``` | 7 Days To Die |
| ```ut3``` | For game servers on Unreal Engine 3 |