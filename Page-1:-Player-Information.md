## Section 1: Choosing Releases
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

### 2.2: Stable or Alpha/Beta Installation

### 2.3: Nightly Installation

### 2.4: Cleanroom Installation

### 2.5: Changing the Mode

### 2.6: Updating

## Section 3: Server Installation and Updating
### 3.1: Installation Setup

**Note:** If you wish to play on your server outside of your network, you will need to setup port-forwarding. That is out of the scope of this file, and you should be aware of the risks that are created when you do this. 

### 3.2: Downloading the Server
**MORE DETAILS!**

1. Download the latest server zip file from your [Chosen Release Type](#11-choosing-a-release-type)
2. Extract it

### 3.3: Cleanroom Installation

### 3.4: Using SpongeForge

### 3.5: Changing the Mode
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

### 3.6: Launching The Server
1. Run the `launch.bat` script (Windows) or the `launch.sh` script (Apple/GNU/Linux) to launch the server. These two scripts are called the **launchscripts**.
2. The first time you do this, the server will crash. To fix this, open the `eula.txt` file, and change the value from false to true.

### 3.7: Server Options
- You can set your server RAM by changing the options in the launchscript. These are lines ***16 and 17*** for both launchscripts.
- You can enable the MC Server GUI by removing `nogui` in the launchscript. This is done in line ***20*** for both launchscripts.
- There are many options of which you can change in your `server.properties` file, such as changing the description (change the `motd` value).
- You can change the server icon by replacing the `server-icon.png` file. Note that the icon must be ***64 by 64***.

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