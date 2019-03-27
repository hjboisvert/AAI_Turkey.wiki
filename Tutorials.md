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