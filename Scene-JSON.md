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

Currently four distinctions are made for media objects, below each one is described with some examples

## Text Media Objects

## Audio Media Objects

## Video Media Objects

Video media objects are supported via Vimeo and our own implemented video store.  This allows video to be added using a vimeo URL or a video file to be selected for upload.  For best playback performance, uploading video media through the upload section of the Scene editor is recommended.

```javascript
<Examples of video media objects>
```

## Modifying the display playback of Media Objects using CSS

Each media object an describe some additional changes to display to be made, this is achieved using CSS.

<CSS examples>