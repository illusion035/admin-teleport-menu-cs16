# CS 1.6 Admin Teleport Menu – AMXX Plugin

**English** | [Български](README.bg.md)

Teleport to any player or bring them to you from one menu, then send everybody back with one click. Made for admins of Counter-Strike 1.6 servers.

**Free, with the source code (`.sma`) included.**

<p align="center">
  <a href="https://codestrike.store/resource/amxx-admin-teleport-menu"><img src="https://img.shields.io/badge/Download-Free%20on%20CodeStrike.STORE-2563EB?style=for-the-badge" alt="Download for free on CodeStrike.STORE"></a>
  <img src="https://img.shields.io/badge/AMX%20Mod%20X-1.8.2%2B-22C55E?style=for-the-badge" alt="AMX Mod X 1.8.2 or newer">
  <img src="https://img.shields.io/badge/Version-1.0.0-8B5CF6?style=for-the-badge" alt="Version 1.0.0">
</p>

<p align="center">
  <a href="https://codestrike.store/resource/amxx-admin-teleport-menu"><img src="https://codestrike.store/uploads/resources/amxx-admin-teleport-menu_1768829339.png" alt="Admin Teleport Menu plugin" width="640"></a>
</p>

> This repository holds the documentation only. The plugin files are on the [product page](https://codestrike.store/resource/amxx-admin-teleport-menu); the download is free and needs a free account.

---

## ✨ Features

- **Teleport to a player** – finds a safe spot next to them
- **Bring a player** to where you are
- **Return** – puts you or the player back in the exact previous place
- **Keeps the angles, the speed and the crouch**, so nobody gets stuck in a vent
- **Ghost mode** – for 2 seconds after a teleport, players can pass through each other
- **Safety checks** – skips bots and checks that the player is alive

## 📸 Screenshots

| Main menu | Choose a player |
|:---:|:---:|
| ![Teleport menu](https://codestrike.store/uploads/resources/amxx-admin-teleport-menu_gallery_0_1768829340.png) | ![Player list](https://codestrike.store/uploads/resources/amxx-admin-teleport-menu_gallery_3_1768829340.png) |

![Chat messages after a teleport](https://codestrike.store/uploads/resources/amxx-admin-teleport-menu_gallery_6_1768829340.png)

## 📋 Requirements

- AMX Mod X **1.8.2 or newer**
- Modules `fakemeta` and `hamsandwich`

## 🚀 Installation

1. [Download the plugin](https://codestrike.store/resource/amxx-admin-teleport-menu)
2. Compile `admin_teleport_menu.sma` and upload `admin_teleport_menu.amxx` to `addons/amxmodx/plugins/`
3. Add `admin_teleport_menu.amxx` to `addons/amxmodx/configs/plugins.ini`
4. Restart the server or change the map

## 🎮 Use

| Command or setting | What it does |
|---|---|
| `/tp` in chat | Opens the menu; needs the `ADMIN_BAN` flag |
| `tp_nocollision_on_return` | Ghost mode after a teleport: `1` on (default), `0` off |

Ghost mode is not a noclip: walls and objects still stop the player.

## 🔗 Links

- [Download and full documentation](https://codestrike.store/resource/amxx-admin-teleport-menu)
- [More CS 1.6 plugins](https://codestrike.store/resources/cs16-amxx-plugins)

Made by **illusion @ [CodeStrike.STORE](https://codestrike.store)**
