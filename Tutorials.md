## GitHub

GitHub for Beginners: https://www.youtube.com/watch?v=0fKg7e37bQE

Command Line for Beginners: https://www.youtube.com/watch?v=HVsySz-h9r4

Markdown Language Cheatsheet: https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet

## PhotoScan

https://www.agisoft.com/pdf/metashape-pro_1_5_en.pdf

## Meshmixer

https://help.autodesk.com/view/MSHMXR/2019/ENU/

## Touch Designer
https://www.derivative.ca/Education/BestWorkshopVideos088/

## Mad Mapper
http://madmapper.com/tutorials/

## Max/MSP
https://cycling74.com/tutorials/page/1

## ISADORA
https://support.troikatronix.com/support/solutions/folders/13000005117

https://www.youtube.com/user/troikatronix/videos?view=0&sort=da&flow=grid

## Field

http://openendedgroup.com/field/StandardLibrary.html

## QLab
https://figure53.com/docs/qlab/v3/general/getting-started/

## Pd
https://puredata.info/docs

## Unity

https://unity3d.com/learn/tutorials?_ga=1.70542419.294187649.1474591501

## Maya

https://www.youtube.com/mayahowtos

## Affectiva

https://knowledge.affectiva.com/docs/getting-started-with-the-emotion-sdk-for-ios-macos

## SketchUp

https://www.sketchup.com/learn/videos/826

https://www.youtube.com/watch?v=AfDcW2SgINs

## TexturePacker

https://www.codeandweb.com/texturepacker

## Unity

Steps for Character Generation (and Export Settings):

1) Set up an account at: https://charactergenerator.autodesk.com/ [sign up for & verify student account with city tech email here: https://www.autodesk.com/education/free-software/character-generator]
2) Select New Character
3) Pick Standard Male (for Brando) & Customize
4) Pull up CU images of Brando from the movie you watched as a reference (ideally front, side & hair)
5) Go through each feature (face, eyes et al) & select 2 characters to structurally blend to get a close approximation of this character.
6) Then select extras (eye color, hair, clothing et al)
7) Click finish (and wait for design to be rendered)
8) When thumbnail appears, you can select arrow key to “generate” character, unless you need to further edit
9) A window will pop up with some options, select: low poly resolution (for free, though high better), quads, generic.fbx & maya.mb, height should be btw 168-80 cm, textures: clothes, specular & normal map, facial expressions: facial bone rig, rest leave as default resolution & orientation
10) Then select “Generate” (which will take awhile)
11) Purchase & Download .zip [note: if you set up with school email, it will be free]
12) Unzip & you’ll find an .FBX & .mb file, as well as the “skin” = UV map for the face & body textures
13) You'll just need the generic.fbx file to bring into Unity assets folder.

Steps for Level Design:

1) Add all assets (obj, fbx, mp3, ogg vorbis, png, jpeg) to the asset folder inside your Unity Project File
2) Launch Unity Scene inside assets folder
3) Make sure you're on Scene Tab, and then drag objects into skybox
4) Use the transform tool to move, rotate & scale objects on the X, Y & Z axis.
5) You can also adjust, by select object in the hierarchy & manually changing the position in the inspector window.
6) Right click, let's you move around objects, dial zoom, and pressing down on dial allows you to pan.

Steps for Skybox:

1) Select a Skybox from this free site: http://www.custommapmakers.org/skyboxes.php (make sure the 6 images are 2048x2048)
2) Put them in your assets folder in Textures
3) For each texture you need to change the wrap mode from Repeat to Clamp. If you don’t do this colors on the edges will not match up:
4) Create a new Material by choosing Assets->Create->Material from the menu bar.
5) Select the shader drop-down in the top of the Inspector, choose Skybox/6 Sided.
6) Assign the 6 textures to each texture slot in the material. You can do this by dragging each texture from the Project View onto the corresponding slots.
7) To Assign the skybox to the scene you’re working on, next choose Window->Lighting from the menu bar.
8) In the window that appears select the Scene tab, and Drag the new Skybox Material to the Skybox slot.
9) You will also need to change the resolution to match to the resolution of the images.
10) If you simply wan to swap out existing images, you can always add Skybox to the Main Camera, by selecting Camera, then clicking Component > Rendering > Skybox

Steps for Terrain:

1) Select GameObject > 3D Object > Terrain
2) Click on Terrain in the Hierarchy window, then examine the inspector, you will see a number of tools (i.e. increase, decrease & smooth terrain, paint features, add trees & flowers et al)
3) Select the last box with the gear (settings) first, so we can change the size (note, you'll need to have a texture file for this in your assets folder)
4) Then we can add a texture by selecting the paint brush tool, and then edit texture button > add texture
5) Next, we can start adding & reshaping mountains by selecting the proper up/down/tear icon, and moving your cursor around.
6) Lastly, we can trees, grass & flowers via the proper icons, and selecting edit to adding prefabs &/or new textures.

Steps for First Person Controller:

1) Go into Standard Assets > Prefabs > First Person Controller, then drag into Scene
2) Then, delete the Main Camera (which is a default) by right clicking, and hitting delete.
3) When you run the game, you'll see can usual your arrows or WASD to control the player.
4) To attach this controller to your character, you'll need to parent it (but we'll need to test if rigged properly)
5) You can also adjust the inputs or add new key inputs by going to Edit > Project Settings > Input

Steps for Audio Trigger:

1) select object
2) add a box collider or mesh collider, resize to 2, and check "is triggered"
3) create a new script or just drag the one i attached here to the inspect window below box collider to add script component to the character).
4) create a new game object > audio > audio source, i called it “X.” make sure to click off "Play on Wake"
5) drag this audio source “X” to the new script component where it says "audio source."
6) next drag the audio clip to the new script where it says "audio clip."
7) last step is you'll have to add a "Player" tag to the FPS controller. To do this, see pix == where it says "tag" you'll click on drop down menu & select "add tag," then click on plus, and call it "Player" [you'll see this is invoked in the "audioTrigger" script]. It basically tells the system only to trigger sound when the player character hits it.
8) Once you add it to tag list, you'll have to select it from drop down to replace the default "untagged."
9) Lastly, if you want you clip to trigger more than once, you'll have to set the boolean to "false." But leave as true for now.

Sample Code for audioTrigger:

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class audioTrigger : MonoBehaviour 
{

	public AudioSource SoundSource;
	public AudioClip Sound;

	private bool hasPlayedAudio;

	void OnTriggerEnter(Collider other)
	{
		if (other.CompareTag ("Player") && hasPlayedAudio == false)
			SoundSource.PlayOneShot(Sound);
			hasPlayedAudio = true;
	
	}

 }

## AR Vuforia

OVERVIEW:

https://library.vuforia.com/articles/Training/Image-Target-Guide

For Android: https://www.youtube.com/watch?v=AxsY2DuSfnw

Download these (for building app)

https://developer.android.com/studio/

https://www.oracle.com/technetwork/java/javase/downloads/index.html

Vuforia Set Up:

1. Create new Unity project (3D).
2. If installed already, you’ll find in GameObject > Vuforia & also in Build & Player settings. Double Check. If not installed, click install in XR Settings, then import all packages.
3. If already installed, you’ll need to activate instead Player Settings > XR Settings by checking.
4. Access Vuforia SDK by first adding ARCamera via GameObject drop down, and Deleting Main Camera, then save Scene.
5. Press “Open Vuforia Configuration” [put in app license key, which you can get from registering for the Developers portal by hitting Dev > Add License after you sign in, then copy & paste #/letters back into Unity, hit save & press play, then you should see video.]
6. Load and activate all Target Databases [to explore various types & add your own, sign into same portal above to add/manage targets].
7. Print some targets from /Editor/Vuforia/ForPrint. [you’ll need to go to assets in Unity & click Vuforia + free = Core Sample].
8. Next add targets to your scene: GameObject > Vuforia > Image [can adjust in inspector]
9. Add digital assets next (i.e. 3D models) by placing assets as children of the target in the scene hierarchy. *Vuforia automatically sets up the necessary rendering & physics behaviors via DefaultTrackableEventHandler.cs.
10. You can play scene to test in the Vuforia simulator [select configure in WebCam section]
11. Build app same way as other Unity apps for IOS: https://unity3d.com/learn/tutorials/s/mobile-touch

Triggering Sound associated with Target:

https://developer.vuforia.com/forum/faq/unity-how-can-i-play-audio-when-targets-get-detected

Part IV: Markerless Location-Based AR

1, Go to drive & download UFO: https://drive.google.com/drive/folders/1SGhOkcNuXQrs62zD6etWGY1j-p7GDbHr?usp=sharing
2. Drag into assets. You could also import these drone assets from inside Unity store: https://assetstore.unity.com/packages/3d/characters/robots/scifi-enemies-and-vehicles-15159
3. Drag UFO obj into scene & change scale to .1, .1, .1 [if you can’t find it, select object in hierarchy, then press SHFT + F]
4. Use transform tools to drag the UFO into the FOV (of AR camera). [you may need to click on the camera to see where it is]
5. Click play, and you should see the UFO inside your camera view.
6. But this will be static & stuck to your camera, so we want to detach it.
7. Click on your camera, go to properties, and change “World Center Mode” to “device tracking”
8. Click Vuforia Configure, make sure “enable device pose” is checked, then it will map to your gyroscope. **
9. But, this will be a fixed distance from camera, so we want to add actual location next by creating a C# script.
10. First, we’ll add a UI > Text by right clicking in the hierarchy, call it “Distance.”
11. Inside Inspector type in “Distance: string of #s” & change text to white, and Horizontal Overflow to overflow.
12. Next, right click on your Canvas, and create UI > Image to create a background, resize & center around Text.
Change color & width.
13. Then click on Distance and go to tag, add a tag, and call it “distanceText”
14. Go back & select Distance, and link the correct Tag from drop down.
15. Also, you ‘ll need to click on canvas again to change “Canvas Scaler” to “Scale with Screen Size.” You can also change the “Distance” anchor preset to default to bottom.
16. Now go to Flying Disk & add a component, new script, call it “AugmentedScript”, C#.
17. Copy script (and comments) & paste from below into your new C# component in MonoDev:

using UnityEngine;
using System.Collections;
using UnityEngine.UI;

public class AugmentedScript : MonoBehaviour
{

private float originalLatitude;
private float originalLongitude;
private float currentLongitude;
private float currentLatitude;

private GameObject distanceTextObject;
private double distance;

private bool setOriginalValues = true;

private Vector3 targetPosition;
private Vector3 originalPosition;

private float speed = .1f;

IEnumerator GetCoordinates()
{
//while true so this function keeps running once started.
while (true) {
// check if user has location service enabled
if (!Input.location.isEnabledByUser)
yield break;

// Start service before querying location
Input.location.Start (1f,.1f);

// Wait until service initializes
int maxWait = 20;
while (Input.location.status == LocationServiceStatus.Initializing && maxWait > 0) {
yield return new WaitForSeconds (1);
maxWait–;
}

// Service didn’t initialize in 20 seconds
if (maxWait < 1) {
print (“Timed out”);
yield break;
}

// Connection has failed
if (Input.location.status == LocationServiceStatus.Failed) {
print (“Unable to determine device location”);
yield break;
} else {
// Access granted and location value could be retrieved
print (“Location: ” + Input.location.lastData.latitude + ” ” + Input.location.lastData.longitude + ” ” + Input.location.lastData.altitude + ” ” + Input.location.lastData.horizontalAccuracy + ” ” + Input.location.lastData.timestamp);

//if original value has not yet been set save coordinates of player on app start
if (setOriginalValues) {
originalLatitude = Input.location.lastData.latitude;
originalLongitude = Input.location.lastData.longitude;
setOriginalValues = false;
}

//overwrite current lat and lon everytime
currentLatitude = Input.location.lastData.latitude;
currentLongitude = Input.location.lastData.longitude;

//calculate the distance between where the player was when the app started and where they are now.
Calc (originalLatitude, originalLongitude, currentLatitude, currentLongitude);

}
Input.location.Stop();
}
}

//calculates distance between two sets of coordinates, taking into account the curvature of the earth.
public void Calc(float lat1, float lon1, float lat2, float lon2)
{

var R = 6378.137; // Radius of earth in KM
var dLat = lat2 * Mathf.PI / 180 – lat1 * Mathf.PI / 180;
var dLon = lon2 * Mathf.PI / 180 – lon1 * Mathf.PI / 180;
float a = Mathf.Sin(dLat / 2) * Mathf.Sin(dLat / 2) +
Mathf.Cos(lat1 * Mathf.PI / 180) * Mathf.Cos(lat2 * Mathf.PI / 180) *
Mathf.Sin(dLon / 2) * Mathf.Sin(dLon / 2);
var c = 2 * Mathf.Atan2(Mathf.Sqrt(a), Mathf.Sqrt(1 – a));
distance = R * c;
distance = distance * 1000f; // meters
//set the distance text on the canvas
distanceTextObject.GetComponent<Text> ().text = “Distance: ” + distance;
//convert distance from double to float
float distanceFloat = (float)distance;
//set the target position of the ufo, this is where we lerp to in the update function
targetPosition = originalPosition – new Vector3 (0, 0, distanceFloat * 12);
//distance was multiplied by 12 so I didn’t have to walk that far to get the UFO to show up closer

}

void Start(){
//get distance text reference
distanceTextObject = GameObject.FindGameObjectWithTag (“distanceText”);
//start GetCoordinate() function
StartCoroutine (“GetCoordinates”);
//initialize target and original position
targetPosition = transform.position;
originalPosition = transform.position;

}

void Update(){
//linearly interpolate from current position to target position
transform.position = Vector3.Lerp(transform.position, targetPosition, speed);
//rotate by 1 degree about the y axis every frame
transform.eulerAngles += new Vector3 (0, 1f, 0);

}
}

18. Before we get started, let’s change the position of the Flying Disk to 4.3, 29.7, 200 inside the inspector. Go to Scene view & make sure inside the FOV.
19. Let’s build this out. Go to File > Build Settings, and change Settings to IOS (or Android).
20. Then click Player Settings, and change “Bundle Identifier” to: com.youname.appname & also add the following to “Location Usage Description:” get gps coordinates.
21. Finally, hit build & run.
** You might have to go back & reselect ARCamera, and make sure “Device Tracking” still selected, as well as open Config, and make sure under “Device Tracker” that “enable device pose tracking” checked and under “Model Correction Mode” change it to “Handheld.”

// Project 3 – Final Maker-Based Format

Check List:

Make sure you have a Vuforia Developer Account
Make sure you have a Unity Account
Make sure you have an Apple ID for iOS deploy
Make sure you have Xcode
Make sure you have Android SDK & Java JDK for Android deploy
Make sure you create a folder on your Desktop for your AR Project, and inside put all your assets
Make sure you have a printed copy of all your targets
Vuforia Steps:

1. Sign on to Vuforia Developer Portal

2. Get License > Development [give a name, and confirm]

3. Click on Target Manager Tab > Add a Database > [name, and select device]

add targets, then under type select single image [select your target image, width 1 (proportional relationship to Unity), and check out rating to see how good your image is for tracking]
click on “show feature” to see a map of features from image that are being used to trigger content [more features = better tracking behavior]
4. When done adding targets, click Download Database  (this creates a package that we can import into Unity), [chose in the form of unity editor]

5. Drag database package into your AR project folder on Desktop with all your assets (i.e. target images & 3D models)

6. We’re done with Vuforia, but keep it open to get License Key to plug into Unity.

7. Open Unity next.

Unity Steps:

1. Create a New Project, name it, and save on desktop inside folder created for AR Project

2. Go to File > Build Setting > Player Settings > XR Settings, and check “Vuforia Augmented Reality” to create Resources folder & Configuration file.

3.Click on Vuforia Config and Add License Key from Vuforia

4. Import Vuforia Package (from asset store) – [SDK already there]

5. Import Image Target Database you created in Vuforia Developer Portal, then activate it in the Vuforia Configuration

6. Next Add Image Target Prefab to scene window via GameObject > Vuforia > Image

7. Select image target to bring up properties, default to center of coordinate system (0,0,0).

8. Choose corresponding database to just imported, then within database choose specific image target [*If does not show up, go to image target & reset via the settings icon.]

9. Next set up AR camera via Prefabs AR or GameObject > Vuforia > ARCamera, reset to 0,0,0, rotate camera by 90 on x axis to see image target

10. Delete the main camera

11. Import 3D content, via import assets (.obj or .fbx) or by dragging into assets folder

12. Then place it on top of target to make the 3D object a child of image target

13. Play or simulate & will trigger 3D object *[make sure web cam is found in config settings]

14. Set up other image targets (you can add as many as you have)

15. For multiple simultaneous image targets, you need to set the max tracked to # you will trigger for both in & out inside the Vuforia Config inspector.

16. Save scene to assets folder.

Build Steps:

iOS

1. Open the Scene to load project

2. File > Build Settings > iOS = switch platforms [if gray, then you have to download the iOS module > open download page & open package & install] * will need to restart unity for it to activate

3. Need Xcode [check to see if on computer or download for your operating system]

4. Player Settings > [keep default, except other settings: bundle identifier [unique id for your software app; reverse of website] com.appledeveloperid.nameofapp

5. Build & Run

6. Save [will by default into unity project file]; it will take awhile to Compile Code, then automatically Opens Xcode.* [if this does not happen, go to apple developer site & get Xcode].

7. If it is opening for the first time, click enable, and unlock device. [make sure device is connected via USB]

8. Click on name of project & it will bring up settings, then check if bundle identifier is correct

[check automatically sign in, then add apple id & password.* [if you do not have an apple id, you can get one for free at the apple developer site]

9. Next, choose Team, select your own personal team, and then it will automatically create provisioning code et al.

10. Hit Play, then pushes app onto iPhone.* [wait until symbol files are finished processing. When it’s down it says “Clean Succeeded.”]

11. APP should show up [and if an untrusted developer message pops up, to make go away, go into settings of device > general > device management > trust

12. Then launch app, allow it to access camera. VOILA!

Android

1. Open Unity Project, then Add Open Scenes via

File > Build Settings > Android > Switch Platform

2. Next, you need to import a few assets for the package

Android SDK (download & install)
Java JDK (download & install) [accept & find mac version]
3. Then we have to put these package paths into unity via Preferences > External Tools

Android studio > Preferences > Appearance & Behavior > System Settings > Android SDK [will show you location], plus also select which operating system for your device. then download.

4. Java [should be in the Library on HD]

5. Now, check Player Settings [default, unless you want to create your own icon], except again Package Name where you put your unique identifier: com.developername.appname, and also

Minimum API & Target API Level [matches the operating system on phone]

6. Before you hit build & run, you need to go into your android phone & change some settings.

Settings > About Phone > Build Number [note version], click 7 times to become a developer [seriously!]

7. Now the Developer Options available (go back up a level to see), click “on” at top of the page, and also make sure usb debugging mode is “on” * [turn these off when you’re not testing things]

8. Then phone is ready for Unity upload

9. First, you’ll also need download this directly to your Android device https://www.android.com/filetransfer/ to your  *[Put APK on cloudsharing platform (i.e. dropbox, google drive) & then download to form]

9. Now back in Unity, hit build & run, and upload the app to the phone

10. When it asks where you want to save, save it in your unity project folder on the desktop.

11. When it finishes compiling, it should automatically give you access to track image targets with your phone.

