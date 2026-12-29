# Donkey Kong Bananza Online: Server

The server for [Donkey Kong Bananza Online](https://github.com/paulus88/Donkey-Kong-Bananza-Online), for up to 8 players. Only the host needs it.

## Start

Download the file for your system from [Releases](https://github.com/paulus88/Donkey-Kong-Bananza-Online-Server/releases).

**Windows:** open `Server.exe`.

**Linux (x64):**

```
tar -xzf BananzaServer-linux-x64.tar.gz
./Server
```

## Let others join

- **Same network:** the others enter the address that the server shows, for example `192.168.1.20`.
- **Over the internet:** open **UDP port 26950** in the host's router (port forwarding to the host PC). The others enter the host's **public IPv4 address**. Some internet providers do not give you one; then this way does not work.
- **On the host's own PC:** `127.0.0.1`.

If a firewall asks, allow the server.

## Settings and commands

`settings.json` appears next to the server on the first start. There you can change the port, the number of players and the ban list. With another port, players enter `address:port`.

Type `help` in the server window for all commands, for example `list`, `kick <name>`, `ban <name>` and `exit`.

The server forgets shared holes and finds when it is closed.

Unofficial fan project, not affiliated with Nintendo.

Copyright (c) 2026 paulus88. All rights reserved.

- Free to download and use for personal, non-commercial gameplay.
- Do not reupload or redistribute these files on other websites without permission.
- The source code is currently closed source.
