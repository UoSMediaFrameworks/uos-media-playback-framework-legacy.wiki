# Creating and editing a scene

Scenes are currently comprised of three key elements, Scene configuration parameters, themes and attached media.  The configuration parameters will be described below.  Scene configuration parameters allow customisation of the Scene playback mechanisms for the media attached to the Scene.  Themes will be covered separately.

```javascript
{
	"name": "scene-name",
	"maximumOnScreen": {
		"image": 3,
		"text": 1,
		"video": 1,
		"audio": 1
	},
	"displayDuration": 10,
	"displayInterval": 3,
	"transitionDuration": 1.4,
	"themes": {},
	"style": {
		"backgroundColor": "black"
	},
	"scene": []
}
```

### Simple Playback controls

```javascript
        "displayDuration": 10,
	"displayInterval": 3,
	"transitionDuration": 1.4,
```

* displayDuration - In seconds, how long to display media for
* displayInterval - In seconds, when to try to add media to the display
* transitionDuration - In seconds, the period of time for transition in or out

```javascript
       "maximumOnScreen": {
		"image": 3,
		"text": 1,
		"video": 1,
		"audio": 1
	},
```

* maximumOnScreen - Enforce the maximum number of each media type during playback

# Optional Configuration Parameters

` "sceneTransition": 15 [Default],`

An optional configuration parameter can be set allowing the period of time before transition of the scene to be set, this allows adjustment of how the Scene is played back as part of a playlist 

# Themes

Any number of themes can be created within a Scene.  Themes provide a grouping option, allowing media to be grouped using tags.

```javascript
"themes": {
    "sound-only": "waterfall, bird noise",
    "Environment": "landscape, hillside"
}
```

The above example shows two themes created, used to group distinct media sets within a Scene.  Themes provide extended playback options.  Themes can also be used further for the discovery of Scenes within the application.  More on this will be covered in a latter section.

# Media Objects

Currently four distinctions are made for media objects, below each one is described with some examples.  Each media object will provide some common properties, such as tags, type and style

* tags - example `"tags": "Bird song, Audio" ` - Tags are provided within a string, as a list of comma separated values.  Tags allow the association of some meta data to describe the media objects.  Tags can then be used within Themes (a grouping of common media)

* type - This value is auto completed when added to the scene and denotes the type of media

* style - CSS driven display rules for that specific media objects.  This allows the individual change of style during display

## Text Media Objects

```javascript
{
			"tags": "",
			"type": "text",
			"text": "Text_Test_5 font change",
			"_id": "5799e35441cd81c471e29c6f",
			"style": {
				"z-index": 1,
				"font-family": "Arial, Helvetica, sans-serif"
			}
		}
```

## Audio Media Objects

Audio within Media Frameworks is handled using Soundcloud.

## Image Media Objects

```javascript
{
			"tags": "ComputerGraphics, solar system, planets, gravity, C",
			"type": "image",
			"url": "https://devuosassetstore.blob.core.windows.net/assetstoredev/586f8d357490b412f082ba00/PLANETS.png",
			"style": {
				"z-index": "1"
			},
			"_id": "586f8d5eb8678acc10b15968"
		},
```

## Video Media Objects

Video media objects are supported via Vimeo and our own implemented video store.  This allows video to be added using a vimeo URL or a video file to be selected for upload.  For best playback performance, uploading video media through the upload section of the Scene editor is recommended.

```javascript
{
			"tags": "documentary, guide",
			"type": "video",
			"url": "https://devuosassetstore.blob.core.windows.net/assetstoredev/video/raw/58684863e256a40914e8937c/InsookStudio Broll Seated MS.mov",
			"volume": 50,
			"style": {
				"z-index": "1",
				"position": "absolute",
				"left": "5px",
				"top": "5px"
			},
			"autoreplay": 1,
			"_id": "58684869e85326fcdb36339d"
		},
```

## Modifying the display playback of Media Objects using CSS

Each media object an describe some additional changes to display to be made, this is achieved using CSS.

<CSS examples>

## Scene Playback Rules

A number of playback rules are designed to allow media to be played back in three different modes
1. (DEFAULT) Shuffle all media and playback media selected at random, the random selection has some constraints wherein all media (by type) is played once before the any media can be repeated.
2. Linear playback* and random playback, wherein the linear specified media is played before the random media.  With two distinct options for the random playback to allow only media not sequenced in the linear ordering or the full media list to be used for random playback
3. Linear playback* only

* Linear playback overrides the Simple Playback controls specified in the Scene JSON. For details of these controls overridden, see [Simple Playback controls](https://github.com/UoSMediaFrameworks/uos-media-playback-framework-legacy/wiki/Scene-JSON#simple-playback-controls)

### 1. (DEFAULT) Shuffle all media and playback media selected at random

No scene JSON rules specified

### 2. Linear playback and random playback

forceFullSequencePlayback allows the linear media during playback to be fully played before moving to the next sequence

```javascript
"isLinearOptions": "playAllMedia" || "playRemainingMedia",
"forceFullSequencePlayback": true || false
```

### 3. Linear playback only

forceFullSequencePlayback allows the linear media during playback to be fully played before moving to the next sequence

```javascript
"isLinearOptions": "playOnlySequencedMedia",
"forceFullSequencePlayback": true || false
```

### Sequencing Media Objects

For media to be included in linear playback, the medias JSON must be updated to include a sequenceNumber.  This allows the media to be ordered during playback.  Take note of the above sections details on the Scene property forceFullSequencePlayback.

```javascript
"sequenceNumber": 1
```

```javascript
{
			"tags": "",
			"type": "text",
			"text": "Sequence 1",
			"style": {
				"z-index": "1"
			},
			"_id": "5896394226f0da3408ed8bb9",
			"sequenceNumber": 1
		},
		{
			"tags": "",
			"type": "text",
			"text": " Sequence 2",
			"style": {
				"z-index": "1"
			},
			"_id": "5896394a26f0da3408ed8bba",
			"sequenceNumber": 2
		}
```