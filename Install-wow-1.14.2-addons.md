<html><body>
<!--StartFragment--><html><head></head><body><hr>
<h2>📁 1. Locate Your WoW Installation Folder</h2>
<p>Find the folder where your 1.14.2 client is installed. Examples:</p>
<pre><code>C:\Games\World of Warcraft
H:\SoloCraft 1.14 - Full\_classic_era_\
D:\WoW\
</code></pre>
<p>Inside it, you should see:</p>
<pre><code>Interface/
WDB/
WTF/
Data/
</code></pre>
<hr>
<h2>📂 2. Open the AddOns Folder</h2>
<p>Navigate to:</p>
<pre><code>\SoloCraft 1.14 - Full\_classic_era_\Interface\AddOns
</code></pre>
<p>If the <code>AddOns</code> folder does not exist, create it manually:</p>
<ul>
<li>
<p>Inside <code>Interface/</code>, create a folder named <strong>AddOns</strong></p>
</li>
<li>
<p>The name must be exactly: <code>AddOns</code> (capital A, capital O)</p>
</li>
</ul>
<hr>
<h2>📦 3. Download AddOns for WoW 1.14.2</h2>
<p>Only addons built for <strong>Classic Era (patch 1.14.2)</strong> will work.</p>
<p>You can find them on:</p>
<ul>
<li>
<p>Classic addon archives</p>
</li>
<li>
<p>Old CurseForge mirrors</p>
</li>
<li>
<p>GitHub repositories for Classic UI mods</p>
</li>
<li>
<p>Private server forums (Warmane, Kronos, etc.)</p>
</li>
</ul>
<p>Addons usually come as <code>.zip</code> files.</p>
<hr>
<h2>📤 4. Extract the AddOn Correctly</h2>
<p>Unzip the addon and ensure the folder structure looks like this:</p>
<pre><code>\SoloCraft 1.14 - Full\_classic_era_\Interface\AddOns\AddonName\AddonName.toc
</code></pre>
![Skärmbild 2025-12-10 030149](https://github.com/user-attachments/assets/be3cdec0-1979-4518-a936-6439a543b204)
<h3>✔️ Correct Structure</h3>
<pre><code>AddOns\FillRaidBots\FillRaidBots.toc
</code></pre>
<h3>❌ Incorrect Structure</h3>
<pre><code>AddOns\FillRaidBots_v2.3\FillRaidBots\FillRaidBots.toc
AddOns\FillRaidBots-master\FillRaidBots\FillRaidBots.toc
</code></pre>
<p><strong>Important:</strong><br>
The folder that contains all the files must be placed <strong>directly</strong> inside <code>AddOns</code>.</p>
<hr>
<h2>▶️ 5. Launch the Game</h2>
<p>Start WoW normally, then go to:</p>
<p><strong>Character Select → AddOns (button in the bottom-left)</strong></p>
![Skärmbild 2025-12-10 015509](https://github.com/user-attachments/assets/f100839a-aca4-48c7-a6cc-b2411952b654)

<p>If the AddOns button is missing:</p>
<ul>
<li>
<p>Wrong folder location</p>
</li>
<li>
<p>Wrong folder naming</p>
</li>
<li>
<p>Wrong addon version</p>
</li>
<li>
<p>Addon folder nested incorrectly</p>
</li>
</ul>
<hr>


<h2>⚙️ 6. Enable “Load out of date AddOns”</h2>
<p>Some 1.14.2 addons may appear “out of date.”<br>
Enable this:</p>
<ol>
<li>
<p>Open the AddOns menu</p>
</li>
<li>
<p>Check <strong>Load out of date AddOns</strong></p>
</li>
</ol>
<p>Otherwise many addons will appear disabled.</p>
![Skärmbild 2025-12-10 015655](https://github.com/user-attachments/assets/190a6033-4594-4c5f-aec7-49cd2c0a4c11)
<hr>
<h2>🔄 7. Enter the Game</h2>
<p>If the addon doesn’t load:</p>
<ul>

<li>
<p>Type <code>/reloadui</code></p>
</li>
<li>
<p>Check for errors in the <code>.toc</code> file path</p>
</li>
<li>
<p>Ensure the <code>.toc</code> file includes the correct interface line:</p>
</li>
</ul>
<pre><code>Interface: 11402
</code></pre>
<hr>
<h2>🧪 Troubleshooting Checklist</h2>

Problem | Cause | Fix
-- | -- | --
AddOns button not showing | Wrong folder structure | Fix folder nesting
Addon enabled but not working | Wrong WoW version | Use 1.14.2 addon
“Out of date” warning | Normal | Enable "Load out of date AddOns"
Addon errors on login | Missing libs | Ensure the addon includes required libraries
UI won’t reload | Corrupt SavedVariables | Delete addon file in WTF/Account/.../SavedVariables


<hr>
<h2>📌 Example AddOn Folder Structure (Working)</h2>
<pre><code>/SoloCraft 1.14 - Full/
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
│ └──────── LootSense.toc
</code></pre>
<hr>
<h2>✔️ Done!</h2>
<p>You're now ready to install and manage addons in WoW 1.14.2.</p></body></html><!--EndFragment-->
</body>
</html>