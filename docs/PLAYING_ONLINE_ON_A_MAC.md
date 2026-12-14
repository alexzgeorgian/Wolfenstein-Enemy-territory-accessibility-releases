# ET Legacy on Mac: hosting and joining with ZeroTier

## About this guide

This guide gets two Macs into the same ET Legacy game over the internet, without port forwarding and without the server browser.

The trick is a free app called ZeroTier. It makes your two Macs behave as if they were on the same home network, even when you are in different cities.

One of you is the host. The host starts the game server on their Mac. The other person is the player who joins. Either of you can be the host, and you can swap on different nights.

The guide is split into one-time setup, which you do once, and the game night steps, which you repeat each time. The last section is a short version of the game night routine.

## Before you start

You both need three things on your Macs before the first game.

1. The same version of ET Legacy. The accessibility mode only works with the ET Legacy version it was built for. Its download page currently says ET Legacy 2.86.2, and each release of the mode says which version it needs.
2. The original game files, pak0, pak1 and pak2. Starting ET Legacy once makes its folders and can fetch them.
3. The same release of the accessibility mode, for example 1.4.4.17. The mode checks for updates each time the game starts. When it offers a new version, it is best if you both take it, so you stay on the same release.

You also need an internet connection on both Macs, and about ten minutes for the one-time setup.

If you want bots in your games, the host also needs Omni-bot, because the Mac version of ET Legacy comes without bot support. The mode's own guide, INSTALL.md in the Mac zip, has the steps under Step three: bots. Bots are optional. Two friends can play without them.

## Installing ET Legacy on a Mac

The accessibility mode needs ET Legacy 2.86.2. It is the current stable release, called Taking Fire, published on 11 October 2026. Do this on both Macs.

### Downloading the game

1. In Safari, go to etlegacy.com and open the Download page.
2. Under macOS, choose the installer, the file named etlegacy-v2.86.2.dmg. It is about 48 megabytes. There is also a tar.gz archive, but the installer is simpler.
3. The same download works on Apple Silicon Macs and on Intel Macs.
4. Open the downloaded dmg file and drag ET Legacy into your Applications folder.

The download page lists no minimum macOS version.

### If the Mac will not open the game

The ET Legacy download page says nothing about Gatekeeper or app signing. If macOS refuses to open the app, or the game hangs on its first start, use the two xattr lines in the installation section of this guide. They come from the accessibility mode's own instructions and clear the Mac's hold on files downloaded from the web.

### The original game files

ET Legacy needs three files from the original Enemy Territory: pak0.pk3, pak1.pk3 and pak2.pk3. The ET Legacy installer can copy them for you. You can also download them legally and for free from Splash Damage, the game's original developer.

They go in the etmain folder of the ET Legacy installation itself. Put them in one place only. The ET Legacy FAQ warns that having them both in the installation folder and in your own Library folder causes an error.

Strictly, ET Legacy's own mod only needs pak0.pk3, but other mods may need all three, so it is simplest to have all three.

### Bots

If you want bots, they need Omni-Bot version 0.91 or newer. The accessibility mode's guide says the Mac version of ET Legacy comes without bot support, and explains how to add Omni-Bot in its section Step three: bots.

### A safety note from ET Legacy

The ET Legacy download page warns that mods downloaded from game servers may not be secure. That is one more good reason for the player to keep Get Missing Files set to Disabled, as explained in the joining section.

## One-time setup: ZeroTier

ZeroTier is free for small groups like yours. You only set it up once. After that it stays on in the background.

### Step 1: The host creates the network

Only one of you does this part. It is easiest if the usual host does it.

1. Go to my.zerotier.com in Safari and create a free account.
2. Choose Create A Network. ZeroTier makes a network with a random name.
3. Open the new network. At the top you will find its Network ID. It is 16 characters long, made of numbers and the letters a to f.
4. Copy the Network ID and send it to the other person by message or email.

You can rename the network to something easy to recognise, for example ET with friends. Leave the other network settings as they are. The default setting is private, which means nobody can join unless you approve them.

### Step 2: Both of you install ZeroTier

1. Go to zerotier.com, open the Download page and download the macOS version.
2. Open the downloaded file and follow the installer.
3. If macOS asks to allow a system extension or a network extension, allow it. You may need to go to System Settings, then Privacy and Security, and allow it there.
4. When it is installed, ZeroTier appears as an icon in the menu bar at the top right of the screen. With VoiceOver, you can reach the menu bar extras with VoiceOver key plus M pressed twice.

### Step 3: Both of you join the network

1. Open the ZeroTier menu bar icon.
2. Choose Join New Network.
3. Paste the Network ID and confirm.

At this point you are joined, but not yet allowed in. That is the next step.

### Step 4: The host approves both Macs

This is the step people most often forget.

1. The host goes back to my.zerotier.com and opens the network.
2. Move down to the Members section. Both Macs should be listed there, usually one or two minutes after joining.
3. For each Mac, turn on the checkbox labelled Auth or Authorized.
4. Give each member a short name in the Name field, for example the owner's name, so you know which Mac is which.

### Step 5: Write down the ZeroTier addresses

Once approved, each Mac gets its own ZeroTier address. It is a set of four numbers separated by dots, often starting with 10 or 172.

You can find it in two places. On the Members list at my.zerotier.com, in the column called Managed IPs. Or in the ZeroTier menu bar icon, under the network's name, labelled Managed Addresses.

The important one is the host's ZeroTier address. The player will type it to join. It normally stays the same, so you can save it in a note and reuse it every time.

The address may be shown with a slash and a number at the end, such as slash 24. Ignore that part. Only the four numbers separated by dots are the address.

## One-time setup: Mac firewall

The firewall matters most on the host's Mac, because the host receives the incoming connection. It does no harm for both of you to check it.

### Check whether the firewall is on

1. Open System Settings.
2. Go to Network, then Firewall.
3. If the firewall is off, there is nothing to do. Skip to the next section.

### If the firewall is on

1. In the Firewall settings, choose Options.
2. Choose the Add button and select the ET Legacy app from your Applications folder.
3. Make sure it is set to Allow incoming connections.
4. Make sure Block all incoming connections is turned off. That setting overrides everything else.

### The pop-up when you first host

The first time you host a game, macOS may ask whether ET Legacy should accept incoming network connections. Choose Allow. If you choose Deny by mistake, go back to the Firewall options above and change it to Allow.

If you use a separate security app, such as an antivirus with its own firewall, it may also need to allow ET Legacy.

## Installing the accessibility mode on both Macs

The accessibility mode is one file, zzz\_accessibility.pk3. You both put the same file in the same folder. Nothing special is needed when starting the game.

### Putting the file in place

1. Download the zip whose name ends in mac.zip from the release page, and open it. The Mac unzips it into a folder.
2. In Finder, choose Go, then Go to Folder. The shortcut is Command Shift G.
3. Type this path and press Return:

`~/Library/Application Support/etlegacy/legacy`

4. Copy zzz\_accessibility.pk3 from the unzipped folder into that folder.
5. Do not rename the file. Its name is what makes the game load it.
6. Start ET Legacy. With VoiceOver on, the game speaks through VoiceOver.

### If ET Legacy hangs on the Mac

If ET Legacy stops answering when it starts, the Mac may be holding back files that came from the web. Quit the game, open Terminal, and run these two lines one at a time. Then start the game again.

`xattr -cr /Applications/ET*Legacy*.app`

`xattr -cr "$HOME/Library/Application Support/etlegacy/legacy"`

### How the mode works when you play together

When the host uses the setting Friends join with the plain game, explained in the hosting section, the server does not check anybody's game files. That means each of you keeps your own copy of the mode switched on, and both of you hear the game speak.

This is also why many public servers switch the mode off. They check that every player's files match the server's, and then the game quietly loads its own files instead of the mode. On your own server, with the setting above, that does not happen.

## Hosting the server

The host does everything in this section, all from the game's spoken menus. Make sure ZeroTier is running first. Its menu bar icon should show your network as connected.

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

The first time you host, macOS may ask whether ET Legacy should accept incoming network connections. Choose Allow.

### Step 3: Tell the player you are ready

Send the player a message that the server is up. They join using your ZeroTier address, as described in the next section.

The server uses the standard port, 27960, so the player does not need to add a port number.

### Bots during the match

You can change the number of bots while you play. Press Escape to open the menu, and change Bots on the Hosting page. The game says the new number, for example 6 bots now. In a match you started with no bots, they arrive with the next map.

If no bots have arrived half a minute after the map loads, Omni-bot is missing. See the bots steps in the mode's own guide, INSTALL.md.

## Joining the server

The player does everything in this section. Make sure ZeroTier is running and connected, and that the host has said the server is up.

### One-time setting: turn off Get Missing Files

Do this once, before your first join.

1. Start ET Legacy.
2. Go to Options, then System.
3. Set Get Missing Files to Disabled.

Without this, your game may ask the host's server for files, the server says no, and the game gives up on joining.

There are four ways to join. The first is all spoken menus. The others are for when the server does not show up in the list.

### Way 1: The LAN list in Play Online

1. In the main menu, choose Play Online.
2. Set the source to LAN.
3. Refresh the list. When the refresh ends, the game says how many servers it found.
4. Arrow through the list. Each server is spoken with its name, map, game type and players.
5. Choose the host's server and join.

This may or may not work over ZeroTier, because the LAN search was made for one home network. If the game finds no servers, use Way 2 or Way 3.

### Way 2: A join command in Terminal

This starts ET Legacy and joins the host straight away. Terminal works well with VoiceOver, so you can hear and check what you typed.

1. Quit ET Legacy if it is open.
2. Open Terminal.
3. Type this line, with the host's ZeroTier address in place of the example numbers, and press Return:

`open -a /Applications/ET*Legacy*.app --args +connect 10.147.17.5`

4. The game starts and connects. The loading screen is spoken: Connecting to, then Awaiting challenge, then Connected, Awaiting game state.

Save the line in a note with the real address. Next time, copy it, paste it into Terminal and press Return.

### Way 3: A join key in autoexec.cfg

This turns one key into a join button. You set it up once in a text file, using TextEdit, which works with VoiceOver.

1. In Finder, choose Go, then Go to Folder, and type:

`~/Library/Application Support/etlegacy/legacy`

2. Open the file autoexec.cfg with TextEdit. The mode put this file there when you installed it.
3. At the end of the file, add a new line like this, with the host's ZeroTier address in place of the example numbers:

`bind F10 "connect 10.147.17.5"`

4. Save the file and restart the game.
5. From the main menu, press F10 to join.

F10 is only an example. Choose a key that nothing else uses. You can check which keys are taken on Options, then Accessibility, then Key Binds. Avoid F5, F6, F8 and F9, which the mode uses, and F7, which the game uses.

### Way 4: The console

The console works, but it is drawn by the game itself, so VoiceOver does not read back what you type. The mode only says Console open when it opens and Console closed when it closes. Use this way if you are comfortable typing without feedback.

1. Stay on the main menu.
2. Press Shift and Escape together. This is more reliable than the key beside 1, which sits in different places on different keyboards.
3. Type the word connect, a space, and the host's ZeroTier address. For example, connect 10.147.17.5
4. Press Return.

### Saving the server as a favourite

Once you have joined, you can add the server to your favourites, and next time find it under the Favourites source in Play Online, with every entry spoken. The add-favourite window shows the address of the server you are on, and the mode reads that window aloud.

## Troubleshooting

Listen to what the loading screen says. The mode reads it aloud, and where it stops tells you what is wrong.

### It stays on Awaiting challenge or Connecting

This means the player's Mac cannot reach the host's Mac.

1. Check that both Macs are approved in the Members list at my.zerotier.com. The Auth checkbox must be on for both.
2. Check that ZeroTier is running on both Macs and shows the network as connected.
3. Check that the player used the host's ZeroTier address, not the host's home internet address and not the player's own address.
4. Check the host's firewall, as described in the firewall section.

### Test the connection without the game

The player can check whether the two Macs can reach each other at all.

1. Open Terminal.
2. Type ping, a space, and the host's ZeroTier address. For example: `ping 10.147.17.5`
3. Press Return. If lines appear with a time in milliseconds, the connection works and the problem is in the game or the firewall.
4. If you hear Request timeout over and over, ZeroTier is not connecting. Go back to the ZeroTier steps.
5. Press Control and C to stop the test.

The Mac firewall's stealth mode can block ping even when the game would work. A failed ping is a hint, not proof.

### The game gives up joining, or talks about missing files

The player's game is asking the server for files. Set Options, System, Get Missing Files to Disabled, and join again.

### The player joins, but the speech stops

The server is checking files, so the player's game switched to its plain files. The host should check that Friends join with the plain game is set to Yes on the Hosting page, and that Auto-Configure Server was left at No. Then start the server again.

### It worked before but not today

1. Check that both of you are on the same ET Legacy version and the same release of the mode. An update on only one Mac can cause this.
2. Check that the host's Mac has not gone to sleep.
3. Check whether the host's ZeroTier address has changed on the Members list. If it did, update your saved Terminal line or join key.

### ET Legacy hangs when it starts

Run the two xattr lines from the installation section, then start the game again.

### You are in the same house

If both Macs are on the same home Wi-Fi, you do not need ZeroTier at all. The LAN list in Play Online should show the server.

## Game night routine, short version

Once the one-time setup is done, this is all you repeat each time.

### For the host

1. Check that ZeroTier is connected.
2. Start ET Legacy. If the mode offers an update, agree with the player whether you both take it.
3. Choose Host Game, pick a map, leave Auto-Configure Server at No, and choose Start Server.
4. Tell the player the server is up.

### For the player

1. Check that ZeroTier is connected.
2. Join in whichever way works for you: the LAN or Favourites list in Play Online, your saved Terminal line, or your join key.
3. Listen to the loading screen until you hear Connected, Awaiting game state. Then you are in.

## Sources

The instructions for the accessibility mode come from its own README and its install guide, INSTALL.md, in the [accessibility mode's release repository](https://github.com/alexzgeorgian/Wolfenstein-Enemy-territory-accessibility-releases).

The ET Legacy version, downloads and safety note come from the [ET Legacy download page](https://www.etlegacy.com/download). The notes on the original game files come from the [ET Legacy FAQ](https://github.com/etlegacy/etlegacy/wiki/FAQ).

The ZeroTier and Mac firewall steps are general instructions, not taken from these pages. The names of buttons may differ slightly from what you hear.
