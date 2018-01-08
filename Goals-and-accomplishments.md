Håvard:<br>
I have been working on the networking part of the project, as well as the chunk system and prefab spawning. More info on this can be found here: https://drive.google.com/open?id=1-4FGHX_I30H4RCkVzbssDMiqU-gM7iFv<br>
Also, I have been working on a biome system and vegetation generation. The biome system is relatively simple. It consists of noise maps for temperature and humidity. Vegetation is generated using a biological model based on the biome system.

Oliver:<br>
Focused on making shaders to make the game prettier, halfway through the project time the scope homed in on making shaders that allows the world to have localized winds that might even change and swing. End result is shaders for water and vegetation that translates world coordinate to a map and reads off the values and samples direction and force of the wind in that point to animate the element accordingly.

Vegard:<br>
Mainly, my task has been to create the actual terrain generation. I solved this task using an algorithm called "Perlin noise". This algorithm generates a height map that pretty much resembles a realistic terrain, as it changes(from 0 to 1) with a smooth transition, and not with sudden spikes. With several iterations of this algorithm at a continuously smaller scale, more detailed terrain is allowed for generating. Next, I assigned terrain types to different height intervals, and used that to make a 3D mesh.

Aner:<br>
My main task was to focus on making the prefabs used in the game. I started out using Cinema 4d for this task, but halfway through the project, I changed to using Blender because it is open source, but also found it to be better suited for the modeling task. The main goal was to make prefabs that fit the biome system we were using, which we accomplished using our custom made prefabs.