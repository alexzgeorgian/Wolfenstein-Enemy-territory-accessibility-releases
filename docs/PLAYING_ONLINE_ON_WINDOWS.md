# ET Legacy on Windows: hosting and joining with ZeroTier

## About this guide

This guide gets two Windows computers into the same ET Legacy game over the internet, with the accessibility mode speaking for both players, and without port forwarding.

The trick is a free app called ZeroTier. It makes your two computers behave as if they were on the same home network, even when you are in different cities.

One of you is the host, who starts the game server. The other is the player, who joins. Either of you can be the host.

A Windows player and a Mac player can also play together. Each follows the guide for their own computer, and the ZeroTier network and the game settings work the same way on both. There is a separate guide for the Mac.

## Before you start

You both need these on your computers before the first game.

1. The same version of ET Legacy. The accessibility mode only works with the ET Legacy version it was built for. Its download page currently says ET Legacy 2.86.2, and each release of the mode says which version it needs.
2. The original game files, pak0, pak1 and pak2. The ET Legacy installer can download them for you.
3. The same release of the accessibility mode, for example 1.4.4.17. The mode checks for updates each time the game starts. When it offers a new version, it is best if you both take it.
4. A screen reader if you want one. The mode speaks through NVDA when NVDA is running, and through the speech built into Windows when it is not.

You also need an internet connection on both computers, and about fifteen minutes for the one-time setup.

## Installing ET Legacy on Windows

The accessibility mode needs ET Legacy 2.86.2, the current stable release, published on 11 October 2026. Do this on both computers.

1. In a web browser, go to etlegacy.com and open the Download page.
2. Under Windows, download the installer for ET Legacy 2.86.2. The ET Legacy project says its Windows installers are signed.
3. Run the installer and follow its steps. Let it download the original game files when it offers to.
4. Let it install to the default place, C:\\Program Files\\ETLegacy. The rest of this guide assumes that folder.

### The original game files

ET Legacy needs pak0.pk3, pak1.pk3 and pak2.pk3 from the original Enemy Territory. The installer can copy them for you. You can also download them legally and for free from Splash Damage, the game's original developer.

They go in the etmain folder inside the ET Legacy installation. Put them in one place only. The ET Legacy FAQ warns that having them both in the installation folder and in your Documents folder causes an error.

### Bots

On Windows, the ET Legacy installer puts Omni-Bot, the bot program, in the legacy folder for you, in a folder called omni-bot. If you host with bots and none arrive, Omni-Bot is missing: install ET Legacy again with its own installer. Bots need Omni-Bot 0.91 or newer.

## Installing the accessibility mode on Windows

The mode is one file, zzz\_accessibility.pk3. Both of you put the same file in the same folder.

### Check the version first

Look in the legacy folder of your ET Legacy installation, C:\\Program Files\\ETLegacy\\legacy. There is a file whose name starts with legacy\_v and ends with .pk3. Its version number must match the one the mode's release says it was built for. If it does not, install the right version of ET Legacy first.

### Putting the file in place

1. From the mode's release page, download the zip whose name ends in windows.zip.
2. Unzip it anywhere. It makes one folder.
3. Copy zzz\_accessibility.pk3 from that folder into C:\\Program Files\\ETLegacy\\legacy, next to the legacy\_v file. Windows may ask for administrator permission, because this is inside Program Files.
4. Do not rename the file. Its name is what makes the game load it.

### NVDA

If you use NVDA, copy one more file. In the unzipped folder there is a folder called nvda. Copy nvdaControllerClient.dll from nvda\\x64 for 64-bit ET Legacy, or from nvda\\x86 for 32-bit ET Legacy. Put it next to ETLegacy.exe in C:\\Program Files\\ETLegacy.

Without this file, or with NVDA closed, the mode uses the speech built into Windows, which needs nothing installed.

### The settings file

The zip also has a file called autoexec.cfg. You can skip it: the mode sets its keys, F5, F6 and F8, by itself. If you want a join key, as explained in the joining section, copy it to your Documents folder, into Documents\\ETLegacy\\legacy.

This is a different folder from where the mode goes. The mode goes where the game is installed. The settings file goes in Documents, where ET Legacy keeps your settings. Both are called legacy, but they are not the same place.

If an autoexec.cfg is already there, do not overwrite it. Open both in Notepad and paste the new lines onto the end of yours.

### Updates on Windows

When the mode updates itself, it puts the new file in Documents\\ETLegacy\\legacy, which the game reads first. If you later install a version by hand, put it in that same Documents folder, or delete the copy there. A copy in Documents wins over the one in Program Files.

### How the mode works when you play together

When the host uses the setting Friends join with the plain game, explained in the hosting section, the server does not check anybody's game files. Each of you keeps your own copy of the mode switched on, and both of you hear the game speak.

Many public servers do check files, and on those the game quietly loads its own files instead of the mode, so the speech stops. On your own server, with the setting above, that does not happen.

## One-time setup: ZeroTier

ZeroTier is free for small groups like yours. You set it up once, and after that it runs in the background.

### Step 1: The host creates the network

Only one of you does this part.

1. Go to my.zerotier.com and create a free account.
2. Choose Create A Network.
3. Open the new network and find its Network ID. It is 16 characters long, made of numbers and the letters a to f.
4. Copy the Network ID and send it to the other person.

Leave the network set to private, which is the default. Then nobody can join unless you approve them.

### Step 2: Both of you install ZeroTier

1. Go to zerotier.com, open the Download page and download the Windows installer.
2. Run it and follow the steps.
3. ZeroTier then sits in the notification area, at the bottom right of the screen. With a screen reader, press Windows key and B to move to the notification area, then use the arrow keys to find ZeroTier. It may be inside the hidden icons, behind the Show hidden icons button.

### Step 3: Both of you join the network

1. Open the ZeroTier icon and choose Join New Network.
2. Paste the Network ID and choose Join.
3. Windows may ask whether you want your computer to be discoverable by other devices on this network. Choose Yes. This marks the ZeroTier network as private, which lets the firewall allow the game.

### Step 4: The host approves both computers

This is the step people most often forget.

1. The host goes back to my.zerotier.com and opens the network.
2. In the Members section, both computers should be listed, usually within a minute or two of joining.
3. For each one, turn on the checkbox labelled Auth or Authorized.
4. Give each one a name, so you know which is which.

### Step 5: Write down the host's ZeroTier address

Each computer now has a ZeroTier address: four numbers separated by dots, often starting with 10 or 172. You can find it in the Members list at my.zerotier.com, in the column Managed IPs, or by opening the ZeroTier icon.

The player needs the host's address to join. It normally stays the same, so save it in a note. If it is shown with a slash and a number at the end, ignore that part.

## One-time setup: Windows firewall

The firewall matters most on the host's computer, because the host receives the connection.

### The pop-up when you first host

The first time you host, Windows Security may ask whether to allow ET Legacy on networks. Allow it on Private networks. If the ZeroTier network was not marked as private in Step 3, also allow it on Public networks, or mark the network as private as explained below.

### Checking the ZeroTier network is private

1. Open Settings, then Network and internet.
2. Find the ZeroTier network. It usually appears as an Ethernet connection, sometimes named after your ZeroTier network.
3. Open it and set the network profile type to Private.

### Allowing the game by hand

If you chose not to allow ET Legacy when asked:

1. Open the Start menu and search for Allow an app through Windows Firewall.
2. Choose Change settings.
3. Find ET Legacy in the list and turn on both Private and Public. If it is not listed, choose Allow another app and select ETLegacy.exe in C:\\Program Files\\ETLegacy.
4. Choose OK.

If you use another security program with its own firewall, it may also need to allow ET Legacy.

## Hosting the server

The host does everything in this section, all from the game's spoken menus. Make sure ZeroTier is running first.

### Step 1: Check the Hosting page

You only need to check this once, because the game remembers it.

1. Start ET Legacy.
2. Go to Options, then Accessibility, then Hosting.
3. Friends join with the plain game: set it to Yes. Yes is the default. This turns off the server's file check and downloads, which keeps the accessibility mode on for both of you.
4. Bots: choose None for just the two of you, or a number if you want bots as well. You get exactly that many bots, shared between the teams, however many friends join.
5. Bot skill: choose how well the bots aim and move, from Easiest to Hardest.
6. Lock on to enemies by itself: Yes by default. In a game you host, an enemy coming into sight is locked on to without pressing a key.

### Step 2: Start the server

1. Go back to the main menu and choose Host Game.
2. Choose the map.
3. Leave Auto-Configure Server set to No. Its competition settings turn the file check back on, which would switch the mode off for your friend.
4. Choose Start Server. The map loads and you are in the game.

If Windows Security asks about the network, allow ET Legacy, as described in the firewall section.

### Step 3: Tell the player you are ready

Send the player a message that the server is up. They join using your ZeroTier address. The server uses the standard port, 27960, so the player does not need to add a port number.

### Bots during the match

Press Escape to open the menu, and change Bots on the Hosting page. The game says the new number, for example 6 bots now. In a match you started with no bots, they arrive with the next map. If no bots have arrived half a minute after the map loads, Omni-Bot is missing from your installation.

## Joining the server

The player does everything in this section. Make sure ZeroTier is running, and that the host has said the server is up.

### One-time setting: turn off Get Missing Files

1. Start ET Legacy.
2. Go to Options, then System.
3. Set Get Missing Files to Disabled.

Without this, your game may ask the host's server for files, the server says no, and the game gives up on joining. The ET Legacy download page also warns that mods downloaded from game servers may not be secure, which is one more reason to keep it off.

There are four ways to join. The first is all spoken menus. The others are for when the server does not show up in the list.

### Way 1: The LAN list in Play Online

1. In the main menu, choose Play Online.
2. Set the source to LAN.
3. Refresh the list. When the refresh ends, the game says how many servers it found.
4. Arrow through the list. Each server is spoken with its name, map, game type and players.
5. Choose the host's server and join.

This may or may not work over ZeroTier, because the LAN search was made for one home network. If the game finds no servers, use Way 2 or Way 3.

### Way 2: A join shortcut on the desktop

This makes a desktop shortcut that starts ET Legacy and joins the host straight away.

1. Right-click an empty part of the desktop, or press Shift and F10 there, and choose New, then Shortcut.
2. In the location box, type this line, with the host's ZeroTier address in place of the example numbers:

`"C:\Program Files\ETLegacy\ETLegacy.exe" +connect 10.147.17.5`

3. Choose Next, name the shortcut, for example Join ET game, and choose Finish.
4. Close ET Legacy if it is open, then open the shortcut.

The game starts and connects. The loading screen is spoken: Connecting to, then Awaiting challenge, then Connected, Awaiting game state.

If ET Legacy is installed somewhere else, change the path to match. The quotes around the path are needed because of the space in Program Files.

### Way 3: A join key in autoexec.cfg

This turns one key into a join button. You set it up once in Notepad.

1. Open File Explorer, go to Documents, then ETLegacy, then legacy.
2. Open autoexec.cfg in Notepad. If it is not there, copy it from the mode's zip first, as explained in the installation section.
3. At the end of the file, add a new line like this, with the host's ZeroTier address:

`bind F10 "connect 10.147.17.5"`

4. Save the file and restart the game.
5. From the main menu, press F10 to join.

F10 is only an example. Choose a key that nothing else uses. You can check which keys are taken on Options, then Accessibility, then Key Binds. Avoid F5, F6, F8 and F9, which the mode uses, and F7, which the game uses.

### Way 4: The console

The console works, but the game draws it itself, so your screen reader does not read back what you type. The mode only says Console open when it opens and Console closed when it closes.

1. Stay on the main menu.
2. Press Shift and Escape together. This is more reliable than the key below Escape, which sits in different places on different keyboards.
3. Type the word connect, a space, and the host's ZeroTier address. For example, connect 10.147.17.5
4. Press Enter.

### Saving the server as a favourite

Once you have joined, you can add the server to your favourites, and next time find it under the Favourites source in Play Online, with every entry spoken. The add-favourite window shows the address of the server you are on, and the mode reads that window aloud.

## Troubleshooting

Listen to what the loading screen says. Where it stops tells you what is wrong.

### It stays on Awaiting challenge or Connecting

The player's computer cannot reach the host's computer.

1. Check that both computers are approved in the Members list at my.zerotier.com.
2. Check that ZeroTier is running on both and shows the network as connected.
3. Check that the player used the host's ZeroTier address, not the host's home internet address and not their own.
4. Check the host's firewall, and that the ZeroTier network is set to Private.

### Test the connection without the game

1. On the player's computer, open the Start menu, type cmd and press Enter. This opens Command Prompt.
2. Type ping, a space, and the host's ZeroTier address. For example: `ping 10.147.17.5`
3. Press Enter. Replies with a time in milliseconds mean the connection works, and the problem is in the game or the firewall.
4. Request timed out four times means ZeroTier is not connecting, or the host's firewall blocks ping.

Windows blocks ping by default on many computers even when the game would work. A failed ping is a hint, not proof.

### The game gives up joining, or talks about missing files

The player's game is asking the server for files. Set Options, System, Get Missing Files to Disabled, and join again.

### The player joins, but the speech stops

The server is checking files. The host should check that Friends join with the plain game is Yes on the Hosting page, and that Auto-Configure Server was left at No. Then start the server again.

### No speech at all, even in the menus

1. Check that zzz\_accessibility.pk3 is in the legacy folder, with its name unchanged.
2. Check that the legacy\_v file in that folder has the version the mode needs.
3. If you use NVDA and hear the Windows voice instead, check that nvdaControllerClient.dll is next to ETLegacy.exe, and that it is the 64-bit or 32-bit one to match your game.

### It worked before but not today

1. Check that both of you are on the same ET Legacy version and the same release of the mode.
2. Check that the host's computer has not gone to sleep.
3. Check whether the host's ZeroTier address has changed. If it did, update your shortcut or join key.

### You are in the same house

If both computers are on the same home network, you do not need ZeroTier. The LAN list in Play Online should show the server.

## Game night routine, short version

### For the host

1. Check that ZeroTier is connected.
2. Start ET Legacy. If the mode offers an update, agree with the player whether you both take it.
3. Choose Host Game, pick a map, leave Auto-Configure Server at No, and choose Start Server.
4. Tell the player the server is up.

### For the player

1. Check that ZeroTier is connected.
2. Join in whichever way works for you: the LAN or Favourites list, your join shortcut, or your join key.
3. Listen to the loading screen until you hear Connected, Awaiting game state.

## Sources

The instructions for the accessibility mode come from its README and install guide in the [accessibility mode's release repository](https://github.com/alexzgeorgian/Wolfenstein-Enemy-territory-accessibility-releases).

The ET Legacy version, downloads and safety note come from the [ET Legacy download page](https://www.etlegacy.com/download). The notes on the original game files and signed Windows installers come from the [ET Legacy FAQ](https://github.com/etlegacy/etlegacy/wiki/FAQ) and the [ET Legacy repository](https://github.com/etlegacy/etlegacy).

The ZeroTier and Windows firewall steps are general instructions, not taken from these pages. Names of buttons may differ slightly from what you hear.
