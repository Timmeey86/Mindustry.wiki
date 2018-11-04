## Basic Concept

One of Mindustry's [core features](Introduction-and-Goals) is **multi language support**. It is based on the ["Bundle" concept of libGDX](https://github.com/libgdx/libgdx/wiki/Internationalization-and-Localization). They already described perfectly how it works, so we won't repeat that here.

## Usage in Code
### Loading and retrieving information stored in bundles
* Within Mindustry's `core` library, class `io.anuke.mindustry.io.BundleLoader` tries finding an external bundle if available and falls back to the default one if no external one was found. The appropriate default localization file is then loaded through `libGDX`.
<br />TODO: Define `default` and `external` bundles.
* Localized texts can be retrieved through the static helper class `io.anuke.ucore.util.Bundles`, which serves as a wrapper in order to handle things like missing translations, missing keys, checking for keys and so on. Note that this class is part of [uCore](https://github.com/Anuken/uCore), not Mindustry directly.
### Example
This is how item descriptions are retrieved in code:
```java
import io.anuke.ucore.util.Bundles;
this.description = Bundles.getOrNull("item." + this.name + ".description");
```