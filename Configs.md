# Arena config:
---------------IMPORTANT---------------  
After you have done all the changes you should do /blockparty reload  
---------------PowerUp---------------  
<ins>Duration</ins>: The time the power up will last  
<ins>RangeToCatch</ins>: The distance needed to catch the power up  
<ins>LevelOf</ins>: The level of the potion effect that will be given  
<ins>Name</ins>: The name that people will see above power ups  
<ins>Head</ins>: The block that people will see as the power up  
<ins>PowerUps</ins>: The list of all the power up (you can remove some)  
---------------Settings--------------  
<ins>Finished</ins>: Is the party ready to be played  
<ins>SongSetting</ins>:  
-RANDOM --> players will not be able to chose the song.  
-CHOOSE --> players can chose what song will be played  
<ins>ChangeTime</ins>: Only in the waiting room the time of the day is going to change depending on the wait lobby timer  
<ins>SaveInventory</ins>: Should the plugin save the inventory of the player and give it back at the end of the game  
<ins>ClearInventory</ins>: If false players can keep their stuff in game  
<ins>GiveSlimeBall</ins>: Should the plugin give the item to leave the game  
<ins>HandleExp</ins>: Should the plugin save the exp of the player and give it back at the end of the game  
<ins>GiveDye</ins>: Should the plugin give the item to hide other player  
<ins>SongProvider</ins>: The plugin that will play the songs  
<ins>GiveBlock</ins>: Should the plugin give the block that need to be stand on  
<ins>AllowPVP</ins>: Can player attack other player  
<ins>AutoRestart</ins>: Should the game start again after the end of it  
<ins>EnableLightnings</ins>: Should the plugin shoot lightnings on the player death location  
<ins>EnablePowerUps</ins>: Should all power ups be active  
<ins>EnableFireworksOnWin</ins>: Should the plugin shoot fire works at the end of the game  
<ins>AllowJoinDuringGame</ins>: Can people join the game as spectator  
<ins>EnableScoreboard</ins>: Should the player have the scoreboard  
<ins>OnlyCustomFloors</ins>: Play only with custom floors  
<ins>RandomizeCustomFloor</ins>: Should the plugin swap the same colours for another one with custom floors  
<ins>UseColourPalette</ins>: Should the plugin use only the colours in the colour palette  
<ins>IsNoTitleBar</ins>: Disable the bar above the health  
<ins>ShowColorNameInBarTitle</ins>: Should the name of the colour be displayed on the bar above the health  
<ins>SmartRandomJoin</ins>: This will help to fill lobbies quicker  
<ins>MaxMillisSecondPerTickToGenerateArenaDanceFloor</ins>: This should be dealt with caution</ins>: the time (in milli seconds) in which the plugin will place blocks ever tick. The greater the surface of your dance floor the bigger this number has to be. The max is 50  
----------------Game-----------------  
<ins>Collision</ins>: Should player collide  
<ins>MaxPlayer</ins>: What is the maximum of player in this arena  
<ins>MinPlayer</ins>: What is the number of player necessary to start the lobby count down  
<ins>LobbyCountDown</ins>: The length of the lobby count down until the game starts  
<ins>TimeOnStageAfterWin</ins>: The time that winners stay on the dance floor  
<ins>RegenerateBlockTime</ins>: The time that player have to stop dancing  
<ins>WaitTimeBeforeGiveColorFirstRound</ins>: The time (only for the first round) that people have to wait to get the block they need to go on  
<ins>WaitTimeBeforeGiveColor</ins>: For all the other round the time that people get to rest from the last time they stopped dancing  
<ins>TimeReductionPerChosenLevel</ins>: The time that will be subtracted to each round (so that the time players have to go to the block is smaller)  
<ins>InitialTimeToSearch</ins>: The time for the first round that people have to go on the block they have to  
<ins>RoundToSpawnPowerUp</ins>: The rounds in which power ups will spawn  
<ins>RoundToReduceTime</ins>: The round where the TimeReductionPerChosenLevel is going to be applied  
<ins>CommandsOnGameEnd</ins>: All the command that will be executed at the end of each game  
<ins>GameModeOnDeath</ins>: The game mode in which all spectator will be put  
<ins>MaxNumberOfRound</ins>: The maximum number of round before all the remaining player will win  
<ins>DanceFloorFloorMaterials</ins>: The list of all the blocks that could be in the dance floor  
<ins>UseSameColourGroup</ins>: If true, all block of same colour will stay (for example if the block chosen is blue all blue block will stay)  
<ins>Particles</ins>:  
-<ins>Use</ins>: Should particles spawn  
-<ins>Count</ins>: the number of particle spawn per block  
-<ins>Size</ins>: the size of each particle  
----------------Sound----------------  
<ins>Song Provider</ins>: The song provider is the plugin that will play the music for now there are only two : [MCJukebox](https://www.spigotmc.org/resources/mcjukebox.16024/), [NoteBlockAPI](https://www.spigotmc.org/resources/noteblockapi.19287/), [OpenAudio](https://www.spigotmc.org/resources/openaudiomc-proximity-voice-chat-and-music-without-mods.30691/)  
[Path/Link] <ins>ToMusic</ins>: Is the musics that are going to be played in the game. The music can be chosen by the player  
[Path/Link] <ins>ToStopMusic</ins>: The music that will be played when the blocks disappear  
------------Cuboid & Spawn-----------  
<ins>WinDanceFloor</ins>: The custom dance floor that will will be loaded when player win
<ins>WaitDanceFloor</ins>: The custom dance floor that will will be loaded when player are waiting for other players
<ins>CustomDanceFloorName</ins>: All the custom dance floors that can be played in this party  
-----------------Other---------------  
<ins>AllowedCommands</ins>: All the allowed command in game for all player  
<ins>ScoreBoard</ins>: The scoreboard that every one can see on their right  
<ins>Signs</ins>: All the signs that lead to this party
<ins>SignDisplay</ins>: What will be seen on signs for this arena

# General config:
<ins>Prefix</ins>: The text that will be displayed at the begging of each message for this plugin  
<ins>Aliases</ins>: The command that you can use for accessing the plugin

# [Colourlanguage](https://github.com/Joschma/-YMA-BlockParty/wiki/Language/)