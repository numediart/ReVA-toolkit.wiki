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
- *aabb*: bounding box of the points (world space)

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
- *pose_euler*: euler rotation of the head (world space)
- *pose_translation*:  xyz position of the head, relative to animation.aabb (world space)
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
- *correction*: dictionary containing a correction matrix splitted into euler rotation, translation XYZ and scale XYZ (world space)
- *parent*: name of the parent group, can be set to undefined or empty string

## mapping [^](#reva-file-specifications)

Once animation is loaded and correctly calibrated for the face of the avatar, is it time to define the relation between points and bones and the behaviour of the bones.

For a the list of bones available in the default avatar, see [avatar](avatar.md).

Valid mapping must be a dictionary with these keys:

```json
{
	"type" : "ReVA_mapping",
	"version" : 1,
	"display_name": "Openface mapping",
	"maps": []
}
```

- *display_name*: string displayed in UI
- *maps*: a list of dictionaries, see below for specification of a valid map

### map

Valid map must be a dictionary with these keys:

```json
{
	"bone": "eyebrow02L",
	"point_weights" : [],
	"gaze" : 0,
	"lookat_enabled": false,
	"rot_enabled": false,
	"rot_lock": [false,false,false],
	"rot_mult": [1.0,1.0,1.0],
	"trans_enabled": false,
	"trans_lock": [false,false,false],
	"trans_mult": [1.0,1.0,1.0]
}
```

- *bone*: name of the avatar bone
- *point_weights*: a list of dictionaries, see below for specification of a valid point_weight
- *gaze*: index of the gaze rotation to use, must be in the range [0, animation.gaze_count], **if present, point_weights wil not be considered**
- *lookat_enabled*: set to true for the bone to point towards a given position (world space), this automatically enable rotations
- *rot_enabled*: set to true to allow bone to rotate
- *rot_lock*: a boolean for each axis, set to true to remove one component of the rotation (world space)
- *rot_mult*: multiplier to apply on each component of euler rotation (world space)
- *trans_enabled*: set to true to allow bone to move
- *trans_lock*: a boolean for each axis, set to true to remove one component of the translation (world space)
- *trans_mult*: multiplier to apply on each component of translation (world space)

### point_weight

Valid point_weight must be a **list** of dictionaries with these keys:

```json
[
	{ 
		"id": 0,
		"weight": 1.0
	},
	{ 
		"id": 1,
		"weight": 0.5
	}
	{ 
		"id": 3,
		"weight": 0.01
	},
	...
]
```

- *id*: index of the animation point, must be in the range [0, animation.point_count] to be considered
- *weight*: weight of the point on rotation or translation
