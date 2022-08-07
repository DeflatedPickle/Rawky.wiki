A painted document is almost worthless if there's no way to get it outside of the program. Sure, you could screen cap it or even take a picture with a camera but these are less than ideal. To aid in this, Rawky has concepts to handle getting things outside and inside of the program with little effort on the user's side

# Exporters
These are how we get things outside the program. They take the current document and put it into a file, with the format of said file being chosen by the user. If no exporter is found for the file type a dialogue box will be shown to let the user know
### Examples
- [ImageIO](https://github.com/DeflatedPickle/Rawky/blob/1994dc361b9ae7724c879985932690f523582def/pixelgrid/impex/image/imageio/src/main/kotlin/com/deflatedpickle/rawky/pixelgrid/export/image/imageio/ImageIOPlugin.kt#L42-L58) (png, tiff)
- [Ascii](https://github.com/DeflatedPickle/Rawky/blob/1994dc361b9ae7724c879985932690f523582def/pixelgrid/impex/text/ascii/src/main/kotlin/com/deflatedpickle/rawky/pixelgrid/export/text/ascii/AsciiPlugin.kt#L38-L69) (txt)
- [Rawr](https://github.com/DeflatedPickle/Rawky/blob/b75976416a08790e4bd42eeb5e6c8ea1e5b04fb4/pixelgrid/impex/text/rawr/src/main/kotlin/com/deflatedpickle/rawky/pixelgrid/export/text/rawr/RawrPlugin.kt#L46-L68) (rawr, rawrxd)
### Break Down
First, we'll need a plugin to work with. If you already have one, keep going. If not, [define a plugin](https://github.com/DeflatedPickle/Rawky/wiki/Custom-Plugin). After we have one, we'll either need to implement the [Exporter](https://github.com/DeflatedPickle/Rawky/blob/1994dc361b9ae7724c879985932690f523582def/core/src/main/kotlin/com/deflatedpickle/rawky/api/impex/Exporter.kt) interface on our plugin object or create a secondary object that implements it
```kotlin
@Plugin(...)
object MyExporter : Exporter
```
The [Exporter](https://github.com/DeflatedPickle/Rawky/blob/1994dc361b9ae7724c879985932690f523582def/core/src/main/kotlin/com/deflatedpickle/rawky/api/impex/Exporter.kt) interface has a property to define the name of the exporter so we'll need to implement that
```kotlin
@Plugin(...)
object MyExporter : Exporter {
    override val name = "MyExporter"
}
```
We'll also need to define the file types that our exporter will be registered to handle
```kotlin
@Plugin(...)
object MyExporter : Exporter {
    override val name = "MyExporter"
    override val extensions = mapOf(
        "MyFormat" to listOf("pyt", "abc")
    )
}
```
Next, we need to register our exporter to the exporter registry so that it'll be picked up by the program
```kotlin
@Plugin(...)
object MyExporter : Exporter {
    override val name = "MyExporter"
    override val extensions = mapOf(
        "MyFormat" to listOf("pyt", "abc")
    )

    init {
        Exporter.registry[name] = this
    }
}
```
Now we'll need to get to the actual exporting of the document. We implement the `export` function from the [Exporter](https://github.com/DeflatedPickle/Rawky/blob/1994dc361b9ae7724c879985932690f523582def/core/src/main/kotlin/com/deflatedpickle/rawky/api/impex/Exporter.kt) interface. Once inside it, we'll have access to the current document and the file chosen to write to from the export dialogue. We can then export our document into this file using our chosen format
```kotlin
@Plugin(...)
object MyExporter : Exporter {
    override val name = "MyExporter"
    override val extensions = mapOf(
        "MyFormat" to listOf("pyt", "abc")
    )

    init {
        Exporter.registry[name] = this
    }

    override fun export(doc: RawkyDocument, file: File) {
        ...
    }
}
```

# Importers
Importers, unlike Openers, are how we can introduce a file into the currently open document. Either as a new layer or onto the current one. Either into a new frame or on to the current one
### Examples
- [ImageIO](https://github.com/DeflatedPickle/Rawky/blob/1994dc361b9ae7724c879985932690f523582def/pixelgrid/impex/image/imageio/src/main/kotlin/com/deflatedpickle/rawky/pixelgrid/export/image/imageio/ImageIOPlugin.kt#L60-L81) (png, tiff)

# Openers
These are how we can open files into a new document, wiping previous unsaved content 
### Examples
- [ImageIO](https://github.com/DeflatedPickle/Rawky/blob/1994dc361b9ae7724c879985932690f523582def/pixelgrid/impex/image/imageio/src/main/kotlin/com/deflatedpickle/rawky/pixelgrid/export/image/imageio/ImageIOPlugin.kt#L83-L100) (png, tiff)
- [Rawr](https://github.com/DeflatedPickle/Rawky/blob/b75976416a08790e4bd42eeb5e6c8ea1e5b04fb4/pixelgrid/impex/text/rawr/src/main/kotlin/com/deflatedpickle/rawky/pixelgrid/export/text/rawr/RawrPlugin.kt#L71-L75) (rawr, rawrxd)