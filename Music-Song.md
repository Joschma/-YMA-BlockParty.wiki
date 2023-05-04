This page is dedicated to music and songs!

# Song
## Song provider
The song provider is the plugin that will play the music for now there are three: [**MCJukebox**](https://www.spigotmc.org/resources/mcjukebox.16024/), [**NoteBlockAPI**](https://www.spigotmc.org/resources/noteblockapi.19287/), [**OpenAudio**](https://www.spigotmc.org/resources/openaudiomc-proximity-voice-chat-and-music-without-mods.30691/)  

<img src="https://user-images.githubusercontent.com/46197750/175647197-458daf71-92a9-44ef-8345-81705c74f312.gif" width="400">  

`/bp <arena> songProvider`

## Song setting
The song setting is the fact if player can vote for a song. There are only two settings: **Choose** or, **Random**  
1. <ins>Choose</ins>:  
    Player can use the compass to select songs from the song list (if they have the [permission](https://github.com/Joschma/-YMA-BlockParty/wiki/Permission))
2. <ins>Random</ins>:  
    The music will be picked randomly from the song list
<img src="https://user-images.githubusercontent.com/46197750/175647200-e6221a2b-5cab-44e1-a777-aa55f9e3b695.gif" width="400">  

`/bp <arena> songSetting`

# Music

You can find some .nbt file [here](https://github.com/thatcraniumguy/Songs/tree/master/NBS%20files) or [here](https://github.com/astrogue/Songs) or even [here](https://github.com/drewdorris/powder-resources/tree/master/songs/songs)

## Stop Music
The stop music is the music played when all block desapear under your feat. You can not add multiple stop musics. To change the stop music it's the same as what will be described next

## Add Music
### <ins>For BlockNoteAPI</ins>:
#### Video  
[<img src="https://user-images.githubusercontent.com/46197750/175769243-8a5149ab-5d08-45f7-a608-0d7f89154e45.png" width="300">](https://www.youtube.com/watch?v=5sMkaskw5Y8)

### <ins>For McJuckbox and OpenAudio</ins>
1. Host music  
Fistly you need to <ins>host</ins> music you can follow [this](https://gist.github.com/Moutard3/b925b090ab1d6d20a5d20f054bae7bca) tutorial
2. Add the music to the arena  
    To add the music to the arena you need to go in the arena config file and in there go in the `Sound` section then in the `LinkToMusic` section. In this section you will add the title of the music and the direct link of the music  

It will look some thing like this: <img src="https://i.ibb.co/kM37fpc/song-Config.png" width="300">  
_Do not put spaces in the name of the music_  

## Remove Music  
To remove a music simply delete the line that contains the music