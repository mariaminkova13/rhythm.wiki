# For Notemaps (`.nm`)
This game uses its own file format for charting notes to each song.

Every file has a header and a body, separated by 3+ dashes. The header lists the parameters necessary to read the file. Semicolons and line breaks are used. Here is a table of all parameters listed in the head:

|Name|Value|Description|Default|
|:---|:---:|:---:|:---:|
|`bpm`|Number 30-350|The speed of the song in beats per minute.|`90`|
|`sixLanes`|boolean|Whether there are 6 lanes or 4|`true`|
|`centerLane`|boolean|Whether there's a 7th/5th lane in the center|`false`|
|`beatsPerBar`|natural number|The number of beats in every bar;<br> the numerator of the song's time signature<br>The game kinda flashes with every beat of the music <br>and this is used to flash more strongly at the start of each bar|`4`|

Other information, such as the song name, author, & difficulty, is stored in [albums.yaml]().

The body maps the actual song. Every 'point' in the song (beginning to end, top to bottom) is a single line with characters for every included lane, in the order lanes appear within the game (SDF[center]JKL). Lanes are separated by spaces.
- A dot `.` represents an empty space
- A note, like `C4` or `F#3` or `Db5` represents a note sung by your character
- An `X` represents a note not sung by the character
- An `H` is for throughout the duration of hold notes. The start of a hold note must have brackets that denote the pitch: `H(C4)`. Silent hold notes should have an X `H(X)` or an empty space `H()`.

> After the notemap is over, the player will wait until the audio file of the song is done playing.

For example:
```
bpm: 60
beatsPerBar: 3
sixLanes: false
centerLane: true
----------------
. C4 . . X
. D4 . X .
. E4 . . X
. F4 . X .
. G4 . . X
. . H(C4) . .
. . H . .
. . H . .
. . H . .
```

# For Subtitles (`.sst`)
For adding subtitles to songs with lyrics, the game uses another custom file format. The subtitle file path should be included in its yaml the song's yaml.

>`.sst` stands for for Simple SubTitles.

- Every line is separated by empty lines.
- They consist of the start and end times in `minutes:seconds.milliseconds`, with an arrow `>` in between.
- The text must be right underneath its times and must have quotation marks. 
- These must also be in order, and times may not overlap
- Notating milliseconds is optional; no millisecond indication will be read as `.000`.

Example:
```
0:0 > 0:10
"Never gonna give you up"

3:1 > 3:2
"something something something"

0:10.256 > 0:11.500
"Never gonna let you down"
```
TODO: specify parts with custom names such as [chorus], [verse], [verse2] [A], [B'], and then include these in main markup

# Core Principles
- Be as simple and human-readable as possible
- Use line breaks and whitespace for separation rather than brackets or semicolons
- Be tailored to fit use in this game in particular
- Set defaults
TODO: make a simple editor that combines both of these and shows comments as speech-bubbles and shows TODOS and FIXMES in sidebar

> [!TIP]
> Both of these markup language things have the same comment syntax; prefixing a hashtag `#` to every line.
>
> Example:
> ```
> # This is a comment
> ```