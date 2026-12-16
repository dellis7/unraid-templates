# Unraid templates by dellis7

[Myth of Grit template](templates/mythofgrit.xml) · [Docker Hub](https://hub.docker.com/r/dellis7/docker-mythofgrit) · [Launcher source](https://github.com/dellis7/docker-mythofgrit)

## Myth of Grit

Run a Minecraft 1.21.1 server with NeoForge and Java 21 on Linux x86-64. The container downloads the [Myth of Grit server pack by ZeIron](https://www.curseforge.com/minecraft/modpacks/myth-of-grit) on first start. Players need the matching client modpack.

### Install on Unraid

Once listed in Community Applications, search for **Myth of Grit** under Apps and select **MythOfGrit-Server**. For a manual install, save the [raw XML](https://raw.githubusercontent.com/dellis7/unraid-templates/main/templates/mythofgrit.xml) as a new file named `my-MythOfGrit-Server.xml` in `/boot/config/plugins/dockerMan/templates-user/` and select it under **Docker → Add Container**. Keep any existing customized template.

1. Choose a dedicated appdata directory writable by UID 99 and GID 100. The default is `/mnt/user/appdata/mythofgrit`. Never share the directory with another server.
2. Enter your own [CurseForge API key](https://console.curseforge.com). Set **Accept EULA** to true only if you agree to the [Minecraft EULA](https://aka.ms/MinecraftEULA).
3. Choose **beta** for the latest eligible beta or release, or **stable** for releases only. Choose before the first start because the launcher blocks automatic downgrades.
4. Check the host port and memory. The default port is TCP 25565. Change the host port if it is already taken. The default JVM options allow an 8 GiB heap. Leave additional memory for Java, other containers and Unraid.
5. Apply and watch the container log for Minecraft’s `Done` message. Connect using the Unraid host address and mapped port. This game server has no web interface.

### Operations

- The launcher checks for pack updates at startup. Stop and back up the complete appdata folder before upgrades. Updates replace pack-managed mods and may overwrite matching config files.
- Under advanced settings, disable **Automatic Updates** to reuse a complete installation. Leave **NeoForge Version** blank for automatic detection. Allow extra disk space for the downloaded ZIP and staged installation.
- Online mode is enabled. For a private game, enable the whitelist and enter comma-separated account names. Operators receive level 4 privileges. Removing names from these fields does not revoke existing access.
- Update the Docker image through Unraid to get launcher changes. See the [launcher guide](https://github.com/dellis7/docker-mythofgrit#updates-and-recovery) for recovery steps.

## Support

[Report template or install form problems](https://github.com/dellis7/unraid-templates/issues) or [report launcher and update problems](https://github.com/dellis7/docker-mythofgrit/issues). Include your Unraid version, pack version, selected channel and relevant redacted logs. Never attach your saved Unraid XML, API keys, private addresses or tokens.

## Credits and license

The template builds on [PaddyZockt’s All the Mods 10 template](https://github.com/PaddyZockt/unraid-templates/blob/main/templates/allthemods10.xml). The [MIT license](LICENSE) covers the template repository. The modpack, linked artwork and Minecraft belong to their respective owners. This community project is independent of the modpack authors, Mojang, CurseForge and Unraid.
