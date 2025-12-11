
# Table of Contents — How to Install AddOns in WoW 1.14.2 (Classic Era)

- [📁 1. Locate Your WoW Installation Folder](#-1-locate-your-wow-installation-folder)
- [📁 2. Open or Create the AddOns Folder](#-2-open-or-create-the-addons-folder)
- [📦 3. Download AddOns for 1.14.2](#-3-download-addons-for-1142)
- [📤 4. Extract the AddOn Correctly](#-4-extract-the-addon-correctly)
  - [✔️ Correct Structure](#-correct-structure)
  - [❌ Incorrect Structure](#-incorrect-structure)
- [▶️ 5. Launch the Game](#️-5-launch-the-game)
- [⚙️ 6. Enable “Load out of date AddOns”](#-6-enable-load-out-of-date-addons)
- [🔄 7. Enter the Game](#-7-enter-the-game)
- [Still having problems?](#still-having-problems)
- [🧪 Troubleshooting Checklist](#-troubleshooting-checklist)
- [📌 Example AddOn Folder Structure (Working)](#-example-addon-folder-structure-working)


## 📁 1. Locate Your WoW Installation Folder
Locate your Classic Era (1.14.2) installation directory.
Examples:
```
C:\Games\World of Warcraft
H:\SoloCraft 1.14 - Full\_classic_era_
D:\WoW
```
Inside this folder you should see:
```
Interface/
WDB/
WTF/
Data/
```
## 📁 2. Open or Create the AddOns Folder
Navigate to:
```
<Your WoW Folder>/Interface/AddOns
```
If the folder does not exist, create it as:
AddOns
Capitalization must be exact.
1
## 📦 3. Download AddOns for 1.14.2
Only addons built for Classic Era 1.14.2 are supported.
Common sources: 
- My own 
https://github.com/pumpan
- Classic addon archives
- Legacy addon archives
https://legacy-wow.com/classic-addons/ 
- CurseForge mirrors (older versions)
https://www.curseforge.com/wow
- GitHub repositories

Most addons are delivered as .zip files.

## 📤 4. Extract the AddOn Correctly
Ensure the extracted folder follows this structure:
<Your WoW Folder>/Interface/AddOns/AddonName/AddonName.toc
![Skärmbild 2025-12-10 014912](https://github.com/user-attachments/assets/b69caf3e-0e2f-429a-a703-6b6b9a912465)
### ✔️ Correct Structure
```AddOns/FillRaidBots/FillRaidBots.toc```

### ❌ Incorrect Structure
```
AddOns/FillRaidBots_v2.3/FillRaidBots/FillRaidBots.toc
AddOns/FillRaidBots-master/FillRaidBots/FillRaidBots.toc
```
The addon folder containing the .lua , .xml , and .toc files must be placed directly inside AddOns/ .

## ▶️ 5. Launch the Game
Open WoW and go to:
Character Select → AddOns
![Skärmbild 2025-12-10 015509](https://github.com/user-attachments/assets/21274b0f-b574-434d-aae9-5f5a368e83c2)
If no AddOns button appears, this typically indicates: 
- Incorrect folder placement 
- Wrong addon version 
- Incorrect folder naming 
- Nesting the addon too deeply

2
## ⚙️ 6. Enable “Load out of date AddOns”
Some addons may show as out-of-date. Enable the option:
AddOns Menu → Load out of date AddOns
![Skärmbild 2025-12-10 015655](https://github.com/user-attachments/assets/615c78ad-7d31-4d75-8f10-fa48f5c7d0a8)
This allows older Classic addons to function properly.

## 🔄 7. Enter the Game
If the addon does not load: 
- Run /reloadui 
- Ensure the addon folder name is correct 
- Verify the .toc
file contains:
```Interface: 11402```

## 🧪 Troubleshooting Checklist

| Problem | Cause | Fix |
|--------|-------|------|
| AddOns button not showing | Wrong folder structure | Fix folder nesting |
| Addon enabled but not working | Wrong WoW version | Use 1.12 addon |
| “Out of date” warning | Normal | Enable "Load out of date AddOns" |
| Addon errors on login | Missing libs | Ensure the addon includes required libraries |
| UI won’t reload | Corrupt SavedVariables | Delete addon file in WTF/Account/.../SavedVariables |

---
## Still having problems?
Give the [automated AddOnsFixer](https://github.com/alchem1ster/AddOnsFixer/releases/tag/0.2.1) a try.

## 📌 Example AddOn Folder Structure (Working)
```
/_classic_era_/
└── Interface/
└──── AddOns/
└──────── FillRaidBots/
│ ├────── FillRaidbots.lua
│ ├────── FillRaidBots.toc
│ ├────── FillRaidBots.xml
│ ├────── fonts/
│ ├────── img/

└──────── PCP/
│ ├──────── PCP.lua
│ ├──────── PCP.xml
│ └──────── PCP.toc

└──────── LootSense/
│ ├──────── LootSense.lua
│ ├──────── LootSense.xml
│ └──────── LootSense.toc```



