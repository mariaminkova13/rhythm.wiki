This game utilizes its own file format for charting notes to each song, with the `.nm` file extension.

Every file has a head and body, which are seperated by 3+ dashes. The head lists parameters necessary for reading the file. Semicolons and line breaks are used.

For example:
```
bpm: 120
beatsPerBar: 4
sixLanes: false
centerLane: false

--------------------

[body]
```
|Name|Value|Description|
|:---|:---:|:---:|
|`bpm`|Number 0-350|The speed of the song in beats per minute.|
|`sixLanes`|boolean|Whether there are 6 lanes or 4|
|`centerLane`|boolean|Whether there's a 7th/5th lane in the center|

>[!NOTE]
>Other information, such as the song name, author, & difficulty, is stored in [albums.yaml]().

The body maps the actual song. Every 'point' in the song (beginning to end, top to bottom) is a single line with characters for every included lane, in the order lanes appear within the game (SDFcenterJKL). Lanes are separated by spaces.
- A dot `.` represents an empty space
- A note, like `C4` or `F#3` or `Db5` represents a note sung by your character
- An `X` represents a note not sung by the character

For example, the following code will result in a song with an ascending scale on the F lane, a repeating silent note on the L lane. Afterward, the player will wait until the audio file of the song is done playing:
```
bpm: 60
precision: 3
sixLanes: false
centerLane: true

----------------
. C4 . . X
. D4 . . X
. E4 . . X
. F4 . . X
. G4 . . X
```