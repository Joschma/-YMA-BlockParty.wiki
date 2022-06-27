On this page you will find a step by step guide on how to set up your arena. Each arena has there own config so you will need to do this to every arena you create.  
Be sure to be OP or to have the [admin permission](https://github.com/Joschma/-YMA-BlockParty/wiki/Permission)

# Video
[![Watch the video](https://i.ibb.co/4MVQq9s/Block-Party-Logo-With-Youtube.png)](https://youtu.be/ocy-C2QvEjc)  

# Detail step by step

## You need first to create an arena with the commmand `/bp create <Arena_Name>`  
<img src="https://user-images.githubusercontent.com/46197750/175424807-505b8ea7-2d0b-44b4-9fda-5b9bc2609a2b.gif" width="300">

## Then you must configure the arena  
There are two ways to do it:
1. With the GUI
2. Through the commands

I recommand you to pick the _first_ option but I will detail both here.  
To open the GUI you have to option `/bp <Your_Arena>` or `/bp <Your_Arena> gui`

<img src="https://user-images.githubusercontent.com/46197750/175427007-a068bec4-1668-4923-868f-0cd3132565eb.gif" width="300">

## The first thing you want to set up is the lobby spawn  
This is where player will wait before the game starts  
<img src="https://user-images.githubusercontent.com/46197750/175427215-6ac06e09-3754-40ef-9dce-483518ba4661.gif" width="300">  

The player will spawn at the same location and will look at the same direction as you so be carfull  
`/bp <Your_Arena> lobbySpawn`

## The second thing to set up is the dance floor zone  
It's where the block will generate and desapear under the player feet.    
With the stick you need to click on two block to define the area of the dance floor.  
There are two types of dance floor:
1. <ins>The flat</ins>:  
The flat will let you have your [custom dance floor](https://github.com/Joschma/-YMA-BlockParty/wiki/Custom-dance-floor) and some default paterns  
<img src="https://user-images.githubusercontent.com/46197750/175631284-48559610-f1ef-473c-b6f5-c9ca128c9d64.gif" width="300">

2. <ins>The 3D</ins>:  
The 3D will only have randomly generated colours on a predefined structur, it does not support custom dance floors, because if the terrain evolve player can find them self stuck in blocks  
<img src="https://user-images.githubusercontent.com/46197750/175631679-102e2a65-3f49-473a-9047-cfe4ad934c97.gif" width="300">


The plugin will detect automatically which type you have  

`/bp <Your_Arena> dancefloorzone`

## The thing third to set up is the arena zone  
The arena zone is the zone in which players, spectators can move. If they go out of this area they will be teleported back in. So make it big enough.  
<img src="https://user-images.githubusercontent.com/46197750/175647151-003ee17c-bb46-4283-b007-c1b641c38595.gif" width="300">

`/bp <Your_Arena> arenazone`  

## The thing fourth to set up is the exit spawn  
The exit spawn is where player will be teleported once the game finished  
<img src="https://user-images.githubusercontent.com/46197750/175651925-64d8752a-fd43-4313-819d-646e433effe3.gif" width="300">


`/bp <Your_Arena> exitspawn`

## The **last** step is to set your arena as *finished*  
<img src="https://user-images.githubusercontent.com/46197750/175652013-bd0c95d0-944a-4da1-a141-614ee452ae5d.gif" width="300">
  

`/bp <Your_Arena> finished`

<ins>**With that you can now play!**</ins>

# Optional  
1. [Custom dance floors](https://github.com/Joschma/-YMA-BlockParty/wiki/Custom-dance-floor)
2. [Signs](https://github.com/Joschma/-YMA-BlockParty/wiki/Signs)
3. [Song provider](https://github.com/Joschma/-YMA-BlockParty/wiki/Music-Song/_edit#song-provider)
4. [Song setting](https://github.com/Joschma/-YMA-BlockParty/wiki/Music-Song/_edit#song-setting)