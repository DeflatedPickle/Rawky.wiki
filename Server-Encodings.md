Rawky comes with a peer-to-peer server to allow painting with friends. When a server is started, a notification will open showing a password. With this password, anyone can connect to your server

> **Warning**
> This kind of server provides no protection. Do not give this code to those you don't trust

To aid in mild masking of this password, not all passwords are encoded the same. Instead the server owner specifies a encoder and the users must also select the same decoder. These encoders and decoders are provided by different plugins. Many are provided but they by far do not cover all methods of encoding and decoding data

### Examples
- [Base58](https://github.com/DeflatedPickle/Rawky/blob/rewrite/server/encoding/base58/src/main/kotlin/com/deflatedpickle/rawky/server/encoding/base58/Base58Plugin.kt)
- [Base62](https://github.com/DeflatedPickle/Rawky/blob/rewrite/server/encoding/base62/src/main/kotlin/com/deflatedpickle/rawky/server/encoding/base62/Base62Plugin.kt)
- [Base64](https://github.com/DeflatedPickle/Rawky/blob/rewrite/server/encoding/base64/src/main/kotlin/com/deflatedpickle/rawky/server/encoding/base64/Base64Plugin.kt)
- [Ascii85](https://github.com/DeflatedPickle/Rawky/blob/rewrite/server/encoding/ascii85/src/main/kotlin/com/deflatedpickle/rawky/server/encoding/ascii85/Ascii85Plugin.kt)
- [Base91](https://github.com/DeflatedPickle/Rawky/blob/rewrite/server/encoding/base91/src/main/kotlin/com/deflatedpickle/rawky/server/encoding/base91/Base91Plugin.kt)

### Break Down
First, we'll need a plugin to work with. If you already have one, keep going. If not, [define a plugin](https://github.com/DeflatedPickle/Rawky/wiki/Custom-Plugin). After we have one, we'll either need to extend the [Encoder](https://github.com/DeflatedPickle/Rawky/blob/094710ec0e10964401cc962ebc77d5de1c919048/server/src/main/kotlin/com/deflatedpickle/rawky/server/backend/api/Encoder.kt) class with our plugin object or create a secondary object that implements it
```kotlin
@Plugin(...)
object MyEncoder : Encoder("MyEncoder")
```
Now we need to register our encoder to the encoder registry so that it'll be picked up by the program
```kotlin
@Plugin(...)
object MyEncoder : Encoder("MyEncoder") {
    init {
        Encoder.registry[name] = this
    }
}
```
We then need to override the `encode` and `decode` methods of the Encoder class to use the functions of the encoding library we're implementing
```kotlin
@Plugin(...)
object MyEncoder : Encoder("MyEncoder") {
    override fun encode(text: ByteArray): String = Library.encode(text)
    override fun decode(text: String): ByteArray = Library.decode(text)

    init {
        Encoder.registry[name] = this
    }
}
```
After doing this, the encoder will now show as an option and can be used by those who have the your plugin