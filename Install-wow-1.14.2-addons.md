- [Locate Your WoW Folder](Install-wow-1.14.2-addons#1-locate-your-wow-installation-folder)
- [Open the AddOns Folder](Install-wow-1.14.2-addons#2-open-the-addons-folder)
- [Download AddOns](Install-wow-1.14.2-addons#3-download-addons-for-wow-1142)
- [Extract the AddOn Correctly](Install-wow-1.14.2-addons#4-extract-the-addon-correctly)
- [Launch the Game](Install-wow-1.14.2-addons#5-launch-the-game)
- [Example AddOn Folder Structure](Install-wow-1.14.2-addons#-example-addon-folder-structure-working)
- [Troubleshooting](Install-wow-1.14.2-addons#-troubleshooting-checklist)


## 1. Locate Your WoW Installation Folder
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
## 2. Open or Create the AddOns Folder
Navigate to:
```
<Your WoW Folder>/Interface/AddOns
```
If the folder does not exist, create it as:
AddOns
Capitalization must be exact.
1
## 3. Download AddOns for 1.14.2
Only addons built for Classic Era 1.14.2 are supported.
Common sources: 
- Classic addon archives 
- CurseForge mirrors (older versions) 
- GitHub repositories
hosting Classic addons 
- Private server addon forums
Most addons are delivered as .zip files.

## 4. Extract the AddOn Correctly
Ensure the extracted folder follows this structure:
<Your WoW Folder>/Interface/AddOns/AddonName/AddonName.toc
![Skärmbild 2025-12-10 014912](https://github.com/user-attachments/assets/b69caf3e-0e2f-429a-a703-6b6b9a912465)
Correct Structure
```AddOns/FillRaidBots/FillRaidBots.toc```

Incorrect Structure
```
AddOns/FillRaidBots_v2.3/FillRaidBots/FillRaidBots.toc
AddOns/FillRaidBots-master/FillRaidBots/FillRaidBots.toc
```
The addon folder containing the .lua , .xml , and .toc files must be placed directly inside AddOns/ .

## 5. Launch the Game
Open WoW and go to:
Character Select → AddOns
![Skärmbild 2025-12-10 015509](https://github.com/user-attachments/assets/21274b0f-b574-434d-aae9-5f5a368e83c2)
If no AddOns button appears, this typically indicates: 
- Incorrect folder placement 
- Wrong addon version 
- Incorrect folder naming 
- Nesting the addon too deeply

2
## 6. Enable "Load out of date AddOns"
Some addons may show as out-of-date. Enable the option:
AddOns Menu → Load out of date AddOns
![Skärmbild 2025-12-10 015655](https://github.com/user-attachments/assets/615c78ad-7d31-4d75-8f10-fa48f5c7d0a8)
This allows older Classic addons to function properly.

## 7. Reload and Verify In‑Game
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
