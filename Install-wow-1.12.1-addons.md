Welcome to the howtoinstalladdons wiki!
# Table of Contents — How to Install AddOns in WoW 1.12.1 (Vanilla)

- [📁 1. Locate Your WoW Installation Folder](#-1-locate-your-wow-installation-folder)
- [📂 2. Open the AddOns Folder](#-2-open-the-addons-folder)
- [📦 3. Download AddOns for WoW 1.12.1](#-3-download-addons-for-wow-1121)
- [📤 4. Extract the AddOn Correctly](#-4-extract-the-addon-correctly)
  - [✔️ Correct Structure](#-correct-structure)
  - [❌ Incorrect Structure](#-incorrect-structure)
- [▶️ 5. Launch the Game](#️-5-launch-the-game)
- [⚙️ 6. Enable “Load out of date AddOns”](#-6-enable-load-out-of-date-addons)
- [🔄 7. Enter the Game](#-7-enter-the-game)
- [🧪 Troubleshooting Checklist](#-troubleshooting-checklist)
- [Still having problems?](#Still-having-problems?)
- [📌 Example AddOn Folder Structure (Working)](#-example-addon-folder-structure-working)
- [✔️ Done!](#️-done)


# How to Install AddOns in World of Warcraft 1.12.1 (Vanilla)

This guide explains how to correctly install addons for WoW patch **1.12.1**, commonly used on private Vanilla servers.

---

## 📁 1. Locate Your WoW Installation Folder

Find the folder where your 1.12.1 client is installed. Examples:
```
C:\Games\World of Warcraft
C:\Program Files (x86)\World of Warcraft
D:\WoW\
```
Inside it, you should see:
```
Interface/
WDB/
WTF/
Data/
```


---

## 📂 2. Open the AddOns Folder

Navigate to:
```
World of Warcraft\Interface\AddOns
```


If the `AddOns` folder does not exist, create it manually:

- Inside `Interface/`, create a folder named **AddOns**
- The name must be exactly: `AddOns` (capital A, capital O)

---

## 📦 3. Download AddOns for WoW 1.12.1

Only addons built for **Vanilla (patch 1.12)** will work.

You can find them on:
- My own 
https://github.com/pumpan
- Legacy addon archives
https://legacy-wow.com/vanilla-addons/
- TurtleWow
https://turtle-wow.fandom.com/wiki/Addons#Full_Addons_List
- GitHub repositories for Vanilla UI mods


Addons usually come as `.zip` files.

---

## 📤 4. Extract the AddOn Correctly

Unzip the addon and ensure the folder structure looks like this:
![Skärmbild 2025-12-10 014912](https://github.com/user-attachments/assets/b69caf3e-0e2f-429a-a703-6b6b9a912465)

```World of Warcraft\Interface\AddOns\AddonName\AddonName.toc```



### ✔️ Correct Structure
```
AddOns\FillRaidBots\FillRaidBots.toc
```

### ❌ Incorrect Structure
```
AddOns\FillRaidBots_v2.3\FillRaidBots\FillRaidBots.toc
AddOns\FillRaidBots-master\FillRaidBots\FillRaidBots.toc
```


**Important:**  
The folder that contains all the files must be placed **directly** inside `AddOns`.

---

## ▶️ 5. Launch the Game

Start WoW normally, then go to:

**Character Select → AddOns (button in the bottom-left)**
![Skärmbild 2025-12-10 015509](https://github.com/user-attachments/assets/21274b0f-b574-434d-aae9-5f5a368e83c2)

If the AddOns button is missing:

- Wrong folder location  
- Wrong folder naming  
- Wrong addon version  
- Addon folder nested incorrectly  

---

## ⚙️ 6. Enable “Load out of date AddOns”

Some 1.12.1 addons are technically “out of date.”  
Enable this:

1. Open the AddOns menu
2. Check **Load out of date AddOns**

Otherwise many addons will appear disabled.
![Skärmbild 2025-12-10 015655](https://github.com/user-attachments/assets/615c78ad-7d31-4d75-8f10-fa48f5c7d0a8)
---

## 🔄 7. Enter the Game

If the addon doesn’t load:

- Type `/reloadui`
- Check for errors in the `.toc` file path
- Ensure the `.toc` file includes the correct interface line:

Interface: 11200


---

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
World of Warcraft/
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


---



## ✔️ Done!

You're now ready to install and manage addons in WoW 1.12.1.

