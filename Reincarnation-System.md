### Reincarnation

Docs here

This system was build to allow souls to be reincarnated back to the planet that will utilize different files and functions to create this system.

The 2 files that are created to allow this to happen are called karma station and karma anchor. These files will use the population manager to increase the zone capacity for the karma stations and to increase the zone population through the karma anchor.
This system will also use the structure sprite file that will pass the correct structure type to the file so when it is placed/ generated, the correct data is passed into the structure.
The system also uses the zone type file to check what zones are nearby when these structures are in use.

There are 2 different karma stations that can be placed. These will cost different amounts and they will have different capacities for the number of souls that they can hold at one time. Once the structure is destroyed, the capacity of those stations will reset to 0 and the souls in the station will be deleted.

The karma anchor will use a tick function that will update every few seconds instead of every frame. As this structure is randomly generated in the game. It cannot be destroyed or placed.

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects/wiki)
***
Worked on by Sebastien Llewellyn