Adventure expands on the abilities of the `text` library to give more access to *Minecraft: Java Edition* user interface elements. We've also incorporated support for new formatting features added in version 1.16.

We've produced some simple example plugins to demonstrate usage of the new API. [Take a look!](https://github.com/KyoriPowered/adventure-platform-test)

## Text changes

- The defined text colors have been moved to `NamedTextColor`, and `TextColor` represents any RGB color.
- Hover events expose their contents as data objects, not necessarily Components. 

## Platform changes

- A viewer or collection of viewers is now represented as an `Audience`.
- The entry point for the Adventure API is now an `AdventurePlatform` instance for the active platform -- `BukkitPlatform`, `SpongeAPIPlatform`, and so on.

## New features

These changes have been made to support some powerful new features:

- Send boss bars, titles, and books to users!
- Integration with ViaVersion so users on newer clients are sent the best quality content their client can support (for example, a 1.8.8 server could send RGB text to 1.16 clients connected through ViaVersion)
- Direct messages at users based on their world, what permissions they have, or what server they're connected to.
- Support for 1.7.10 through 1.16.1, automatically converting input to the most appropriate format for the server version.