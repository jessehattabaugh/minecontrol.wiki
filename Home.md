Welcome to the minecontrol wiki!

## July 2nd, 2016

The basic function of the app works! It's an express app with a single route `exec` which accepts a host/pass params, and connects to a remote MC server, sends a command, then sends the server's response back to the client as JSON. The app is built with `choo` because I wanted to try it out. It's working out well so far! I've been messing around with the styling but think I should stop that and implement command generating features. As is the app can send any command you type into it, but most users don't know what commands they can type, or how to assemble the arguments

I've been down this road before. When I built `commandcraft` which I didn't finish, I learned that MC commands can be a rabbit hole. Especially the datatags. For example, when you build a `/summon` command, which spawns an entity, you can specify another entity which is riding it. The rider can also have a rider, and so on. SO if you build a form for the summon command you have to be ready to build it recursively. 

Every command seems to take different arguments, in different orders, so part of me thinks that each command will need it's own unique form view where individual argument components can be used in different ways. But there are so many commands, and and their arguments are sort of generic.

The good news is that since I stopped working on commandcraft, someone created a package that contains a data structure of all of the Minecraft block, and entity data values. It was a huge pain in the ass to build those myself. It would be even cooler if that package had a list of commands, but it doesn't. Maybe I'll make a pull request when I've defined all the properties of commands.

