# Download
You can download the plugin off <a href="https://www.spigotmc.org/resources/xerabungeequeue.83541/">SpigotMC</a> 
# Setup
Put the plugin your BungeeCord's plugins folder.
Once you have done this you need to modify your BungeeCord config.yml
# BungeeCord Config for a premium server
**Make sure to remove cubebuilder_ on the admin group and replace it with your username!**
```listeners:
- query_port: 25577
  motd: '&1Another Bungee server'
  tab_list: GLOBAL_PING
  query_enabled: true
  proxy_protocol: false
  forced_hosts:
    example.com: main
  ping_passthrough: false
  priorities:
  - main
  bind_local_address: true
  host: 0.0.0.0:25577
  max_players: 9999
  tab_size: 60
  force_default_server: true
remote_ping_cache: -1
network_compression_threshold: 256
permissions:
  default:
  - bungeecord.command.list
  - bungeecord.command.server
  admin:
  - bungeecord.command.alert
  - bungeecord.command.end
  - bungeecord.command.ip
  - bungeecord.command.reload
log_pings: true
connection_throttle_limit: 100000
server_connect_timeout: 5000
timeout: 30000
stats: fd7147ea-d904-494b-85d8-c74b3c8ea79d
player_limit: -1
ip_forward: true
groups:
  cubebuilder_:
  - admin
remote_ping_timeout: 5000
connection_throttle: 4000
log_commands: false
prevent_proxy_connections: false
online_mode: true
forge_support: true
disabled_commands:
- disabledcommandhere
servers:
  main:
    motd: '&1Just another Waterfall - Forced Host'
    address: 127.0.0.1:25565
    restricted: true
  queue:
    motd: queue
    address: 127.0.0.1:25566
    restricted: true

```
# BungeeCord config for a cracked server
**Make sure to remove cubebuilder_ on the admin group and replace it with your username!**
```
listeners:
- query_port: 25577
  motd: '&1Another Bungee server'
  tab_list: GLOBAL_PING
  query_enabled: true
  proxy_protocol: false
  forced_hosts:
    pvp.5b5t.ga: pvp
    5b5tpvp.cf: pvp
  ping_passthrough: false
  priorities:
  - auth
  bind_local_address: true
  host: 0.0.0.0:25577
  max_players: 9999
  tab_size: 60
  force_default_server: true
remote_ping_cache: -1
network_compression_threshold: 256
permissions:
  default:
  - bungeecord.command.list
  - bungeecord.command.server
  admin:
  - bungeecord.command.alert
  - bungeecord.command.end
  - bungeecord.command.ip
  - bungeecord.command.reload
log_pings: true
connection_throttle_limit: 100000
server_connect_timeout: 5000
timeout: 30000
stats: fd7147ea-d904-494b-85d8-c74b3c8ea79d
player_limit: -1
ip_forward: true
groups:
  cubebuilder_:
  - admin
remote_ping_timeout: 5000
connection_throttle: 4000
log_commands: false
prevent_proxy_connections: false
online_mode: false
forge_support: true
disabled_commands:
- disabledcommandhere
servers:
  auth:
    motd: d
    address: 127.0.0.1:25569
    restricted: true
  5b5t:
    motd: '&1Just another Waterfall - Forced Host'
    address: 127.0.0.1:25560
    restricted: true
  queue:
    motd: queuue
    address: 127.0.0.1:25553
    restricted: true
```


