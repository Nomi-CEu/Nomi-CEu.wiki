## Section 1: Choosing a Version
### 1.1: Release Types
There are three main release types offered by Nomi-CEu:
- Stable Releases
- Alpha/Beta Releases
- Nightly Releases

If you want a stable and bug-free experience, opt for the latest stable release. Alpha/Beta releases are a little more cutting edge, whilst nightly releases can be very unstable, but ensures you get the latest features and bug fixes as soon as they are approved.

Latest Stable or Alpha/Beta Releases can be found on our [GitHub Downloads](https://github.com/Nomi-CEu/Nomi-CEu/releases) and [CurseForge Downloads](https://www.curseforge.com/minecraft/modpacks/nomi-ceu/files/all?page=1&pageSize=20). The top result is the newest release. You may have to scroll down to find the latest stable release.

The latest Nightly Release is found on our [Nightly Page](https://nightly.link/Nomi-CEu/Nomi-CEu/workflows/testbuildpack/main).

### 1.2: Which One is Newer?
Stable and Alpha/Beta Releases are labelled as follows:

#### Stable Releases
`<major>.<minor>.<patch>`
Major versions are only changed when an extremely big release occurs. This is pretty much never changed. This is a number.

Minor versions are changed every big release. This is a number.

Patches are fixes between each big release. This is a number.

#### Alpha/Beta Releases
`<incoming-release>-<status>-<pre-num> <emergency-fix>`

The incoming release is the next stable release, that this alpha/beta puts out to test.

The status is either alpha or beta, dependent on how stable the release is.

The pre-num is a number that increases with each alpha/beta for a certain release. This is a number, starting from 1.

#### Sequence
Below is an example of an update progression. Arrows point towards a newer version.
`1.6 -> 1.6.1-alpha-1 -> 1.6.1-beta-2 -> 1.6.1-beta-3 -> 1.6.1-beta-4 -> 1.6.1 -> 1.7-beta-1 -> 1.7-alpha-2 -> 1.7`

Nightly Releases are always at a newer state, or the same state, as the latest Stable or Alpha/Beta Release.

## Section 2: Client Installation and Updating

### 2.1: Installation Setup

#### Installing Prism Launcher
Start by installing [Prism Launcher](https://prismlauncher.org/) in their official site. It is the recommended launcher for Nomi-CEu. You can also use other launchers, such as [MultiMC](https://multimc.org/) and [ATLauncher](https://atlauncher.com/).

#### Installing Java 8
Nomi-CEu also requires Java 8 to be installed. There are several options for this, listed below.

**Make sure you install one for your operating system and architecture, and install a 64 bit one! If you are using Windows, that means you must install one labelled for `x64`, and the `msi` version.**

- [Adoptium Temurin](https://adoptium.net/temurin/releases/?os=any&arch=any&package=jdk&version=8) (Recommended)
- [Azul Zulu](https://www.azul.com/downloads/?version=java-8-lts&package=jdk#zulu) (Recommended for Arm Macs)

You may install a JDK or a JRE version.

### 2.2: Stable or Alpha/Beta Installation

Below instructions are for Prism Launcher. For other launchers, you can install via your launcher's CurseForge integration, or import client zips downloaded from [CurseForge](https://www.curseforge.com/minecraft/modpacks/nomi-ceu/files/all?page=1&pageSize=20) or [GitHub](https://github.com/Nomi-CEu/Nomi-CEu/releases).

Ensure the selected Java Version is your installed Java 8!

#### Prism Installation
1. Click 'Add Instance' in the top left
2. Select 'CurseForge' in the sidebar
3. Search 'Nomifactory CEu' in the search bar
4. Select Nomi-CEu, and select your desired version in the bottom right
5. Give your instance a descriptive name, desirably including the version number
6. Click OK

#### To select Java Installation (Prism)
Instance -> Edit -> Settings -> Tick Java Installation -> Auto Detect -> Select Java Installation -> Click OK

### 2.3: Nightly Installation

If you want to install the nightly version of the pack for testing purposes, its link is available [here](https://nightly.link/Nomi-CEu/Nomi-CEu/workflows/testbuildpack/main). For all launchers, simply download the client zip and import into your launcher.

#### Prism Installation
1. Download the latest client nightly zip
2. Click 'Add Instance' in the top left
3. Select 'Import' in the sidebar
4. Click 'Browse' in the right, select the downloaded zip
5. Click OK

### 2.4: Cleanroom Installation

Cleanroom offers multple benefits over a regular install, including faster game loading, increase in fps, and reduced memory usage. Note however, that this is in beta, and more issues will occur!

Note: if you are playing on a server, you can mix and match. For example, your client can run on Cleanroom, and your server can run normally, or vice versa.

#### Installing Java 21
To install Nomi-CEu with Cleanroom, you must first install Java 21. For this, [Adoptium Temerin](https://adoptium.net/temurin/releases?version=21&os=any&arch=any) is Recommended, or use [Azul Zulu](https://www.azul.com/downloads/?version=java-21-lts&package=jdk#zulu) for Arm Macs.

#### Version Warnings

> [!IMPORTANT]
> If you are using the latest version of Nomi-CEu (**v1.7.6+**) -> Use any CleanroomMC Version from **v0.3.31** to **v0.4.4** and Fugue Version **v0.22.6+**. Do not use any **v0.5.0+** Version of CleanroomMC.
>
> If you are using Legacy Nomi-CEu (**1.7.5**) -> Use CleanroomMC Version **0.3.2** and Fugue Version **v0.18.6**.
>
> Also, you must use Scalar versions v2.\*, not v3.\*.

> [!CAUTION]
> Using the wrong versions will lead to your instance crashing!

#### Installation Procedure (Prism)
Below is the installation instructions for Prism Launcher. The process is similar for other launchers; see the [Cleanroom GitHub Page](https://github.com/CleanroomMC/Cleanroom) for more details.

1. Install Nomi-CEu, Nightly or Stable/Alpha/Beta
2. Download the correct version **(see above)** of [CleanroomMMC](https://github.com/CleanroomMC/Cleanroom/releases) mmc instance zip
3. In Prism, Import the Downloaded Zip. (See [Nightly Installation](#23-nightly-installation) for how to do this!)
4. Edit the instance ➜ `Settings` ➜ `Java Installation` ➜ set to your Java 21 path (/bin/javaw.exe).
5. Set `Java Arguments` to `-XX:+UseZGC -XX:+ZGenerational`
6. Copy the `minecraft/` folder from _Nomi-CEu_ to _CleanroomMMC_. Delete existing `minecraft/` or `.minecraft/` folders, if they exist.
7. Add the correct version **(see above)** of [Fugue](https://github.com/CleanroomMC/Fugue/releases)
8. Add the newest version of [Scalar](https://github.com/CleanroomMC/Scalar/releases) **(v2.\*, not v3.\*)**

### 2.5: Changing the Mode
There is a secondary mode to this game, called Expert Mode. See [the Readme](https://github.com/Nomi-CEu/Nomi-CEu#expert-mode) for more details.

Note: if you are playing on a server, your instance's mode must match that of the server!

If you would like to change to this mode, follow the below steps:

#### Windows:

1.  **(CurseForge Downloads Only)** Download the script [here](https://raw.githubusercontent.com/Nomi-CEu/Nomi-CEu/main/pack-mode-switcher.bat), and save it to the root directory of the pack (the same level as `\config`).
2.  Run the pack mode switcher in a terminal with `./pack-mode-switcher.bat`

#### Mac/Linux:

1.  **(CurseForge Downloads Only)** Run `curl -O https://raw.githubusercontent.com/Nomi-CEu/Nomi-CEu/main/pack-mode-switcher.sh` to download the script, or download it [here](https://raw.githubusercontent.com/Nomi-CEu/Nomi-CEu/main/pack-mode-switcher.sh).
2.  Run `chmod +x pack-mode-switcher.sh; sh pack-mode-switcher.sh` in the pack root directory (the one containing `/config`).

#### Manual installation instructions are available [here](https://github.com/Nomi-CEu/Nomi-CEu/blob/main/overrides/README.md).

### 2.6: Customisation
#### Addon Mods
Nomi-CEu offers integration for some 'Addon Mods', which you can just add to your instance, and their recipes will be adjusted.

> [!IMPORTANT]
> If you intend to use [AE2 Fluid Crafting Rework Unofficial](https://www.curseforge.com/minecraft/mc-mods/ae2fluidcraft-rework-unofficial) instead of AE2 Fluid Crafting Rework, you can do this without issues, but make sure you use the **v2.7.9**. **v2.7.10+** will **not** work.

See [the Readme](https://github.com/Nomi-CEu/Nomi-CEu#addon-mods) for more details.

Another helpful mod can be the [Vintage Display Mod](https://www.curseforge.com/minecraft/mc-mods/vintagedisplay); which changes your durability bars to text.

A very nice mod to add is [E4MC-Retro](https://www.curseforge.com/minecraft/mc-mods/e4mc-retro), which allows you to easily open up your world to friends anywhere. Simply add it to your mods folder, then see their description for how to use it.

> [!CAUTION]
> Another option is the [Essential Mod](https://essential.gg/en); but it is **NOT very stable**! Use E4MC-Retro instead.

#### Config Changes
You might want to set `B:onDemandAnimatedTextures` to `false` in `config/loliasm.cfg`. This will fix issues you may have with animated textures, but this could cause lag issues on AMD GPUs with outdated drivers.

If you get stuck on version checks (perhaps due to your country's internet filtering), you can try:
Go into config/forge.cfg, and change disableVersionCheck in the general category to be false.

See [#1444](https://github.com/Nomi-CEu/Nomi-CEu/issues/1444) for more details.

If you experience FPS issues in very large worlds, you can try:
- Changing `B:disableMufflerHatchParticles` to `true` in `config/nomilabs.cfg`, removing particles from muffler hatches
- Changing `B:assemblyLineParticles` to `false` in `config/gregtech/gregtech.cfg`, removing particles on the side of assembly lines

#### Resource Packs
There are many resource packs available, which cover some mods that are in Nomi-CEu, or cover custom textures in Nomi-CEu itself. Recommended resource packs include:

**Faithful Resource Packs (Install in this order)**
- [Faithful32-Nomi-Labs](https://github.com/marisathewitch/Faithful32-NomiLabs) (See README for Installation)
- [Faithful32-GTCEu](https://github.com/marisathewitch/Faithful32-GTCEu) (See README for Installation)
- [Faithful32-AE2-UEL](https://github.com/AE2-UEL/Faithful32-AE2-UEL)  (See README for Installation)
- [Faithful32 1.12 Modded](https://github.com/Vubsagwer/Faithful-32x-Modded/releases) (Base Modded Textures, Apply GTCEu/AE2-UEL Versions Above This. To install, download the `Source code (zip)` from the latest release, then unzip it to a folder)
- [Faithful Vanilla](https://faithfulpack.net/) (For Vanilla Textures)

**Clarity Resource Packs**
- [Circuit Retexture CEu](https://github.com/user-attachments/files/21755003/UserNM_GregCEu_Circuit_x32.zip) (Retextures circuits, so its easy to tell what tier it is. Can be applied with GTCEu Indicators (below), but must be placed on top.)
- [GTCEu Indicators](https://www.curseforge.com/minecraft/texture-packs/gtceum-indicators) (Adds indicators to items to clarify their type (circuits, wafers, batteries, etc. **Make sure you download the version for 1.12!**
- [Visible Ores v16](https://github.com/marisathewitch/Visible-Ores-GTCEu-1.12.2/blob/main/Visible_Ores_16x16.zip) (Easy to spot ores, 16x16 version)
- [Visible Ores v32](https://github.com/marisathewitch/Visible-Ores-GTCEu-1.12.2/blob/main/Visible_Ores_32x32.zip) (Easy to spot ores, 32x32 version)

**Other GregTech Resource Packs**
- [Zederrian Technology](https://www.curseforge.com/minecraft/texture-packs/zederrian-technology-for-gtceu)
- [GregTech Refreshed](https://github.com/ULSTICK/GregTechRefreshed/tree/1.12-v0.7)

#### World Customisations
Popular world customisations include:
- Turning off Daylight Cycle (`/gamerule doDaylightCycle false`)
- Turning off Weather Cycle (`/gamerule doWeatherCycle false`)
- Changing Max FTB Homes
    - `/ranks set_permission player ftbutilities.homes.max <NEW_HOME_AMOUNT>` for players
    - `/ranks set_permission admin ftbutilities.homes.max <NEW_HOME_AMOUNT>` for admins
- Changing Max FTB Claimed Chunks
    - `/ranks set_permission player ftbutilities.claims.max_chunks <NEW_CHUNK_AMOUNT>` for players
    - `/ranks set_permission admin ftbutilities.claims.max_chunks <NEW_CHUNK_AMOUNT>` for admins
- Changing Max FTB Chunkloaded Chunks
    - `/ranks set_permission player ftbutilities.chunkloader.max_chunks<NEW_CHUNK_AMOUNT>` for players
    - `/ranks set_permission admin ftbutilities.chunkloader.max_chunks <NEW_CHUNK_AMOUNT>` for admins

### 2.7: Updating
To update to a newer version, make a new instance of Nomi-CEu of the version you are updating.

**Do NOT use the `Update` button in your launcher as it is built naively and will break your pack**!

You might also want to copy your existing saved data:

File | Description
-----|------------
`minecraft/saves` directory | Single Player Worlds
`minecraft/resourcepacks` directory | Resource Packs
`minecraft/options.txt` | Minecraft settings, like keybinds, selected resource packs, video options, etc.
`minecraft/journeymap` directory | JourneyMap Waypoints and Map Data
`minecraft/visualores` directory | VisualOres Data
`minecraft/hei_bookmarks.ini` | HEI Bookmarks 

To automate this process, feel free to use one of the migration scripts provided by this project: [NomiUpdater](https://github.com/Nomi-CEu/NomiUpdater). Whilst this is an official script, it is not well polished, and any issues should go to the migrator project's [issues page](https://github.com/Nomi-CEu/NomiUpdater/issues).

### 2.8: Tips and Tricks
This section includes some brief tips and tricks designed to make your Nomi-CEu experience as fun as possible!
- Read the Quest Book!
    - You can right click whilst holding the quest book item in your hand to view the quest book.
    - You can also access the quest book by pressing the Grave (~) key, located on the top left of your keyboard
- Join our [Discord](https://discord.com/invite/zwQzqP8b6q)
    - Our community is very helpful and friendly! Post your progress, get advice, and finally debug that problem!

## Section 3: Server Installation and Updating
### 3.1: Installation

**Note:** If you wish to play on your server outside of your network, you will need to setup port-forwarding. That is out of the scope of this file, and you should be aware of the risks that are created when you do this. 

To install a Nomi-CEu server, follow the below steps:
1. Ensure Java 8 is installed. See [Installing Java 8](#installing-java-8) for more details!
1. Download the latest server zip file from your [Chosen Version](#section-1-choosing-a-version)
2. Extract it

If you are using a server hoster, follow instructions from them.

### 3.2: Cleanroom Installation
Cleanroom offers multiple benefits over a regular install, including faster game loading, increase in fps, and reduced memory usage. Note however, that this is in beta, and more issues will occur!

Note: if you are playing on a server, you can mix and match. For example, your client can run on Cleanroom, and your server can run normally, or vice versa.

#### Installing Java 21
To install Nomi-CEu with Cleanroom, you must first install Java 21. For this, [Adoptium Temerin](https://adoptium.net/temurin/releases?version=21&os=any&arch=any) is Recommended, or use [Azul Zulu](https://www.azul.com/downloads/?version=java-21-lts&package=jdk#zulu) for Arm Macs.

#### Version Warnings

> [!IMPORTANT]
> If you are using the latest version of Nomi-CEu (**v1.7.6+**) -> Use any CleanroomMC Version from v0.3.31 to v0.4.4 and Fugue Version v0.22.6+. Do not use any v0.5.0+ Version of CleanroomMC.
>
> If you are using Legacy Nomi-CEu (**1.7.5**) -> Use CleanroomMC Version **0.3.2** and Fugue Version **v0.18.6**.
>
> Also, you must use Scalar versions v2.\*, not v3.\*.

> [!CAUTION]
> Using the wrong versions will lead to your server crashing!

#### Installation Procedure

1. Install Nomi-CEu, Nightly or Stable/Alpha/Beta
2. Download the correct version **(see above)** of [CleanroomMMC](https://github.com/CleanroomMC/Cleanroom/releases) installer jar
3. Run the installer jar (If you are on mac, you may have to [approve it](https://support.apple.com/en-au/guide/mac-help/mh40616/mac))
4. Select your extracted server zip folder
5. Ignore the warning about files being already present, press OK
6. Wait for installation to finish
7. Add the correct version **(see above)** of [Fugue](https://github.com/CleanroomMC/Fugue/releases)
8. Add the newest version of [Scalar](https://github.com/CleanroomMC/Scalar/releases) **(v2.\*, not v3.\*)**
9. Edit your launchscript (`launch.bat` or `launch.sh`):
    - Change the `FORGEJAR` variable to be the name of the Cleanroom Jar (e.g., for Cleanroom 0.2.3 Alpha, `cleanroom-0.2.3-alpha.jar`)

### 3.3: Using SpongeForge
Although Nomi-CEu does not officially support SpongeForge, you should be able to get your server at least running with SpongeForge, with these steps and some debugging:
1. Download the latest [SpongeForge for 1.12](https://spongepowered.org/downloads/spongeforge?minecraft=1.12.2&offset=0), and place it in your mods folder
2. Set `B:threadPriorityFix` to false in `config/loliasm.cfg`
3. Set `B:"Entity Tracker"` and `B:"Chunk Saving"` to false in `config/Universal Tweaks - Bugfixes.cfg`
4. Remove the mod `Alfheim`
5. If this still doesn't launch, try removing `Vintage Fix`

> [!CAUTION]
> SpongeForge will still have issues with Groovy Scripts, which makes the pack basically unplayable! You will have to attempt to fix these errors yourself.

### 3.4: Changing the Mode
There is a secondary mode to this game, called Expert Mode. See [the Readme](https://github.com/Nomi-CEu/Nomi-CEu#expert-mode) for more details.

If you would like to change to this mode, follow the below steps:
1. Download the Pack Mode Switcher Script **(CurseForge Download ONLY)**
    - [Windows Download](https://raw.githubusercontent.com/Nomi-CEu/Nomi-CEu/refs/heads/main/pack-mode-switcher.bat)
    - [Mac/Linux Download](https://raw.githubusercontent.com/Nomi-CEu/Nomi-CEu/refs/heads/main/pack-mode-switcher.sh)
    - Save it to the Server Folder (the one containing `config` and `config-overrides`)
2. Run the Script
    - Windows: `./pack-mode-switcher.bat` (Terminal)
    - Mac/Linux: `chmod +x pack-mode-switcher.sh; sh pack-mode-switcher.sh` (Terminal)
3. Follow On Screen Prompts to Change to Desired Mode

### 3.5: Launching The Server
1. Run the `launch.bat` script (Windows) or the `launch.sh` script (Mac/Linux) to launch the server. These two scripts are called the **launchscripts**. (You may have to run `chmod +x launch.sh` on Mac/Linux first)
2. The first time you do this, the server will crash. To fix this, open the `eula.txt` file, and change the value from false to true.

> [!NOTE]
> If you receive an error saying you have the wrong java version installed, make sure your terminal is currently using Java 8 (or Java 21 for Cleanroom Installation) as the default, or customise the launchscript to use the java executable directly. [SDKMAN!](https://sdkman.io/) is recommended for the first option, which runs on Mac, Linux, and Windows through [WSL](https://learn.microsoft.com/en-us/windows/wsl/install), and allows you to change your default java easily, on the fly.

> [!NOTE]
> If your new server crashes, before creating the eula.txt file, with logs like `java.lang.ClassNotFoundException` or `is the code somehow obfuscated?`, try refreshing the server directories. For example, on Mac/Linux, you could run `chown $USER **/*` in that directory.

### 3.6: Server Options
- You can set your server RAM by changing the options in the launchscript. These are lines ***16 and 17*** for both launchscripts.
- You can enable the MC Server GUI by removing `nogui` in the launchscript. This is done in line ***20*** for both launchscripts.
- There are many options of which you can change in your `server.properties` file, such as changing the description (change the `motd` value).
- You can change the server icon by replacing the `server-icon.png` file. Note that the icon must be ***64 by 64***.

### 3.7: Updating a Server
To update a server, please create a new server folder, or instance. Copy over saved data:
- `world/`, The World Data
- `local/`, Changed FTB Utils Settings (Optional)
- `server.properties`, Changed Server Properties (Optional)

## Section 4: Server Admin Information
### 4.1: Island Cakes
There are Island Cakes available, which sends each team to a different void island. To set this up:
- Setup a way for players to go to their islands. The recommend way to do this is:
   - Setup a kind of hub, where players can teleport to their islands. You can do this in the void, in admin-claimed chunks.
   - Place two island cakes. These cannot be crafted, simply grab them from JEI, or the creative mode menu.
   - Turn one into a personal island cake, by right clicking it with a diamond.
   
#### How do they Work?
Island Cakes and Personal Island Cakes do not get eaten. If you wish to make them be eaten, and be slowly consumed similar to Overworld, Void, Nether and End Cakes, change line ***332***, in `/config/DimensionalEdibles.cfg`, from `B:consumesFuel=false` to `B:consumesFuel=true`. To refill them, Pulsating Dust is used.

Island Cakes send each FTB Team to a unique island. A player simply right-clicks the cake and will be sent to their team's island. If no such island exists, an island will first be created.

In contrast, Personal Island Cakes sends each individual to a seperate island. This is useful for individuals who want some personal space, apart from their team.

#### Customization
By default, Islands will be 60 Regions apart, placed in a spiral. Regions are an area of 32 by 32 chunks. You can change the spacing by changing the number value in line ***343***, in `/config/DimensionalEdibles.cfg`, to any value between 2 and 100. Note that this value is in Regions.

In line ***338***, you can change the dimension the Islands are spawned in. You may have to play around. To get a list of all dimensions, do `/forge dimensions` to get a list of all dimensions and their IDs. You can also change the y level the islands are spawned at, in line ***354***.