<div align="center">

![waving](https://capsule-render.vercel.app/api?type=waving&color=0:7F52FF,100:00C853&height=160&section=header&text=EnsisDev&fontSize=54&fontColor=ffffff&animation=fadeIn)

[![Typing](https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&size=20&pause=1000&color=7F52FF&center=true&vCenter=true&width=700&lines=Founder+%40+EnsStudios+%E2%80%94+Minecraft+Studio;30%2B+Production+Plugins+for+Live+Networks;Kotlin+%E2%80%A2+Java+%E2%80%A2+Rust+%E2%80%A2+Paper+%2F+Folia+%2F+Velocity;Not+demos.+Not+forks.+Live+player+load.)](https://github.com/EnsisDev)

[![Discord](https://img.shields.io/badge/Discord-ensis.dev-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/YhDMPu6xDQ)
[![EnsStudios](https://img.shields.io/badge/EnsStudios-ens--studios.com-7F52FF?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.ens-studios.com/)
[![Portfolio](https://img.shields.io/badge/Portfolio-ensis.dev-00C853?style=for-the-badge&logo=vercel&logoColor=white)](https://ensis.dev)
[![Mail](https://img.shields.io/badge/Mail-contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ensis.divilopersons@gmail.com)

![views](https://komarev.com/ghpvc/?username=EnsisDev&style=flat-square&color=7F52FF)
![followers](https://img.shields.io/github/followers/EnsisDev?style=flat-square&color=00C853)

**Trusted on live networks:** `AiraMC` • `RecoCraft` • `Salvorya` • `Droxia Network`
**Built with software teams:** `Project Nova` • `LBDev` • **Support:** `BubiHosting`

</div>

---

### Who am I

I'm **EnsisDev** — I build Minecraft systems that survive restart day, dupe attempts, version jumps and 500 players yelling at once.

- 🏢 **Founder, EnsStudios** — plugin / package / bot / web studio. Everything `Ens*` lives here now.
- 🔄 **Rebrand in progress:** all `lb*` plugins → `Ens*` under EnsStudios. Old names in parentheses below.
- 🛠️ **Support-hardened:** active `Teknik Destek @ BubiHosting` — I debug production, not just ship it.
- 📦 **30+ plugins** across fight, minigames, SMP, economy, infra + AI tooling.

> If you run a network: I don't sell you a jar. I sell you retention.

---

### Arsenal

<div align="center">

[![stack](https://skillicons.dev/icons?i=java,kotlin,rust,ts,react,nextjs,tauri,python,mysql,redis,mongo,postgres,docker,linux,git&perline=15)](https://ensis.dev)

</div>

```text
Core    : Kotlin 2.2 (primary) • Java 17/21 • Rust • TS • Python (training)
MC      : Paper / Spigot / Folia • Velocity • Fabric mods
Data    : MySQL • SQLite • Redis • MongoDB • Postgres
Build   : Gradle Kotlin DSL • Paperweight • Maven • Shadow
MC APIs : Vault • PlaceholderAPI • LuckPerms • WE/FAWE • WorldGuard • PacketEvents
Web/Bot : Next.js 15 • React 19 • Tauri 2 • Discord.js • Axum • Javalin
AI      : llama.cpp GGUF • Qwen3.5-0.8B LoRA/SFT • tree-sitter RAG
```

---

### Spotlight — start here

| | | |
|---|---|---|
| **⚔️ EnsPractice** | **🛏️ EnsBedwars** | **🏝️ EnsPillars** |
| Ranked queue, ELO, parties, FFA, bots, spectate, replays, FAWE restore. The fight-server standard. | 22-module Kotlin core. Arena, shop, upgrades, traps, matchmaker, replay. Built to be forked by networks, not broken by them. | Cross-server via Redis, quests + battlepass + cosmetics, replay system. Event modes: Doom / Infection / LavaRise. |
| `Kotlin` `Paper 1.21` `SQLite` | `Kotlin` `Java 21` `Modular` | `Kotlin` `Redis` `Folia` |

---

### Full plugin list

#### ⚔️ Fight / Competitive
| Plugin | Stack | What it does |
|--------|-------|--------------|
| **EnsPractice** _(lbPractice)_ | Kotlin, multi-module | Queue/ELO/duel/party/spectate/replay — 279 files, most tested repo |
| **EnsDuels** _(lbDuels)_ | Java 21, PacketEvents | TR duel core, kit/arena editor, prefight-skip |
| **EnsAimLabs** _(lbAimLabs)_ | Java 17 | Gridshot / Tracking trainer, fake-entity targets |
| **EnsGenPvP** | Kotlin, Paper 1.21.8 | Generator-raid platform, SQL store |
| **EnsMaceRoulette** | Kotlin, Paper 1.21.4 | Mace minigame, 23 modifiers, jar-ready |

#### 🎮 Minigames
| Plugin | Stack | What it does |
|--------|-------|--------------|
| **EnsBedwars** _(covers lbBedWars)_ | Kotlin, 22 modules | Full BedWars generation |
| **EnsPillars** _(covers lbPillars)_ | Kotlin + Redis | Pillars of Fortune + network play |
| **EnsTrap** _(lbTrap)_ | Java 21, Shadow | Entity-trap engine, cage anim, anti-dupe |
| **EnsTrapPvP** _(lbTrapPVP)_ | Java 17, WG | Trap wars, upgrades, streaks |

#### 🌾 SMP / Survival
| Plugin | Stack | What it does |
|--------|-------|--------------|
| **EnsSmpCore** | Kotlin, Paper 1.21.11 | AH/orders/mailbox, crates/kits/shards, teams, wager duels, RTP, moderation — ~60 commands |
| **EnsFarmer** _(lbFarmer)_ | Java 21, 224 files | Placed-farmer automation, 15+ protection/stack hooks |
| **EnsJobs** _(lbJobs)_ | Kotlin | Action/Condition/Progression engine, dialog UI |
| **EnsHomes** _(LuxHomes/lbHome)_ | Java | Homes core — active dev |
| **EnsPlayerWorkers** _(lbPlayerWorkers)_ | Kotlin | Escrow job marketplace, disputes/ratings |
| **EnsJackPot** _(lbJackPot)_ | — | Jackpot — upcoming |

#### 💰 Economy / Market
| Plugin | Stack | What it does |
|--------|-------|--------------|
| **EnsNightMarket** | Kotlin | Rotating per-player market, floating heads, schedule |
| **EnsAuctionHouse** _(lbAuctionHouse)_ | Java 17, Redis | Bid/trade/negotiate, Folia + Dialog UI |
| **EnsPazar** _(SnowPazar)_ | Java 21, SQLite | Lightweight pazar + mailbox + expiry |
| **EnsYoncaMarket** _(SnowYoncaMarket)_ | Java 21, PAPI | Clover points + farmable fields |
| **EnsBattlePass** _(lbBattlePass)_ | Java 21 | Seasons/tiers/quests, Oraxen/ItemsAdder |

#### � infrastructure / UI / Fun
| Plugin | Stack | What it does |
|--------|-------|--------------|
| **EnsHolograms** | Kotlin + web Studio | Packet holograms, timelines, Blockbench import |
| **EnsUI** | Kotlin, Paper 1.21.11 | Display-entity UI framework + editor + resource-pack |
| **EnsMenu** _(lbMenu)_ | Java 17, Javalin | Menus + web panel/REST, analytics |
| **EnsOptimizationReport** | Kotlin | Tick profiler + HTML report, Folia/Bukkit |
| **EnsBlackJack** _(lbBlackJack)_ | Java 21 | Display-entity casino blackjack |

---

### 🤖 EnsPrompter — AI lab

Local-first prompt-engineering agent. Not a wrapper — Rust owns execution.

`apps/web` + `apps/desktop (Tauri)` + `crates/core` + `crates/tools` + `training/`

- Intent → conditional research → plan → final prompt, fully observable
- Qwen3.5-0.8B LoRA/SFT, GGUF export, EP-Bench, llama.cpp inference
- Permission-aware tools, local memory, SSE at `/v1/agent/stream`

`Rust` `Tauri` `React` `llama.cpp` `tree-sitter` — plus **LBTools** (27 MC generators), **McUi Studio** (GUI designer), **DevForge** (AI dev infra).

---

### Journey

| Now | **Founder @ EnsStudios** — everything ships under the studio |
| Now | **Teknik Destek @ BubiHosting** |
| Past | Developer — **AiraMC**, **RecoCraft**, **Salvorya**, **Droxia Network** |
| Past | Developer — **Project Nova**, **LBDev** |

---

<div align="center">

![stats](https://github-readme-stats.vercel.app/api?username=EnsisDev&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github)
![streak](https://github-readme-streak-stats.herokuapp.com/?user=EnsisDev&theme=tokyonight&hide_border=true)
![langs](https://github-readme-stats.vercel.app/api/top-langs/?username=EnsisDev&layout=compact&theme=tokyonight&hide_border=true)

</div>

---

<div align="center">

### Let's ship something players stay for

[![Join Discord](https://img.shields.io/badge/Join_EnsStudios_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/YhDMPu6xDQ)
[![Visit Website](https://img.shields.io/badge/ens--studios.com-7F52FF?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.ens-studios.com/)

`ensis.dev on Discord` • [ensis.dev](https://ensis.dev) • `ensis.divilopersons@gmail.com`

`DM → scope → price/time → test server → delivery + support`

<details>
<summary>🇹🇷 Türkçe</summary>

Ben **EnsisDev**, **EnsStudios** kurucusu. Tüm `lb*` işleri `Ens*` olarak topluyorum.

**Geçmiş:** AiraMC, RecoCraft, Salvorya, Droxia • Project Nova, LBDev • BubiHosting Teknik Destek (aktif).

**Kapsam:** Practice/Duel/AimLabs/GenPvP/Mace • Bedwars/Pillars/Trap • SmpCore/Farmer/Jobs/Homes • NightMarket/AuctionHouse/Pazar/BattlePass • Hologram/UI/Menu/Optimizasyon • Blackjack • **EnsPrompter (AI)** + tooling + site/bot/paket.

Sıfırdan plugin, Folia port, optimizasyon, full paket — Discord'dan yazman yeterli.

</details>

<sub>EnsisDev • EnsStudios • 30+ plugins, 1 studio.</sub>

</div>
