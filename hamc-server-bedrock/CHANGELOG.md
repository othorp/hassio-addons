## 1.2.1.9

Update to latest builder

## 1.2.1.8

Add IPv4 hint for ICE connection

## 1.2.1.6

Enable NetherNet

## 1.2.1.5

Updated itzg/docker-minecraft-bedrock-server to 2026.12.0

## 1.2.1.4

Migrate to GitHub Container Registry

## 1.2.1.3

Updated itzg/docker-minecraft-bedrock-server to 2025.11.0

## 1.2.1.2

Updated itzg/docker-minecraft-bedrock-server to 2025.5.0

## 1.2.1.1

Updated itzg/docker-minecraft-bedrock-server to 2024.11.0

## 1.2.1

- Fix some config names by @felixstorm
- Fix send-command by @felixstorm

## 1.2.0

- Fixed native home assistant backups
- BREAKING CHANGE: Server data now stored at `/addon_configs/<slug>_hamc-bedrock`. The addon will attempt to migrate your data to the new location, but it is recommended to backup your `/addons/hamc-server-bedrock/data` folder before updating.

## 1.1.0

- Fixed HAOS option loading

## 1.0.3

- Fixed `SERVER_AUTHORITATIVE_MOVEMENT` option

## 1.0.2

- Add `ENABLE_LAN_VISIBILITY` option

## 1.0.1

- Set options to ENV variables automatically
- Change add-on name

## 1.0.0

- Initial release
