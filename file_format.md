# ReVA file specifications

The Godot application is using json files to stores animations and configurations.

## animation

An animation is a set of frames packed in a file.

Valid animation must be a dictionary with these keys:

```json
{
	"type" : "ReVA_animation",
	"version" : 1,
	"frames" : [], // see below for specification of a valid frame
	"gaze_count": 2, // number of gaze rotations in each frame
	"duration": 0, // time in seconds
	"sound": {}, // see below for specification of a valid sound
	"video": {} // see below for specification of a valid video
}
```

