<div align="center">

<img
  src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:080B1C,35:21104D,70:174A78,100:080B1C&text=RAIDOUDOU&fontColor=EAF2FF&fontSize=52&fontAlignY=38&desc=Raidtech%20%C2%B7%20France&descAlignY=60&descSize=15&animation=twinkling"
  width="100%"
  alt="RAIDOUDOU banner"
/>

I build free, open-source Windows tools for gamers: a clip recorder, a Discord presence for Star Citizen,<br/>
and a control hub for the CORSAIR XENEON EDGE touchscreen.

</div>

## 🎬 [CaptUwUred](https://github.com/raidoudou/captuwured)

**Your best moments, saved after they happen.** A lightweight game clip recorder for Windows.

It keeps the last 30 seconds of your game in memory (you can change the length): press `Alt+F10` and they become an MP4. Encoding runs on your graphics card, and nothing is injected into the game. Made on AMD; NVIDIA and Intel support is experimental.

- Up to five separate audio tracks per clip (game, Discord, mic…)
- A library sorted by game, a non-destructive editor, high-res screenshots
- A recap of each evening, week, month or year of play, to share as an image, a video or a GIF
- "Copy for Discord" that fits the upload limit, plus Fireshare, catbox and ShareX uploaders
- A signed add-on store ([captuwured-addons](https://github.com/raidoudou/captuwured-addons))

<a href="https://github.com/raidoudou/captuwured/releases/latest"><img src="https://img.shields.io/github/v/release/raidoudou/captuwured?label=download&style=flat-square&color=D9667A" alt="Download CaptUwUred"/></a>
<img src="https://img.shields.io/badge/Rust-182A4A?style=flat-square&logo=rust&logoColor=9BCBFF" alt="Rust"/>
<img src="https://img.shields.io/badge/GPL--3.0-182A4A?style=flat-square" alt="GPL-3.0"/>

## 🚀 [Star Citizen RPC](https://github.com/raidoudou/star-citizen-rpc)

**Discord Rich Presence for Star Citizen.** Shows what you're doing in the 'verse on your Discord profile, read from `Game.log` and local game telemetry. It does not read game memory or inject anything.

- Where you are, your ship and your post aboard, quantum travel with a countdown, mining, salvage, combat, contracts
- Privacy profiles, including a Discreet one against stream sniping
- A live preview of the card, a recap of your last session, light and dark themes

<a href="https://github.com/raidoudou/star-citizen-rpc/releases/latest"><img src="https://img.shields.io/github/v/release/raidoudou/star-citizen-rpc?label=download&style=flat-square&color=4A8FD9" alt="Download Star Citizen RPC"/></a>
<img src="https://img.shields.io/badge/Rust-182A4A?style=flat-square&logo=rust&logoColor=9BCBFF" alt="Rust"/>

## 🖐️ [Raidtech Edge](https://github.com/raidoudou/raidtech-edge)

**Turns the CORSAIR XENEON EDGE into a touch control hub**, with or without iCUE. Features come as installable modules called "Edges":

| Edge | What it does |
| --- | --- |
| **[EdgeCord](https://github.com/raidoudou/edgecord)** | Discord by touch: mute/deafen, voice channels, chat, DMs, soundboard |
| **[EdgeStart](https://github.com/raidoudou/edgestart)** | Your installed PC games from 14 launchers (Steam, Epic, GOG, Xbox…) with covers, playtime and a Play button |
| **[RaiderFlare](https://github.com/raidoudou/raiderflare)** | ARC Raiders companion: raid stats, quick keys, emotes, map conditions. Add-on: [FlareSync](https://github.com/raidoudou/raiderflare#add-on-flaresync), your ArcTracker account |
| **[CockpitSwap](https://github.com/raidoudou/cockpitswap)** | Star Citizen: hands the screen to Spooner Systems, and back with a swipe |
| **[DiverLink](https://github.com/raidoudou/diverlink)** | Helldivers 2's Galactic War: Major Order, contested planets, dispatches |
| **[EdgeFin](https://github.com/raidoudou/edgefin)** | Your Jellyfin library, player and remote. Add-on: [MPV Shim](https://github.com/raidoudou/edgefin#add-on-mpv-shim), to drive Jellyfin MPV Shim on the PC |

The module store lives in [raidtech-edge-modules](https://github.com/raidoudou/raidtech-edge-modules).

<a href="https://github.com/raidoudou/raidtech-edge/releases/latest"><img src="https://img.shields.io/github/v/release/raidoudou/raidtech-edge?label=download&style=flat-square&color=6A5AD9" alt="Download Raidtech Edge"/></a>
<a href="https://raidoudou.github.io/raidtech-edge/"><img src="https://img.shields.io/badge/website-182A4A?style=flat-square&logo=github&logoColor=9BCBFF" alt="Raidtech Edge website"/></a>
<img src="https://img.shields.io/badge/TypeScript-182A4A?style=flat-square&logo=typescript&logoColor=9BCBFF" alt="TypeScript"/>

---

<details>
<summary><b>Other projects</b></summary>

<br/>

- **[raidtech-hub](https://github.com/raidoudou/raidtech-hub)** · Dashboard for self-hosted services, based on Honey
- **[ghost-hub](https://github.com/raidoudou/ghost-hub)** · Fork of Raidtech Hub with web page hosting and customization from the interface
- **[raidtech-discord-bot](https://github.com/raidoudou/raidtech-discord-bot)** · Modular Discord bot for self-hosted services (Uptime Kuma, Seerr, Jellyfin)
- **[raidtech-calendar](https://github.com/raidoudou/raidtech-calendar)** · Calendar of upcoming movies and episodes, from Seerr and Jellyfin
- **[raidtech-organizer](https://github.com/raidoudou/raidtech-organizer)** · Sorts downloads into Jellyfin libraries (movies, series, anime)
- **[raidtech-jellyfin-css](https://github.com/raidoudou/raidtech-jellyfin-css)** · My Jellyfin theme
- **[raidtech-rpc](https://github.com/raidoudou/raidtech-rpc)** · Server-side Discord Rich Presence for Jellyfin
- **[raidtech-home-manager](https://github.com/raidoudou/raidtech-home-manager)** · Jellyfin plugin to manage users' home sections (early development)

</details>

<div align="center">

<img src="https://skillicons.dev/icons?i=rust,ts,js,cpp,py,nodejs,docker,linux&theme=dark" alt="Rust, TypeScript, JavaScript, C++, Python, Node.js, Docker, Linux"/>

<br/><br/>

<sub>Unofficial projects: not affiliated with Corsair, Discord, Embark Studios, ArcTracker, Cloud Imperium Games, Spooner Systems, Arrowhead Game Studios, Sony Interactive Entertainment, the Jellyfin project, mpv or the game stores.</sub>

</div>
