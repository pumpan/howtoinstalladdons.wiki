Installing AddOns in WoW Classic Era (1.14.2)
Overview
This document provides a complete, GitHub‑ready guide for installing and managing addons in World of
Warcraft Classic Era (1.14.2). All formatting, headings, code blocks, and structures follow GitHub
Markdown standards.
## 1. Locate Your WoW Installation Folder
Locate your Classic Era (1.14.2) installation directory.
Examples:
C:\Games\World of Warcraft
H:\SoloCraft 1.14 - Full\_classic_era_
D:\WoW
Inside this folder you should see:
Interface/
WDB/
WTF/
Data/
## 2. Open or Create the AddOns Folder
Navigate to:
<Your WoW Folder>/Interface/AddOns
If the folder does not exist, create it as:
AddOns
Capitalization must be exact.
1
## 3. Download AddOns for 1.14.2
Only addons built for Classic Era 1.14.2 are supported.
Common sources: - Classic addon archives - CurseForge mirrors (older versions) - GitHub repositories
hosting Classic addons - Private server addon forums
Most addons are delivered as .zip files.
## 4. Extract the AddOn Correctly
Ensure the extracted folder follows this structure:
<Your WoW Folder>/Interface/AddOns/AddonName/AddonName.toc
Correct Structure
AddOns/FillRaidBots/FillRaidBots.toc
Incorrect Structure
![Skärmbild 2025-12-10 015655](https://github.com/user-attachments/assets/615c78ad-7d31-4d75-8f10-fa48f5c7d0a8)
![Skärmbild 2025-12-10 015509](https://github.com/user-attachments/assets/21274b0f-b574-434d-aae9-5f5a368e83c2)
![Skärmbild 2025-12-10 014912](https://github.com/user-attachments/assets/b69caf3e-0e2f-429a-a703-6b6b9a912465)
AddOns/FillRaidBots_v2.3/FillRaidBots/FillRaidBots.toc
AddOns/FillRaidBots-master/FillRaidBots/FillRaidBots.toc
The addon folder containing the .lua , .xml , and .toc files must be placed directly inside AddOns/ .
## 5. Launch the Game
Open WoW and go to:
Character Select → AddOns
If no AddOns button appears, this typically indicates: - Incorrect folder placement - Wrong addon version -
Incorrect folder naming - Nesting the addon too deeply
2
## 6. Enable "Load out of date AddOns"
Some addons may show as out-of-date. Enable the option:
AddOns Menu → Load out of date AddOns
This allows older Classic addons to function properly.
## 7. Reload and Verify In‑Game
If the addon does not load: - Run /reloadui - Ensure the addon folder name is correct - Verify the .toc
file contains:
Interface: 11402
## 8. Troubleshooting
Problem Cause Solution
AddOns button
missing
Incorrect folder
structure
Fix nesting so addon folder is directly inside
AddOns
Addon not working Unsupported version Use a 1.14.2 addon
"Out of date" warning Normal behavior Enable "Load out of date AddOns"
Errors on login Missing libraries Ensure required libs are included
UI will not reload Corrupted
SavedVariables Delete the addon's SavedVariables entries
## 9. Example Working Directory Tree
<WoW Root>/
└── Interface/
 └── AddOns/
 ├── FillRaidBots/
 │ ├── FillRaidBots.lua
 │ ├── FillRaidBots.xml
 │ ├── FillRaidBots.toc
3
 │ ├── fonts/
 │ └── img/
 ├── PCP/
 │ ├── PCP.lua
 │ ├── PCP.xml
 │ └── PCP.toc
 └── LootSense/
 ├── LootSense.lua
 ├── LootSense.xml
 └── LootSense.toc
## 10. Completion
Your WoW Classic Era 1.14.2 installation is now ready to use addons. This document is fully formatted for
GitHub and suitable for inclusion in a README.md .
4