This game utilizes its own file format for charting notes to each song, which is designated by the `.notemap` file extension.

>[!TIP]
>To make the development easy in the future, I also created an app that creates these files automatically, allowing you to edit & preview songs. I also have a Visual Studio Code extension with syntax highlighting and icons for .notemap files. See the repository [here]().

# Explained Step-by-Step
1. Every notemap file contains a single header placed inside 'sharp brackets', or greater-than & less-than symbols (`<>`). 
2. There is also a body placed inside square brackets (`[]`).
3. Anything outside both is ignored; in-between spaces can be used for writing comments. The head and body may not be one inside the other (obviously).

For example:
```
commented text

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
> The order of the head and body, or line breaks between them, does not matter- although I recommend placing the header first

## The Head

## The Body

# Syntax Example