# ReVA JSON specifications

The Godot application is using json files to store data. To be accepted by the application, see specifications below.

- [general](#general-)
- [animation](#animation-)
- [calibration](#calibration-)
- [mapping](#mapping-)
- [project](#project-)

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
- *points*: a list of xyz positions having the same length as animation.point_count, **relative current pose_translation**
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
	"points" : [[0,16],22,45,...],
	"correction" : {
		"rotation": [0.0,0.0,0.0],
		"translation": [0.0,0.0,0.0],
		"scale": [1.0,1.0,1.0]
	},
	"parent" : "eye_right",
	"color" : [1.0,1.0,1.0]
}
```

- *name*: **unique** name of the group
- *display_name*: string displayed in UI
- *points*: list of indices of points registered in the group, must be in the range [0, animation.point_count] to be considered
- - point_ranges: if you define a list with two values in the *points* list, it will interpret as start and stop point indices and a list of point index will be generated, start and stop must be in the range [0, animation.point_count] to be considered
- *correction*: dictionary containing a correction matrix splitted into euler rotation, translation XYZ and scale XYZ (world space)
- *parent*: name of the parent group, can be set to undefined or empty string
- *color*: RGB color of the group

for symmetric groups, like eyes or brows, you can use **symmetrical group** definition:


```json
{
	"name": "eyes",
	"display_name": "Right upper lid",
	"points" : [ [0,3,[5,12]], [15,17,[19,26]] ],
	"symmetry": {
		"rotation": [1.0,-1.0,1.0],
		"translation": [-1.0,1.0,1.0],
		"scale": [1.0,1.0,1.0]
	},
	"correction" : {
		"rotation": [0.0,0.0,0.0],
		"translation": [0.0,0.0,0.0],
		"scale": [1.0,1.0,1.0]
	},
	"parent" : "face",
	"color" : [1.0,1.0,1.0]
}
```

- *symmetry*: symmetry vectors for each component of the correction
- *points*: two lists of points, with same specifications as a simple *points*, first list is the *normal* list, second list is the *inverted* list: any transformation applied on the group will be inverted on the second sub-group


## mapping [^](#reva-file-specifications)

Once animation is loaded and correctly calibrated for the face of the avatar, is it time to define the relation between points and bones and the behaviour of the bones.

For a the list of bones available in the default avatar, see [avatar](https://github.com/numediart/ReVA-toolkit/wiki/Avatar_armature).

Valid mapping must be a dictionary with these keys:

```json
{
	"type" : "ReVA_mapping",
	"version" : 1,
	"display_name": "Openface mapping",
	"attachment_bone" : "nose_tip",
	"maps": []
}
```

- *display_name*: string displayed in UI
- *attachement_bone*: name of the bone used as basis for the animation points
- *maps*: a list of dictionaries, see below for specification of a valid map

### map

Valid map must be a dictionary with these keys:

```json
{
	"bone": "eyebrow02L",
	"point_weights" : [],
	"pose_euler" : {},
	"gaze" : {},
	"constraint" : {}
}
```

- *bone*: name of the avatar bone
- `optional` *point_weights*: a **list** of dictionaries, see below for specification of a valid point_weight
- `optional` *pose_euler*: pose_euler of the current frame will be used to orient the bone, see below for specification of a valid pose_euler, if present, *point_weights* key wil not be ignored
- `optional` *gaze*: index of the gaze rotation to use, must be in the range [0, animation.gaze_count], see below for specification of a valid gaze, if present, *point_weights* and *pose_euler* keys wil not be ignored
- *constraint*: controls the kind of transformation, multipiers and axis locked for the bone, see below for specification of a valid constraint

For map to be valid, one of these keys must be present: *point_weights*, *pose_euler* or *gaze*.

Priority of these keys:

- *gaze*, overwrites *point_weights* & *pose_euler*
- *pose_euler*, overwrites *point_weights*
- *point_weights*

If none of these keys are present, the map will be ignored without invalidating the whole mapping. 

### point_weight

Valid point_weight must be a dictionaries with these keys:

```json
{ 
	"id": 0,
	"weight": 1.0
}
```

- *id*: index of the animation point, must be in the range [0, animation.point_count] to be considered
- *weight*: weight of the point on rotation or translation

### pose_euler

Valid pose_euler must be a **dictionary** with these keys:

```json
{
	"damping": 0.0,
	"weight": 1.0
}
```

- *damping*: smooth transitions between pose_euler but implies delay
- *weight*: weight of the pose_euler on rotation

### gaze

Valid gaze must be a **dictionary** with these keys:

```json
{
	"id": 0,
	"damping": 0.0,
	"weight": 1.0
}
```

- *id*: index of the gaze orientation, must be in the range [0, animation.gaze_count] to be considered
- *damping*: smooth transitions between pose_euler but implies delay
- *weight*: weight of the  gaze orientation on rotation

### constraint

Valid constraint must be a dictionary with these keys:

```json
{
	"lookat_enabled": false,
	"rot_enabled": false,
	"rot_lock": [false,false,false],
	"rot_mult": [1.0,1.0,1.0],
	"trans_enabled": false,
	"trans_lock": [false,false,false],
	"trans_mult": [1.0,1.0,1.0]
}
```

- *lookat_enabled*: set to true for the bone to point towards a given position (world space), this automatically enable rotations
- *rot_enabled*: set to true to allow bone to rotate
- *rot_lock*: a boolean for each axis, set to true to remove one component of the rotation (world space)
- *rot_mult*: multiplier to apply on each component of euler rotation (world space)
- *trans_enabled*: set to true to allow bone to move
- *trans_lock*: a boolean for each axis, set to true to remove one component of the translation (world space)
- *trans_mult*: multiplier to apply on each component of translation (world space)

## project [^](#reva-file-specifications)

A project is a fast way to reload set of files at once.

Valid project must be a dictionary with these keys:

```json
{
	"type" : "ReVA_project",
	"version" : 1,
	"display_name": "Openface project",
	"avatar": "joan",
	"mapping": "mapping.json",
	"osc_port": 25000,
	"animation_refs": []
}
```

- *display_name*: string displayed in UI
- *avatar*: name of the scene containing the avatar ready for animation with ReVA toolkit
- *mapping*: path to a valid mapping json
- *osc_port*: number of the OSC port to receive live data
- *animations*: a list of dictionaries, see below for specification of a valid animation_ref

### animation_ref

Valid point_weight must be a **list** of dictionaries with these keys:

```json
{
	"path": "smile.json",
	"calibration": "calibration.json",
	"loop": "none|normal|palindrome",
	"speed": 1.0,
	"button": false,
	"label": "smile",
	"color": [1.0,1.0,1.0]
}
```

- *path*: path to a valid animation json
- *calibration*: path to a valid calibration json
- *loop*: defines the behaviour of the playhead at the end of the animation, **none** will stop the playback, **normal** will go back to time 0 and start playing again, **palindrome** will start reading the animation in reverse
- *speed*: multiplier on the animation original speed
- *button*: if set to true, a button will be displayed in the UI
- *label*: label to display on the button, name of the animation file by default
- *color*: RGB color of the button background
