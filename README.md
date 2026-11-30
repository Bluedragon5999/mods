# ⛏️ Idiots Unchained Modpack Sync — Minecraft 1.21.1 (NeoForge)

Welcome to the official mod repository for our private Minecraft server! Instead of sending `.jar` files manually every time we update, this repository keeps all 6 players synced to the exact same mod list automatically.

![Minecraft Version](https://img.shields.io/badge/Minecraft-1.21.1-brightgreen)
![Mod Loader](https://img.shields.io/badge/Loader-NeoForge-orange)
![Mod Count](https://img.shields.io/badge/Mods-80%20Active-blue)
![Status](https://img.shields.io/badge/Server%20Status-Down-red)

---

## 🚀 First-Time Setup (For Server Players)

1. **Install GitHub Desktop** on your PC.
2. **Clone this repository** to a clean folder outside OneDrive (e.g., `C:\GitHub\mods`):
   * **Repo URL:** `https://github.com/Deshitha2003/mods.git`
3. Confirm **Current branch** at the top of GitHub Desktop is set to **`main`**.
4. Point your Minecraft launcher (Prism Launcher, Modrinth, CurseForge, or `.minecraft/mods`) to use this synced `mods` folder.

---

## 🔄 How to Update Your Mods (Before Playing)

Whenever new mods or updates are announced, grab the latest pack in two clicks:

1. Open **GitHub Desktop**.
2. Make sure **Current branch** is **`main`**.
3. Click **Fetch origin** -> **Pull origin** in the top-right toolbar.
4. Launch Minecraft (`1.21.1` NeoForge) and join!

> **⚠️ Important for Players:** Do not manually add, rename, or delete `.jar` files inside your synced `mods` folder, as local edits can cause sync conflicts when pulling future updates.

---

## 🌿 Branch Structure & Update Pipeline

To keep our main world crash-free, new mods go through a two-stage pipeline before everyone downloads them:

| Branch | Purpose | Who Uses It? |
| :--- | :--- | :--- |
| **`main`** | **Stable, server-approved mods.** Verified to launch and match the live server. | **All 6 players** |
| **`testing`** | **Sandbox branch** for testing new mods, updates, and compatibility first. | **Server Admin** |

* **Filtered Syncing:** Disabled mod files are excluded automatically via `.gitignore` so unused files never get distributed to players.

---

## 📦 Active Mod List (80 Mods)

<details>
<summary><strong>Click to expand the full categorized mod list</strong></summary>

### ⚙️ Create, Tech & Storage
* **Create** (`create-1.21.1-6.0.10.jar`)
* **Create: Aeronautics** (`create-aeronautics-bundled-1.21.1-1.3.2.jar`)
* **Create: Aeronautics Curios** (`createaeronauticscurios-neoforge-1.21.1-2.3.jar`)
* **Create: Connected** (`create_connected-1.3.3-mc1.21.1.jar`)
* **Create: Copycats+** (`copycats-3.0.9+mc.1.21.1-neoforge.jar`)
* **Create: Deco** (`createdeco-2.1.3.jar`)
* **Create: Design n' Decor** (`Design-n-Decor-1.21.1-2.2b.jar`)
* **Create: Dreams & Desires** (`DnDesires-1.21.1-2.3a-BETA.jar`)
* **Create: Enchantable Machinery** (`createenchantablemachinery-3.6.0+mc1.21.1-neoforge.jar`)
* **Create: Jetpack Curios** (`create_jetpack_curios-1.2.0-neoforge-1.21.1.jar`)
* **Create: Stuff & Additions** (`create-stuff-additions1.21.1_v2.1.4b.jar`)
* **Create Cobblestone** (`createcobblestone-1.5.0+neoforge-1.21.1-153.jar`)
* **Create JEI Compat** (`createjeicompat-1.0.3.jar`)
* **Valkyrien Skies: Clockwork** (`clockwork-neoforge-1.21.1-1.1.6.jar`)
* **Aeroworks** (`aeroworks-1.5.0.jar`)
* **Tom's Simple Storage Mod** (`toms_storage-1.21-2.4.2.jar`)
* **CobbleGen** (`cobblegen-5.4.11+1.21.1b5C1XBN.jar`)
* **Configurable CobbleGen** (`configurable_cobblegen-1.0.0.jar`)
* **Easy Mob Farm** (`easy_mob_farm-neoforge-1.21.1-11.0.0.jar`)
* **Chunk Loaders** (`chunkloaders-1.2.9-neoforge-mc1.21.jar`)

### 🌍 World, Creatures & Exploration
* **Alex's Mobs** (`alexsmobs-1.22.17.jar`)
* **Book of Dragons** (`bookofdragons-1.4.2-1.21.1.jar`)
* **Dragons Aboard** (`dragonsaboard_v2.jar`)
* **Genetic Editor** (`GeneticEditor-NeoForge-0.6.2.jar`)
* **Waystones** (`waystones-neoforge-1.21.1-21.1.46.jar`)
* **Corpse** (`corpse-neoforge-1.21.1-1.1.22.jar`)
* **Corpse Curios Compat** (`corpsecurioscompat-1.21.1-NeoForge-3.1.3.jar`)
* **Cosmetic Corpse Compat** (`cosmeticcorpsecompat-1.21.1-NeoForge--1.0.0.jar`)

### 🧱 Building, Decoration & Gear
* **Amendments** (`amendments-1.21-2.2.0-neoforge.jar`)
* **FramedBlocks** (`FramedBlocks-10.6.3.jar`)
* **Cosmetic Armor Reworked** (`cosmeticarmorreworked-1.21.1-v1-neoforge.jar`)
* **Curios API** (`curios-neoforge-9.5.1+1.21.1.jar`)
* **Wearable Toolbox** (`wearable_toolbox-0.1.8.jar`)
* **3D Skin Layers** (`skinlayers3d-neoforge-1.11.4-mc1.21.1.jar`)
* **Skin Restorer** (`skinrestorer-2.11.0+1.21-neoforge.jar`)

### 🧭 UI, Maps & Quality of Life
* **Just Enough Items (JEI)** (`jei-1.21.1-neoforge-19.64.0.455.jar`)
* **Jade** (`Jade-1.21.1-NeoForge-15.10.6.jar`)
* **Jade Addons** (`JadeAddons-1.21.1-NeoForge-6.1.2.jar`)
* **JourneyMap** (`journeymap-neoforge-1.21.1-6.0.9.jar`)
* **Simple Voice Chat** (`voicechat-neoforge-1.21.1-2.6.24.jar`)
* **FTB Ultimine** (`ftb-ultimine-neoforge-2101.1.15.jar`)
* **Forgematica** (`forgematica-0.4.3+mc1.21.1.jar`)
* **Baritone** (`baritone_1.21.1_Neoforge.jar`)
* **Mouse Tweaks** (`MouseTweaks-neoforge-mc1.21-2.26.1.jar`)
* **Controlling** (`Controlling-neoforge-1.21.1-19.0.5.jar`)
* **Searchables** (`Searchables-neoforge-1.21.1-1.0.2.jar`)
* **Better Advanced Tooltips** (`better-advanced-tooltips-2101.1.0-build.5.jar`)

### ⚡ Performance, Shaders & Visuals
* **Sodium** (`sodium-neoforge-0.8.13+mc1.21.1.jar`)
* **Iris Shaders** (`iris-neoforge-1.8.14-beta.1+mc1.21.1.jar`)
* **Continuity** (`continuity-3.0.0+1.21.neoforge.jar`)
* **ModernFix** (`modernfix-neoforge-5.27.26+mc1.21.1.jar`)
* **FerriteCore** (`ferritecore-7.0.3-neoforge.jar`)
* **ImmediatelyFast** (`ImmediatelyFast-NeoForge-1.6.15+1.21.1.jar`)
* **Entity Culling** (`entityculling-neoforge-1.11.3-mc1.21.1.jar`)
* **Entity Model Features (EMF)** (`entity_model_features-3.3.12-1.21-neoforge.jar`)
* **Entity Texture Features (ETF)** (`entity_texture_features-7.2.7-1.21-neoforge.jar`)
* **Clumps** (`Clumps-neoforge-1.21.1-19.0.0.1.jar`)
* **Connectivity** (`connectivity-1.21.1-7.7.jar`)
* **Crash Assistant** (`CrashAssistant-neoforge-1.20.6-1.21.4-1.11.12.jar`)

### 📚 Libraries, Core & Compatibility
* **Architectury API** (`architectury-13.0.11-neoforge.jar`)
* **BaguetteLib** (`baguettelib-1.21.1-NeoForge-2.0.7.jar`)
* **Balm** (`balm-neoforge-1.21.1-21.0.66.jar`)
* **Citadel** (`citadel-1.21.1-2.7.6.jar`)
* **Sinytra Connector** (`connector-2.0.0-beta.17+1.21.1-full.jar`)
* **Forgified Fabric API** (`forgified-fabric-api-0.116.15+2.3.6+1.21.1.jar`)
* **CreativeCore** (`CreativeCore_NEOFORGE_v2.13.51_mc1.21.1.jar`)
* **Cupboard** (`cupboard-1.21.1-4.2.jar`)
* **FaunaEngine** (`faunaengine-1.3-1.21.1-neoforge.jar`)
* **FTB Library** (`ftb-library-neoforge-2101.1.37.jar`)
* **GeckoLib** (`geckolib-neoforge-1.21.1-4.8.4.jar`)
* **KnightLib** (`knightlib-neoforge-1.21.1-2.0.5.jar`)
* **Kotlin for Forge** (`kotlinforforge-5.12.0-all.jar`)
* **Lexiconfig** (`lexiconfig-neoforge-1.4.21-novel.jar`)
* **MaFgLib** (`mafglib-0.4.3+mc1.21.1.jar`)
* **Mezz Config** (`mezz_config-1.21.1-neoforge-0.6.8-standalone.jar`)
* **Moonlight Lib** (`moonlight-1.21.1-3.7.2-neoforge.jar`)
* **PolyLib** (`polylib-2100.1.0-build.183-neoforge.jar`)
* **Sable** (`sable-neoforge-1.21.1-2.0.6.jar`)
* **SuperMartijn642's Config Lib** (`supermartijn642configlib-1.1.8-neoforge-mc1.21.jar`)
* **SuperMartijn642's Core Lib** (`supermartijn642corelib-1.1.25-neoforge-mc1.21.jar`)

</details>