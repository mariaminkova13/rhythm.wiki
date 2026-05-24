For adding subtitles to songs with lyrics, the game uses another custom file format. The subtitle file path should be included in its yaml the song's yaml. The file extension is `.sst` for Simple SubTitles.

Every line is separated by line breaks. They consist of the start and end times in `minutes:seconds.milliseconds`, with an arrow `>` in between. The text must be right underneath its times and must have quotation marks. These must also be in order and subtitle lines must not overlap. Notating milliseconds is optional; no millisecond indication will be read as `.000`.

# Syntax Example
```
0:0 > 0:10
"Never gonna give you up"

3:1 > 3:2
"something something something"

0:10.256 > 0:11.500
"Never gonna let you down"
```
