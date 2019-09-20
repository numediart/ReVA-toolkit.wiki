# ReVA Godot specifications

Inside godot project, all functions and structure required to load and save JSON files are available in the *scripts/reva/ReVA.gd*.

All functions are *static* and all variable are *const* in ReVA.gd.

## load library in a script

To start using the library, add a gdscript to an object:

```gdscript
extends Spatial
const ReVA = preload( "res://scripts/reva/ReVA.gd" )

func _ready():
	
	var animation = ReVA.load_animation( "../json/anim/laugh.json" )
	if animation.success:
		print( animation.content )
	
	var calibration = ReVA.load_calibration( "../json/calibration/openface_default.json" )
	ReVA.check_calibration( calibration, animation )
	ReVA.apply_calibration( calibration, animation )
	if calibration.success:
		print( calibration.content )
	
```

## animation structure

```gdscript
{
	'type': ReVA_TYPE_ANIM,
	'path': null,
	'original': null,
	'content': null,
	'success': false,
	'errors': []
}
```

- *path*: path to the animation file
- *original*: backup copy of the content of the json
- *content*: json data turned into a gdscript dictionary
- *success*: boolean set to true if the json has been loaded successfully
- *errors*: a list of errors with level (ReVA_ERROR, ReVA_WARNING or ReVA_INFO) with text description


see [JSON specifications](https://github.com/numediart/ReVA-toolkit/wiki/JSON_specifications#animation-) for a description of animation data.

**important** : once converted into a gdscript dictionary, all list of 3 float are converted to *Vector3*.

## calibration structure

```gdscript
{
	'type': ReVA_TYPE_CALIB,
	'path': null,
	'original': null,
	'content': null,
	'success': false,
	'errors': []
}
```

- *path*: path to the animation file
- *original*: backup copy of the content of the json
- *content*: json data turned into a gdscript dictionary
- *success*: boolean set to true if the json has been loaded successfully
- *errors*: a list of errors with level (ReVA_ERROR, ReVA_WARNING or ReVA_INFO) with text description


see [JSON specifications](https://github.com/numediart/ReVA-toolkit/wiki/JSON_specifications#calibration-) for a description of calibration data.

**important** : once converted into a gdscript dictionary, all list of 3 float are converted to *Vector3*.

### extra fields

Once loaded, *calibration.content* has a *hierarchy* field containing a tree of groups.

```gdscript
[
	{
	'id': 0,
	'group': 'name',
	'children': [
		{
		'id': 3,
		'group': 'child0',
		'children': []
		},
		{
		'id': 4,
		'group': 'child1',
		'children': []
		}
	]},
	{
	'id': 0,
	'group': 'name',
	'children': []
	}
]
```

## model structure

```gdscript
{
	'type': ReVA_TYPE_MODEL,
	'path': null,
	'node': null,
	'attachments': {
		'list':[],
		'dict':{}
	},
	'face_bones': [],
	'success': false,
	'errors': []
}
```

- *path*: path to the model resource, must be in godot format and point to a scene with a skeleton object as root
- *node*: root object of the loaded scene, must be a skeleton
- *attachments*: at loading, *BoneAttachment*s are generated for each bone in the skeleton and referenced in 2 ways: via the bone name in *attachments.dict[bone name] = boneattachment* and in a list of all generated *BoneAttachment*s; if there are *BoneAttachment* already in the skeleton, they will not be listed in this field
- *face_bones*: if skeleton has a *ReVA_avatar_configuration.gd* linked to it, parameter *face_bones* will be used to populate this list with references to related *BoneAttachment*
- *success*: boolean set to true if the json has been loaded successfully
- *errors*: a list of errors with level (ReVA_ERROR, ReVA_WARNING or ReVA_INFO) with text description

