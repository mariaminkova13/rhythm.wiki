This game utilizes its own file format for charting notes to each song, which is designated by the `.notemap` file extension. Decided to add a wiki page for how it works, since maybe people might find it interesting.

>[!TIP]
>To make the development easy in the future, I also created an [app that creates these files automatically](), allowing you to edit & preview songs.
>I also have a [Visual Studio Code extension]() with syntax highlighting, icons & linting for .notemap files.

# Explained Step-by-Step
1. Every notemap file contains a single header placed inside 'sharp brackets', or greater-than & less-than symbols (`<>`). 
2. There is also a body placed inside square brackets (`[]`).
3. Anything outside both is ignored; in-between spaces can be used for writing comments. The head and body may not be one inside the other (obviously).

For example:
```
This text will be ignored qwertyuiop

<
	header content
>

another comment

[
	body content
]

a third potential comment
```

>[!NOTE]
> The order of the head and body, or line breaks between them, as well as the order of header items or spaces after colons, does not matter- although I do recommend using formatting like in the examples.

## The Head
The header defines the necessary variables for reading/rendering the notemap. These are defined similarly to CSS, with a colon separating the variable name and its value. Rather than using semicolons to separate properties, line breaks are used.
```
<
bpm: 60
precision: 3
6lanes: true
centerLane: false
>

[]
```
|Property Name|Value|Description|
|:---|:---:|:---:|
|`bpm`|A positive number up to 350, preferably whole|The speed of the song, in Beats Per Minute.|
|`precision`|A natural number up to 10|How many 'points' in the song between each beat.|
|`sixLanes`|a 'boolean', meaning that the value must either be "true" or "false"|Whether there are 6 lanes or 4|
|`centerLane`|also a boolean|Whether there's a 7th/5th lane in the center|

>[!NOTE]
>Other information, such as the song name, author, & difficulty, is stored in [albumStructure.json]().

## The Body
The body maps the actual song. Every 'point' in the song (beginning to end, top to bottom) is a single line with 1 character for every included lane, in the order lanes appear within the game (SDFcenterJKL).

|Character|Meaning|
|:--:|:--|
|`.`|An empty space|
|`0`|A tap note|
|`H`|Placed throughout the duration of a hold note (single H's will result in an error)|
|`V`|Placed throughout the duration of a roll note, on all the tracks it covers (single or mismatched V's will result in an error)|

For example, the following code will result in a song with a single note on the F lane. Afterward, the player will wait until the audio file of the song is done playing.
```
<
bpm: 60
precision: 3
sixLanes: false
centerLane: true
>

[
.....
.0...
]
```

# Syntax Example