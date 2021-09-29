"Getting contents of stuff" generally means two things: getting text contents of a file or obtaining a directory listing. Both of these things can be achieved via `/cat` and `/ls` - commands you should be very familiar with if you ever used Linux. But, of course, something is different here:

## The CAT command
`/cat <file>` - gives you the contents of a file. Fails when used on a directory.

## The LS command
`/ls` - lists all files and folders in your current directory. Cannot be used on files (obviously) or directories other than the one you're currently in. I know it's a bit stupid, but that's just due to ~~technical limitations~~ _me being too lazy to implement that and calling it "technical limitations" instead_. Now that was the 1st difference. The second one is a new (compared to Bash or GNU Coreutils, at least) feature: On top of a directory listing, `/ls` will give you your location on the filesystem. It's not as accurate as `/pwd` but still more than enough to help you find your position.

## Why like this? Why not merge them?
I indeed like minimizing the number of commands. That's the reason `rm` is gone, for example. And I did consider merging `/ls` and `/cat` into one util. That would be great! Fewer commands (good for me) and `/ls` would now have to function on folders other than the one the user is currently in, meaning I couldn't blame my laziness on technical limitations. But there's one problem: look at `README.md`: At some point, we want to implement line-by-line output for `/cat` (getting only a few lines, to make it possible to render longer files), which would ruin any kind of `/ls` integration (which by its nature cannot be separated into lines).