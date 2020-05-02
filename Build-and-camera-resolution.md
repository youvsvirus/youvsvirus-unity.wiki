#  Settings during development
## For moving game scenes needing edge colliders
* In the editor set your game view to 16:9 since this is what we will build for.
* In all game scenes add the script CameraResolution.cs to the main camera. This will make sure that the scene view remains constant for all screen resolution later on. It will add lettterboxes or pillarboxes (black bars), respectively.
* This script also attaches the edge colliders so that they always remain on the edges of the scene even when the resolution changes.
## For static game scenes without edge colliders
* In the editor set your game view to 16:9 since this is what we will build for.
* Clicking on the main menu scene, and in the game view under 16:9 uncheck "low resolution aspect ratios", instead check (VSync (GameView only) which can then be unchecked again. Don't know what the latter does. Then, my main menu looks exactly like it appears on the web.
* Attach the script UIResolution.cs to the main camera. This will make sure that the scene view remains constant for all screen resolution later on. It will add lettterboxes or pillarboxes (black bars), respectively. It won't add colliders
* Even though in the scene view your scene may be shown as cut off, as soon as you hit play you will see that this is not the case.
* Also: In the Canvas: Set "Render Mode" to "World Space" and drag the "Main Camera" from the hierarchy into the inspector's "event camera". Otherwise the script cannot work.

*Note*: Attach the background camera in ALL scenes which will make sure that the background is always simply black.

#  Settings during build
* Make sure that your Edit --> Project Settings --> Player --> Settings for WebGL --> Default Canvas Width / Height is set to 1280x720 
   