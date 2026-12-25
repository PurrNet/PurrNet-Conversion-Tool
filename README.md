# PurrNet Conversion Tool

Moves a Unity project from another networking library to [PurrNet Lion](https://github.com/PurrNet/PurrNet). Supports **FishNet** today, and you can add your own converter.

- **Code:** types, methods, properties and attributes in your C# files
- **Prefabs:** swaps networking components and copies their settings
- **Scenes:** the same for scene objects, including the `NetworkManager`

## Install

Install [PurrNet Lion](https://github.com/PurrNet/PurrNet) first, and keep your old networking library in the project until you finish.

Then open **Tools > PurrNet > PurrNet Packages** and install the Conversion Tool. Or add it by git URL in the Package Manager:

```
https://github.com/PurrNet/PurrNet-Conversion-Tool.git?path=/Assets/PurrNet-Conversion
```

## Use

Commit your project first, then open **Tools > PurrNet > Conversion Tool**.

1. Pick the library you're converting from.
2. Pick the folders to include. The default is all of `Assets`.
3. Run **Convert Code**, **Convert Prefabs** and **Convert Scenes**, in that order.
4. Check the changes in the window's log or in `ConversionChangelog.txt` in your project root.
5. Remove the old library.

## Links

[Docs](https://purrnet.dev/docs/tools/conversion-tool) · [Write a converter](https://purrnet.dev/docs/tools/conversion-tool/creating-your-own-converter) · [FishNet converter source](Assets/PurrNet-Conversion/Converters/FishNet%20Converter/) · [Discord](https://discord.gg/HnNKdkq9ta) · MIT license
