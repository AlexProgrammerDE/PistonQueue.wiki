# PistonQueue

A powerful and flexible queue system for Minecraft proxy servers, designed for anarchy servers, survival servers, and any server that needs to manage player flow.

## Features

- **Multi-proxy support** - Works with both BungeeCord and Velocity
- **Priority queues** - Configure multiple queue types (Regular, Priority, Veteran, etc.) with different speeds
- **Queue groups** - Route players to different target servers based on configuration
- **Shadow bans** - Silently punish players without them knowing (loop in queue, reduced chance, or kick)
- **Crash recovery** - Automatically re-queue players if the target server crashes
- **PlaceholderAPI support** - Display queue information anywhere on your server
- **PistonMOTD integration** - Show queue stats in your server list
- **Customizable messages** - Full control over all player-facing text
- **Tab list integration** - Show queue position in the player list header/footer

## Quick Start

1. **[Installation](Installation)** - Set up PistonQueue on your proxy and queue server
2. **[Configuration](Configuration)** - Customize the plugin to your needs
3. **[Commands & Permissions](Commands-and-Permissions)** - Learn the available commands

## Requirements

| Component | Requirement |
|-----------|-------------|
| Proxy | BungeeCord or Velocity |
| Queue Server | Spigot/Paper 1.8+ |
| Java | 17 or higher |

## Downloads

- [Modrinth](https://modrinth.com/plugin/pistonqueue)
- [SpigotMC](https://www.spigotmc.org/resources/83541/)
- [GitHub Releases](https://github.com/AlexProgrammerDE/PistonQueue/releases/)

## Support

[![PistonDev Discord](https://discord.com/api/guilds/739784741124833301/widget.png?style=banner2)](https://discord.gg/CDrcxzH)

## Gallery

### Queue Position in Tab List
![Tab list showing queue position](https://media.discordapp.net/attachments/561631290382876686/751536501405384895/unknown.png)

### Server List Integration
![Server ping with version](https://github.com/AlexProgrammerDE/PistonQueue/raw/main/images/players.png)
