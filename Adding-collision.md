Placing collision objects on the map can be tedious, but this addon has a way of doing it automatically.

For this custom scripts are used, you need to make a script to handle instancing, I'm going to use this script in this example:

```
tool
extends Reference

const TypeSolid = 0

#this is faster than instancing a scene
func make_solid():
	#return solid_scene.instance()
	var solid = StaticBody2D.new()
	var shape = CollisionShape2D.new()
	solid.add_child(shape)
	shape.shape = RectangleShape2D.new()
	shape.shape.extents = Vector2(8,8)
	shape.position = Vector2(8,8)
	return solid

func make_instance(type,global_position):
	if type == TypeSolid:
		var solid = make_solid()
		solid.global_position = global_position
		return solid
	return null

#Tell the algorythm that these objects can be scaled horizontally to cover multiple tiles
func can_expand_h(type):
	return true
#Tell the algorythm that these objects can be scaled vertically to cover multiple tiles
func can_expand_v(type):
	return true

```

The script needs to have 3 functions, make_instance, can_expand_h and can_expand_v. A type id is passed to the make_instance call so the script knows what kind of tile it's dealing with, this script only handles the type 0, what these types mean depends on the script and the types of each tile can be set on the tileset view using the right click menu, the type id is given to all the selected tiles, set it to -1 to remove the type id. This data is stored in the tilemap node in its tile_data property.

![](https://i.imgur.com/muWMSAK.png)

As you can see in the code make_instance returns a new node if it recognizes the type id.
The other methods are to customize how the collision generation is optimized, both indicate weather the instanced node can be scaled to cover multiple tiles, this makes the instance generation faster, for solid blocks both should return true, but if say you have a ladder that's an area 2d maybe you just want it to be extended vertically so can_expand_h should return false in that case and for slopes both should return false.

Once you've set up your script and the tile ids you can generate the collision by clicking on options->generate instances.

![](https://i.imgur.com/P65r1W1.png)

![](https://i.imgur.com/eIfS1Hw.png)
