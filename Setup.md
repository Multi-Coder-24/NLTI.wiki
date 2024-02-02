# Welcome to NLTI, Next Level Twitch Integration.

This page will help get you ready to run NLTI yourself. Once you are ready please follow the instructions and use the helper images if you are stuck.

## Prerequisites
* Minecraft Forge 1.20.1
* Firebot or another bot capable of http requests with custom headers
----
Firstly download the mod file by downloading the source code on this repository. Extract the zip to get the .jar file, then place the jar file in your mods folder.
Now we need to work with the twitch bot (I use firebot so images will be for that platform). Create a basic command and name it how you would like. For the effects select the HTTP request, for the URL please enter the following exactly "http://localhost:1616/" and under the dropdown option below method, select GET and with headers click add and follow the format below.

create a header with the key "username" and in the value box use "$user" this will send the twitch username across to the mod.

create a second header with the key "command" and select one of the options from the table below.

| Command           | Description                                           |
|-------------------|-------------------------------------------------------|
| Nighttime         | This will set the time to night                       |
| Daytime           | This will set the time to day                         |
| Hunger            | This will give all players 10 seconds of hunger       |
| Health            | This will give all players 5 seconds of regeneration  |
| Hurt              | This will hurt all players for 3 hit points           |
| Creeper           | This plays a creeper hiss to all players              |
| Zombie            | This plays a zombie groan to all players              |
| Creeper Spawn     | This spawns a creeper near all players                |
| Zombie Spawn      | This spawns a zombie near all players                 |
| Skeleton Spawn    | This spawns a skeleton near all players               |
| Remove Item       | This removes the held item from all players           |

Once all commands are created you are ready to run the game and go live. The built-in HTTP server will automatically start when the world has loaded