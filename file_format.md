# ReVA file specifications

The Godot application is using json files to stores animations and configurations.

## general

All euler rotations will be applied using **XY** order in Godot.

## animation

An animation is a set of frames packed in a file.

Valid animation must be a dictionary with these keys:

```json
{
	"type" : "ReVA_animation",
	"version" : 1,
	"frames" : [],
	"gaze_count": 2,
	"point_count": 68,
	"duration": 0,
	"sound": {},
	"video": {},
	"aabb": {
		"center": [0.0,0.0,0.0],
		"min": [0.0,0.0,0.0],
		"max": [0.0,0.0,0.0],
		"size": [0.0,0.0,0.0],
	}
}
```

- *frames*: a list of frames, see below for specification of a valid frame
- *gaze_count*: number of gaze rotations in each frame
- *point_count*: number of point positions in each frame
- *duration*: time in seconds
- *sound*: see below for specification of a valid sound
- *video*: see below for specification of a valid video
- *aabb*: bounding box of the points

## frame

Each frame is a dictionary with these keys:

```json
{
	"gazes": [
		[0.0,0.0,0.0],
		[0.0,0.0,0.0]
	],
	"points": [
		[0.0,0.0,0.0],
		[0.0,0.0,0.0],
		[...]
	],
	"pose_euler": [0.0,0.0,0.0],
	"pose_translation": [0.0,0.0,0.0],
	"timestamp": 0.0
}
```

- *gazes*: a list of euler rotations having the same length as animation.gaze_count
- *points*: a list of xyz positions having the same length as animation.point_count, **normalised with the animation.aabb**
- *pose_euler*: euler rotation of the head
- *pose_translation*:  xyz position of the head, relative to animation.aabb
- *timestamp*: time of the frame, in seconds, must be in range [0, animation.duration]

## sound

If present, the animation.sound must be a dictionary containing these keys: 

```json
{
	"bits_per_sample": 16,
	"channels": 2,
	"sample_rate": 44100,
	"path": ""
}
```

## video

If present, the animation.video must be a dictionary containing these keys: 

```json
{
	"width": 640,
	"height": 480,
	"path": ""
}
```
