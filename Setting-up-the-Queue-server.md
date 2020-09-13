## Getting started
You need to download XeraBungeeQueue and put it on your Spigot/Paper server **REMEMBER** This is for your queue server NOT the main server. If you haven't setup the proxy please do so before doing this. <a href="https://github.com/XeraPlugins/XeraBungeeQueue/wiki/Setting-up-your-Proxy">Proxy Setup</a>.

## Recommended plugins for your Queue Server.
A permission plugin like [PermissionsEx](https://github.com/PEXPlugins/PermissionsEx) or [LuckPerms](https://github.com/lucko/LuckPerms) This is so you 
if you have operator status you can override the queue movement and restrictions with the permissions queue.admin
can give players priority queue permissions.

Anticheat: [NoCheatPlus](https://www.spigotmc.org/resources/nocheatplus.26/) (Because the players might try to exploit the server while waiting in queue)

## Recommended RAM
1GB or 2GB is good enough depending how much players your server has.

## Playable Queue Server
A playable queue is not recommended as this causes issues and may make your server lag or have high CPU usage and possibly make the queue crash. We will not provide support if you make a "playable queue server" since this causes too much issues. We strongly recommend you to use XeraBungeeQueue to force people to the end and hide all players.

## Premade empty end world
We will soon provide an empty end world for your Queue server that has no Ender Dragon or the End Island and this will stop most lag issues with your queue.

## XeraBungeeQueue Config for your Spigot/Paper server.
```YAML
## XeraBungeeQueue V1.0.0
## Note - Operators and users with the permission "queue.admin" will be excluded from restrictions. ##

forceLocation: true # Force the user to remain in a certain location.

forcedWorldName: "world_the_end" # the name of the world to force the user to remain in
forcedX: 0 # the coordinates that the user must remain at.
forcedY: 10000
forcedZ: 0

hidePlayers: true # Hide players from each other so that it looks like every user is alone in the world. This will also disable join/leave messages.
restrictMovement: true # Prevent players from moving.
forceGamemode: true # Force players to remain in a single gamemode
forcedGamemode: "spectator" # The gamemode to force players to remain in.
disableChat: true # Don't allow players to chat
disableCmd: true # Don't allow commands
```