The core of the addon is the GPUTilemap node, you can find it in the Add Node menu, it doesn't have a fancy icon, it's just a TextureRect using class_name.

![](https://i.imgur.com/0flHOT2.png)

After that you just need to get a tileset without spaces like this one https://opengameart.org/content/sewer-tileset. Set the tilesize of the tilemap node to match the tileset and drop the tleset on the tileset property of your tilemap node.

![](https://i.imgur.com/6m4R8JT.png)

Now click on the map property and then New ImageTexture, after that you're ready to start, re-select the tilemap node and the editor will show up, now go to options->new map and put the size of your map in tiles.

![](https://i.imgur.com/8LhtfTN.png)

Now you can use the paint, erase and selection tools to make a map

![](https://i.imgur.com/wP9iZaV.png)

You can select multiple tiles on the tileset or make a brush from your selection.

![](https://i.imgur.com/dNKCHky.png)

The map is stored in the scene inside the map property of the node, but you can make backups using the options under the File menu.

![](https://i.imgur.com/JEEYjqo.png)

Here you have many options, they're pretty self explanatory.


