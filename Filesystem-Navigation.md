## Navigating the FS

Navigation is done, like on most OSs, via the `cd` command. The command, however, functions a bit differently compared to the `cd` command on Windows or Linux, you might be familiar with. On top of that, we also provide the standard `pwd` and [`ls`](https://github.com/GuzioMG/MinecraftFTP/wiki/TBD2) for navigation.

### The PWD command

It functions like any other PWD command. No params, no arguments, nothing. It just prints your location. Now if you read [this page](https://github.com/GuzioMG/MinecraftFTP/wiki/TBD2), you might be wondering: doesn't `ls` do the same thing on top of listing folders? Well... Yes, it does. But `pwd` gives you more info about how you got to your current position. Honestly, it's not really that useful unless you got completely lost and in most cases, you should just use `ls`.

### Switching directories

`/cd <folder>`

### Going home

If you got totally lost, neither `/pwd` or `/ls` help and have no idea where are you - use `/cd %home%`. It will place you back in the plugin's config directory (MinecraftFTP's home folder). Oh, and if you are wondering why MinecraftFTP's home and not the server's home: some hosting providers would store Minecraft JARs somewhere else. We don't know how that would affect the plugin, but it's probably safer not to check this.

# *__**TO BE CONTINUIED**__*