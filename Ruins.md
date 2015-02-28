# Ruins
Ruins is an extension to the Cube World world generation algorithm. It generates buildings within the world based on the seed given to cuwo.<br>
<br>
![A ruin created from one of the stilthouse.cub files from Cube World](https://dl.dropboxusercontent.com/u/79973663/cuwo%20Scripts/ruins/ruin1.png)
A ruin created from one of the stilthouse.cub files from Cube World.
![A view on the same ruin from inside](https://dl.dropboxusercontent.com/u/79973663/cuwo%20Scripts/ruins/ruin2.png)
A view on the same ruin from inside.

## Installation
1. Download and install [cuwo](http://cuwo.org/#about). Currently you will need to run from source.
2. Download and install [CuBolt](https://github.com/UserXXX/CuBolt)
3. Download [the CuBolt scripts](https://github.com/UserXXX/CuBoltScripts/archive/master.zip)
4. Extract the file and copy the "ruins" folder to cuwo's scripts directory
5. Add "ruins" to scripts in cuwo's base.py file, make sure to add it after "cubolt"
6. Create/download some ruin models and copy them to the "models" directory (see next paragraph)
7. Run the server once and close it after startup
8. Edit "config/ruins.py" to your likings
9. Your done, you can use Ruins now

## Customizing Ruins
Ruins loads all available .cub models from it's "model" directory to use them. You can customize the script by pasting new models to this directory (from cuwos base directory the path is "/srcipts/ruins/models").<br>

### Some ideas
- use models from Cube Worlds "data1.db" (i.e. antique-buildingX.cub, building-stilt-hutX.cub, landingplace.cub or white-castle-round-tower.cub)
- edit these models to look like they have been destroyed (i.e. the warrior building could be used as an outpost, see screenshots section)

### Limitations
There are some limitations on which models can be used:
- The models have to be smaller than 256 blocks within the x and y axis (some modeller programs switch y and z axis, the y axis in this case is the second horizontal axis).
- The model should not have more than 5000 blocks. As the models need to be transferred from server to client too large models cause performance issues, both, server and client side.
- Even if large models work, the larger your models are the more unlikely they will be spawned due to the most chunks having cliffs. Ruins tries to not spawn buildings that are half underground.

## Screenshots
### An abandoned outpost, created from Cube Worlds warrior training center
![An abandoned outpost, created from Cube Worlds warrior training center](https://dl.dropboxusercontent.com/u/79973663/cuwo%20Scripts/ruins/ruin3.png)
![An abandoned outpost, created from Cube Worlds warrior training center, from above](https://dl.dropboxusercontent.com/u/79973663/cuwo%20Scripts/ruins/ruin4.png)
If you have any cool screenshots of content from Ruins feel free to send them to me, I will add them to this section.