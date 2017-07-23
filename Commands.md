## Overview

AudioConnect commands start with `/ac` or `/audioconnect`.

Use `/ac help` for command details in-game or in-console.

`<argument>` is a required argument.  
`[argument]` is an optional argument.

**Index:**
* [Connect](https://github.com/DeadmanDungeons/AudioConnect/wiki/commands#connect)
* [Mute](https://github.com/DeadmanDungeons/AudioConnect/wiki/commands#mute)
* [Unmute](https://github.com/DeadmanDungeons/AudioConnect/wiki/commands#unmute)
* [List Players](https://github.com/DeadmanDungeons/AudioConnect/wiki/commands#list-players)
* [List Regions](https://github.com/DeadmanDungeons/AudioConnect/wiki/commands#list-regions)
* [List Audio](https://github.com/DeadmanDungeons/AudioConnect/wiki/commands#list-audio)
* [Send All](https://github.com/DeadmanDungeons/AudioConnect/wiki/commands#send-all)
* [Send Player](https://github.com/DeadmanDungeons/AudioConnect/wiki/commands#send-player)
* [Verify](https://github.com/DeadmanDungeons/AudioConnect/wiki/commands#verify)
* [Import](https://github.com/DeadmanDungeons/AudioConnect/wiki/commands#import)
* [Reload](https://github.com/DeadmanDungeons/AudioConnect/wiki/commands#reload)

---

# Connect

**Usage:** `/ac connect`  
**Aliases:** `/audio`, `/music`  
**Executable:** in-game  
**Description:**  
Get the connection URL to your dynamic audio stream for this server

# Mute

**Usage:** `/ac mute`  
**Aliases:** `/mute`  
**Executable:** in-game  
**Description:**  
Mute all currently playing audio in your audio stream for this server

# Unmute

**Usage:** `/ac unmute`  
**Aliases:** `/unmute`  
**Executable:** in-game  
**Description:**  
Unmute the currently muted audio in your audio stream to the previous volume

# List Players

**Usage:** `/ac list players [page]`  
**Executable:** in-game, in-console  
**Description:**  
List all players that are connected to the web client for this server

# List Regions

**Usage:** `/ac list regions [page]`  
**Executable:** in-game, in-console  
**Description:**  
List all the audio regions in each world and their settings

# List Audio

**Usage:** `/ac list audio [page]`  
**Executable:** in-game, in-console  
**Description:**  
List all the available audio IDs for files that have been added to your account

# Send All

**Usage:** `/ac send all <audio-id> [track-id]`  
**Executable:** in-game, in-console  
**Description:**  
Send all connected players an audio source to be played on the given track or the default track

# Send Player

**Usage:** `/ac send <player-name> <audio-id> [track-id]`  
**Executable:** in-game, in-console  
**Description:**  
Send a connected player an audio source to be played on the given track or the default track

# Verify

**Usage:** `/ac verify <server-address>`  
**Executable:** in-game, in-console  
**Description:**  
Verify the public address of this server with your account at minecraftaudio.com

# Import

**Usage:** `/ac import mcjukebox`  
**Executable:** in-game, in-console  
**Description:**  
Import the regions and audio files from the current MCJukebox plugin installation.
Use this for easy conversion from MCJukebox (if installed).

# Reload

**Usage:** `/ac reload`  
**Executable:** in-game, in-console  
**Description:**  
Reload plugin files and reconnect to the AudioConnect server