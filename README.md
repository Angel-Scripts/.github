<div align="center">

<img src="https://angel-scripts.com/docs/logo.png" alt="Angel Scripts" width="120" />

# Angel Scripts

**FiveM resources for roleplay servers. One design, one library, every framework.**

[Website](https://angel-scripts.com/) · [Documentation](https://angel-scripts.com/docs/) · [Discord](https://angel-scripts.com/discord) · [Store](https://store.angel-scripts.com/)

</div>

---

## What We Build

Angel Scripts are FiveM resources for **ESX Legacy**, **QBCore** and **Qbox**. Every script talks to your framework through our shared library `angel_lib`, so you install them without any framework-specific setup.

| Resource | Description |
|---|---|
| [**Angel Lib**](https://angel-scripts.com/docs/scripts/angel_lib/introduction) | Shared library and framework bridge, required by all Angel Scripts |
| [**Angel Notify**](https://angel-scripts.com/docs/scripts/notify/introduction) | Notifications, progress bars and text UI; can replace the ESX, QBCore and Qbox defaults |
| [**Angel HUD**](https://angel-scripts.com/docs/scripts/hud/introduction) | Player status, stress system, vehicle HUD with seatbelt and cruise control, compass and minimap |
| [**Angel Identity**](https://angel-scripts.com/docs/scripts/identity/introduction) | Character registration on first join |
| [**Angel Loading Screen**](https://angel-scripts.com/docs/scripts/loadingscreen/introduction) | Real loading progress, music, tips, rules, team and social links |
| [**Angel Pause Menu**](https://angel-scripts.com/docs/scripts/pausemenu/introduction) | Custom pause menu on ESC and P with player card, rules, links and settings |
| [**Angel Garage**](https://angel-scripts.com/docs/scripts/garage/introduction) | Garages for cars, boats and aircraft, plus job and gang garages |

## Why Angel Scripts

- **Framework-independent:** the same script runs on ESX Legacy, QBCore and Qbox. `angel_lib` handles the differences.
- **One look:** all interfaces share one design system. Change your brand colour once in `angel_lib/web/theme-custom.css`, and every Angel Script follows.
- **Server-authoritative:** callbacks are rate-limited, inputs are validated on the server, and suspicious requests are logged.
- **Lightweight:** no permanent loops while idle; most scripts sit at 0.00 ms in resmon.
- **No SQL imports:** every script creates and updates its own tables on start.
- **German and English** included, switchable via `setr ox:locale`.

## Getting Started

```cfg
ensure oxmysql
ensure ox_lib
ensure es_extended        # or qb-core / qbx_core
ensure angel_lib
ensure angel_notify       # optional, right after angel_lib
# ...your other Angel Scripts
```

Step-by-step guides for every resource are in the [documentation](https://angel-scripts.com/docs/getting-started), in English and German.

## Support

Questions, bug reports or feature requests: join our [Discord](https://angel-scripts.com/discord).
All resources are available in our [Tebex Store](https://store.angel-scripts.com/).

---

<details>
<summary><b>🇩🇪 Deutsch</b></summary>

<br>

**Angel Scripts** sind FiveM-Resources für Roleplay-Server auf **ESX Legacy**, **QBCore** und **Qbox**. Alle Scripts laufen über unsere gemeinsame Bibliothek `angel_lib`. Du musst sie deshalb nicht an dein Framework anpassen.

- **Ein Design** für alle Oberflächen, die Markenfarbe stellst du einmal zentral ein.
- **Sicher:** Rate-Limits, Prüfung auf dem Server und Security-Logs.
- **Sparsam:** keine Dauerschleifen im Leerlauf.
- **Kein SQL-Import:** Jedes Script legt seine Tabellen selbst an.
- **Deutsch und Englisch** sind enthalten.

Anleitungen zu allen Resources findest du in der [Dokumentation](https://angel-scripts.com/docs/de/), Hilfe bekommst du auf unserem [Discord](https://angel-scripts.com/discord).

</details>
