This game uses its own file format for charting notes to each song, with the `.nm` file extension.

Every file has a header and a body, separated by 3+ dashes. The header lists the parameters necessary to read the file. Semicolons and line breaks are used. Here is a table of all parameters listed in the head:

|Name|Value|Description|Default|
|:---|:---:|:---:|:---:|
|`bpm`|Number 30-350|The speed of the song in beats per minute.|90|
|`sixLanes`|boolean|Whether there are 6 lanes or 4|true|
|`centerLane`|boolean|Whether there's a 7th/5th lane in the center|false|
|`beatsPerBar`|natural number|The number of beats in every bar;<br> the numerator of the song's time signature<br>The game kinda flashes with every beat of the music <br>and this is used to flash more strongly at the start of each bar|4|

Other information, such as the song name, author, & difficulty, is stored in [albums.yaml]().

The body maps the actual song. Every 'point' in the song (beginning to end, top to bottom) is a single line with characters for every included lane, in the order lanes appear within the game (SDF[center]JKL). Lanes are separated by spaces.
- A dot `.` represents an empty space
- A note, like `C4` or `F#3` or `Db5` represents a note sung by your character
- An `X` represents a note not sung by the character
- An `H` is for throughout the duration of hold notes. The start of a hold note must have brackets that denote the pitch: `H(C4)`. Silent hold notes should have an X `H(X)` or an empty space `H()`.

For example, the following code will result in a song with an ascending scale on the F lane, a repeating silent note on the L lane, and then a C4 hold note on the spacebar lane. Afterward, the player will wait until the audio file of the song is done playing.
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
. . H(C4) . .
. . H . .
. . H . .
. . H . .
```