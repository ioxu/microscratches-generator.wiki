microscratches-generator 
# **Aniseed**
## usage
todo
### (un)filtering and (over)sampling
todo
## renderer shader implementations
- vector2 and rotation export modes

## making texture scenes

### Generator function
Aniseed detects if there is a generator function, and runs them on Pressing the Generate button in the UI.
```GDScript
func generate() -> void:
```
Aniseed also displays a green G on the Layer in the UI.

![layer_generator_icon](https://user-images.githubusercontent.com/7987797/200094366-5f0830f5-0c93-4a8c-bace-68b465d53d86.png | width=298)

### testing:
Detecting being run in F6 (run scene) mode:

```GDscript
func is_f6(node:Node):
	# https://github.com/godotengine/godot/issues/28230
	return node.get_parent() == get_tree().root and ProjectSettings.get_setting("application/run/main_scene") != node.filename
```

### typed export variables
Export variables must be typed for Aniseed to commit parameter values correctly (converting them from a `LineEdit` string correclty).

```GDScript
export var thickness_min := 0.1
```
todo