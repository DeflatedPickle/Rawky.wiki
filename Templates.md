Like other image editors, Rawky has templates for new files. These specify the image size the template will have and a list of [[Guides]] that'll be applied to the file

## File API
Files can be place in the users `/template` folder or for devs can be extracted out to it on launch using the following code in your plugin
```kotlin
FileUtils.copyResourcesRecursively(
    MyPlugin::class.java.getResource("/template"),
    RawkyPlugin.templateFolder
)
```
### JSON
Templates are written in JSON, where just the name, width, height and guide file are given
```json
{
  "name": "template",
  "width": 1920,
  "height": 1080,
  "guides": ["template"]
}
```
## Code API
A [Template](https://github.com/DeflatedPickle/Rawky/blob/36c54d37eb253388633c0e5249577c3793f12b96/core/src/main/kotlin/com/deflatedpickle/rawky/api/template/Template.kt) object can be added to the class's registry like so
```kotlin
Template.registry["template"] = Template(
    name = "template",
    width = 1920,
    height = 1080,
    guides = listOf("template")
)
```