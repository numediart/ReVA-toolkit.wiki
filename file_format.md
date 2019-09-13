# ReVA file specifications

The Godot application is using json files to store animations and configurations.

- [general](#general-)
- [animation](#animation-)
- [calibration](#calibration-)
- [mapping](#mapping-)

## general [^](#reva-file-specifications)

All euler rotations will be applied using **XYZ** order in Godot.

## animation [^](#reva-file-specifications)

An animation is a set of frames packed in a file.

Valid animation must be a dictionary with these keys:

```json
{
	"type" : "ReVA_animation",
	"version" : 1,
	"display_name": "test anim",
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

- *display_name*: string displayed in UI
- *frames*: a list of dictionaries, see below for specification of a valid frame
- *gaze_count*: number of gaze rotations in each frame
- *point_count*: number of point positions in each frame
- *duration*: time in seconds
- *sound*: see below for specification of a valid sound
- *video*: see below for specification of a valid video
- *aabb*: bounding box of the points

### frame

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
- *points*: a list of xyz positions having the same length as animation.point_count, **relative current pose_translation & normalised with the animation.aabb.size**
- *pose_euler*: euler rotation of the head
- *pose_translation*:  xyz position of the head, relative to animation.aabb
- *timestamp*: time of the frame, in seconds, must be in range [0, animation.duration]

### sound

If present, the animation.sound must be a dictionary containing these keys: 

```json
{
	"bits_per_sample": 16,
	"channels": 2,
	"sample_rate": 44100,
	"path": ""
}
```

### video

If present, the animation.video must be a dictionary containing these keys: 

```json
{
	"width": 640,
	"height": 480,
	"path": ""
}
```


## calibration [^](#reva-file-specifications)

Once animation is loaded, it must be adjusted on the 3D model.

The application have functionalities to adjust group of points and calibrate them independently or in a hierarchy.

Valid calibration must be a dictionary structured like this:

```json
{
	"type" : "ReVA_calibration",
	"display_name": "Openface standard calibration",
	"version" : 1,
	"groups" : []
}
```

- *display_name*: string displayed in UI
- *groups*: a list of dictionaries, see below for specification of a valid group

### group

```json
{
	"name": "lid_right_upper",
	"display_name": "Right upper lid",
	"points" : [0,1,2,3,...],
	"correction" : {
		"rotation": [0.0,0.0,0.0],
		"translation": [0.0,0.0,0.0],
		"scale": [1.0,1.0,1.0]
	},
	"parent" : "eye_right"
}
```

- *name*: **unique** name of the group
- *display_name*: string displayed in UI
- *points*: list of indices of points registered in the group, must be in the range [0, animation.point_count] to be considered
- *correction*: dictionary containing a correction matrix splitted into euler rotation, translation XYZ and scale XYZ
- *parent*: name of the parent group, can be set to undefined or empty string

## mapping [^](#reva-file-specifications)

Once animation is loaded and correctly calibrated for the face of the avatar, is it time to define the relation between points and bones.

For a the list of bones available in the default avatar, see [avatar](avatar.md).

