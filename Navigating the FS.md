Navigation is done, like on most OSs, via the `cd` command. The command, however, functions a bit differently compared to the `cd` command on Windows or Linux you might be familiar with. On top of that, we also provide the standard `pwd` and [`ls`](https://github.com/GuzioMG/MinecraftFTP/wiki/Getting-contents-of-stuff#the-ls-command) to help with navigation.

## The PWD command
It functions like any other PWD command. No params, no arguments, nothing. It just prints your location. Now if you read [this page](https://github.com/GuzioMG/MinecraftFTP/wiki/Getting-contents-of-stuff#the-ls-command), you might be wondering: doesn't `ls` do the same thing on top of listing folders? Well... Yes, it does. But `pwd` gives you more info about how you got to your current position. Honestly, it's not that useful unless you got lost and in most cases, you should just use `ls`.

## The CD command

### Switching directories

`/cd <folder>`

Only one folder at a time.

### Going home
If you got totally lost, neither `/pwd` nor `/ls` help, and you have no idea where are you - use `/cd %home%`. It will place you back in the plugin's config directory (MinecraftFTP's home folder). Oh, and if you are wondering why MinecraftFTP's home and not the server's home: some hosting providers would store Minecraft JARs somewhere else. We don't know how that would affect the plugin, but it's probably safer not to try.

### Going up
Now here we arrive at the "differences" I mentioned earlier: `/cd ..` and `/cd .` are unavailable. They don't exist. Trying to run them results in an error (or at the very least messes up your path and makes finding your position via `/ls` nearly impossible). Instead, you should use `/cd %up%` to go up. Meanwhile, `/cd .` is not available because it's utterly useless.