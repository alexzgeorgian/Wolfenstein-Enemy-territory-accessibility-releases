# ET Legacy on Mac: hosting and joining with ZeroTier

## About this guide

This guide gets two Macs into the same ET Legacy game over the internet, without port forwarding and without the server browser.

The trick is a free app called ZeroTier. It makes your two Macs behave as if they were on the same home network, even when you are in different cities.

One of you is the host. The host starts the game server on their Mac. The other person is the player who joins. Either of you can be the host, and you can swap on different nights.

The guide is split into one-time setup, which you do once, and the game night steps, which you repeat each time. The last section is a short version of the game night routine.

## Before you start

Both of you install ET Legacy and the accessibility mode first, as the README explains under Install on a Mac. The full install guide, INSTALL.md, is in the Mac zip. This guide starts where those end.

To play together, you need the same version of ET Legacy and the same release of the mode. The mode checks for updates each time the game starts. When it offers a new version, it is best if you both take it.

Bots are optional. If you want them, the host follows the steps under Step three: bots in INSTALL.md.

You also need an internet connection on both Macs, and about ten minutes for the one-time setup below.

### Why the mode keeps speaking on your own server

When the host uses the setting Friends join with the plain game, explained in the hosting section, the server does not check anybody's game files. Each of you keeps your own copy of the mode switched on, and both of you hear the game speak.

Many public servers do check files, and on those the game quietly loads its own files instead of the mode, so the speech stops. On your own server, with that setting, it does not happen.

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

Run the two xattr lines in the README, under If ET Legacy stops answering on a Mac, then start the game again.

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

Installing ET Legacy and the mode is covered by the README there. ET Legacy itself is downloaded from the [ET Legacy download page](https://www.etlegacy.com/download). For help with ET Legacy itself, see the [ET Legacy FAQ](https://github.com/etlegacy/etlegacy/wiki/FAQ).

The ZeroTier and Mac firewall steps are general instructions, not taken from these pages. The names of buttons may differ slightly from what you hear.
