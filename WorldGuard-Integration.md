The WorldGuard region integration is the most powerful and useful feature in AudioConnect.  Using custom region flags, you can define location based audio and control how it is played with region and track settings.

# Region Flags

There are 2 new custom flags

---

## audio

The `audio` flag is used to define audio sources and settings on a region.

**Flag Type:** List (it can be a list of values separated by a comma)  
**Value Format:** `id=<audio-id>[:track=<track-id>][:time=<day-time>]`

### Usage 
The audio flag value is simply a list of properties separated by a colon ':' where properties are in the format `<key>=<value>`

**Properties:**

| key     | value                                               | required |
| ------- | --------------------------------------------------- | -------- |
| `id`    | The identifier of an audio source to play           | true     |
| `track` | The identifier of an audio track to play on         | false    |
| `time`  | When to play `day`, `night`, `morning`, `afternoon` | false    |

The `id=` can be omitted if all other properties are undefined so that only the audio-id is specified.

**Examples:**

`/region flag <region-id> audio song-1,song-3,id=night-song:time=night,id=crickets:track=background:time=night`

* Play `song-1` and `song-3` on the default track at any time of day
* Play `crickets` on the `background` track at night
* Play `night-song` on the default track at night

**Notes:**

The verbosity of this flag is not ideal because the command may exceed the size limit in-game.  A future update will add plugin commands to simplify audio flag modification.  But in the meantime, you can instead execute the command in-console to avoid this limit.

---

## audio-delay