### Connection Settings
Configure settings for establishing a connection with the AudioConnect server
```yaml
connection:
  # The user-id of your AudioConnect account (Minecraft UUID/Username)
  user-id: ''

  # The password of your AudioConnect account (Chosen when creating an account)
  user-password: ''

  # The ID for this server (Generated for each server added to your account)
  server-id: ''
```
### Reconnect Settings
Configure settings for reconnecting to the AudioConnect server in the event of an unexpected disconnect.  
If the reason for the disconnect was because the server refused the connection or if the client was manually disconnected, the client will not attempt to reconnect.
```yaml
reconnect:
  # The number of miliseconds to delay before attempting to reconnect
  interval: 3000

  # The maximum number of milliseconds to delay a reconnect attempt
  max-interval: 30000

  # The rate of increase of the reconnect delay.
  # Allows reconnect attempts to back off when problems persist
  delay: 1.2

  # The maximum number of reconnect attempts that will be made before giving up. 
  # If -1, reconnect attempts will continue to be made forever.
  max-attempts: -1
```
### Options
Configure various plugin options
```yaml
options:
  # The Amount of time in seconds from the last executed command.
  # Prevents a player from executing any AudioConnect command too quickly.
  command-cooldown: 5

  # The frequency in secconds to send an announcement message the to non-connected players.
  # The announcement message is defined in the language file at:
  #   misc.announcement
  #   misc.connect-details
  # Use -1 to disabled announcements.
  announce-frequency: 2700
```
### Define Audio Tracks
An audio track (or audio channel) is the target for audio sources to be played on.  
The behavior of how audio sources are played is determined by the audio track properties which is useful for configuring how different audio types are played.  
Audio tracks also operate independently from each other. This is useful for layering multiple audio sources to be played simultaneously such as with music and sound effects.

Audio Tracks can be defined following this format:
```yaml
audio-tracks:
  <track-name>: #This can be any name containing at least 3 alphanumeric, '-', or '_' characters
    # When true, this track will be used when no track is specified for audio sources
    default: <true|false>
    # When true, this track will repeat through its audio sources.
    # Otherwise, it will play its audio sources at most one time each (unless interrupted)
    repeating: <true|false>
    # When true, this track will play its audio sources in random order.
    # Otherwise, it will play its audio sources sequentially in the order they were defined.
    random: <true|false>
    # When true, this track will fade in/out volume of each audio source for smooth transitions.
    # Otherwise, it will play audio without any volume fading transitions.
    fading: <true|false>
```
The default audio-tracks can be renamed, removed, modified, or unmodified.
```yaml
audio-tracks:
  primary:
    default: true
    repeating: true
    random: true
    fading: true
  background:
    repeating: true
    random: true
    fading: false
  complementary:
    repeating: false
    random: false
    fading: false
`