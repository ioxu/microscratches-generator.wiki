# Making Texture Scenes
## Generator function
Aniseed detects if there is a generator function, and runs them when pressing the Generate button in the UI.
```GDScript
func generate() -> void:
```
Aniseed also displays a green G on the Layer in the UI.

<img src="https://user-images.githubusercontent.com/7987797/200094366-5f0830f5-0c93-4a8c-bace-68b465d53d86.png" width=50% height=50%>

## typed export variables
Export variables must be typed for Aniseed to set variables correctly on the Texture Scene (converting them from a `LineEdit` string correctly).

```GDScript
export var thickness_min := 0.1
# or
export(float) var thickness_min := 0.1 
# but, for some reason, not:
export var thickness_min : float = 0.1 
```



## testing
You can run texture scenes for testing outside of the rest of the Aniseed program by switching logic if the scene is run using `F6`.
You can detect your scene being run in `F6` (run scene) mode like this:
```GDscript
func is_f6(node:Node):
	# https://github.com/godotengine/godot/issues/28230
	return node.get_parent() == get_tree().root and ProjectSettings.get_setting("application/run/main_scene") != node.filename
```


