Rawky comes with support for a few kinds of colour palettes. These are files that contain colour codes that can be shared around and used by others

## File API
Files can be place in the users `/palette` folder or for devs can be extracted out to it on launch using the following code
```kotlin
FileUtils.copyResourcesRecursively(
    JsonColourPalettePlugin::class.java.getResource("/palette"),
    ColourPalettePlugin.folder
)
```
### JSON
Palettes can be written in different forms of JSON, with the colour either being hex (`#ffffff`), RGB (`rgb(255, 255, 255)`) and/or HSB (`hsb(0, 0, 100)`)
#### List
The first way to make colour palettes in JSON is with a list. This is just a simple set of colours with no added features
```json
[
    "#5BCEFA",
    "rgb(245, 169, 184)",
    "hsb(0, 0, 100)",
    "#F5A9B8",
    "rgb(91, 206, 250)"
]
```
#### Object
The second way to do colour palettes with JSON is an object. This way allows providing a tooltip for each colour
```json
{
    "#E3256B": "Razzmatazz",
    "rgb(246, 246, 255)": "Milk & water",
    "#4A9976": "Smaragdine",
    "rgb(0, 116, 116)": "Skobeloff"
}
```

## Code API
Whilst not preferred, palettes can be added via code by plugins. First we need to create a [palette](https://github.com/DeflatedPickle/Rawky/blob/36c54d37eb253388633c0e5249577c3793f12b96/colourpalette/src/main/kotlin/com/deflatedpickle/rawky/colourpalette/api/Palette.kt)
```kotlin
val palette = Palette("my_palette", mapOf(Color.PINK to "optional"))
```
We then need to add our palette to the combobox widget provided by [ColourPalettePanel](https://github.com/DeflatedPickle/Rawky/blob/36c54d37eb253388633c0e5249577c3793f12b96/colourpalette/src/main/kotlin/com/deflatedpickle/rawky/colourpalette/ColourPalettePanel.kt)
```kotlin
ColourPalettePanel.addItem(palette)
```