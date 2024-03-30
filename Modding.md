# Wrestler

`This will not show you how to make a actor`

1. Lets start setting up the location of your actor

- Head to this folder `Actors/DLC`

- Create the folder of your actor

- Setup your actor's ini (HUDVisible will be turned off automatically, Recommended to not have a high CharHeight for actor HUD!)

2. Lets start making an icon for your wrestler.

- Copy these templates all the way at the top of your actors ini

```
AddEffect = MOSRotating
	CopyOf = WM MOSRotating Base
	PresetName = MyWrestler Icon
	AddToGroup = Wrestle Mania - Icon
	SpriteFile = ContentFile
		FilePath = Wrestling.rte/Actors/Shared/Icons/Unknown.png

//If you want a DeathIcon
AddEffect = MOSRotating
	CopyOf = WM MOSRotating Base
	PresetName = MyWrestler DeathIcon
	AddToGroup = Wrestle Mania - Icon
	SpriteFile = ContentFile
		FilePath = Wrestling.rte/Actors/Shared/Icons/Dead.png
```

- Be sure to change the FilePath of your icon (or leave them as is to make sure)

- For your actor to use these, use the example below on how!

```
AddActor = AHuman
	PresetName = El Luchador Muy Loco
	Mass = 50
	GoldValue = 120
	Sharpness = 1
	HitsMOs = 1
	GetsHitByMOs = 1
	SpriteFile = ContentFile
		FilePath = Wrestling.rte/Actors/Base/Luchador/TorsoA.png
	FrameCount = 1
	//You don't need to copy this stuff above, this is just to make it easier to show you!

	//If you don't fill this out it will use the Unknown Icon
	AddCustomValue = StringValue
		WrestlerIcon = MyWrestler Icon // The name of your Icon

	//THIS IS OPTIONAL, if you don't have this it'll use the default
	AddCustomValue = StringValue
		DeadWrestlerIcon = MyWrestler DeathIcon // The name of your DeathIcon
```

Congratulations! you've added your first Wrestler Icon!

3. Now that you fully have your actor setup. Can't forget on actually adding it to the main game!

- Go back to the main directory and go to Actors.ini

- Add your actor in here!
```
// DLC Wrestlers

IncludeFile = Wrestling.rte/Actors/Base/MyWrestler/MyWrestler.ini
```

4. That's the ini part done! Time for the lua part! Don't worry it's not that hard :)

- Head on over to this folder... `Scripts/Modules/Game/Categorys.lua`

- When you have the file `Categorys.lua` opened look for this function called `Load_DLC_Categorys`

```
function category:Load_DLC_Categorys(menu)

	--ONLY COPY THIS!
	menu:NewCharacterCategory()
end
```

- Now to actually add your wrestler, you can copy this example and change it to the name of your actor!

```
menu:NewCharacterCategory(
"Base.rte/Culled Clone", "Base.rte/Fat Culled Clone" --Last one cannot have a comma ","
)
```
- You can have up to 23 Wrestlers in each category! (Subject to change)

- Just make sure not to have a comma for the last one! (your first actor in your category is technically your last)

EX:
```
menu:NewCharacterCategory(
"Base.rte/Culled Clone" -- GOOD
)

menu:NewCharacterCategory(
"Base.rte/Culled Clone", --BAD
)
```

Congratulations! you've added your first Wrestler!

Now when going to select a Wrestler, there should be a new `View Page` option

![Cortex_Command_pH3F2NB1su](https://github.com/Bebomonky/WrestleMania/assets/64169768/c6d34b26-702a-44b6-82e3-23e09cefb07a)

# Maps

`This will not show you how to make a proper map`

1. Lets start setting up the information of your map

- Head to this folder `Scenes/`

- You should see two folders [`Backgrounds`] [`Maps`]

- Lets start with the folder `Backgrounds`

- You will see different background sizes, currently there are only 2 supported sizes (majorly due to splitscreen, but custom sizes could work), Since they are completely pink. you can decorate your map however you like

- `640X480` is the size the Stadium and Volcano uses, `959X480` is for longer maps

- Once you have chosen the size of your map

- Head to the `Maps` folder, create a folder of your map (We will use the name `MyMap` as an example)

- Inside your map, create a ini and lua version of your map [`MyMap.ini`] [`MyMap.lua`]

2. Lets now enter the ini of your map

- I will explain in the order the file is written


- First we start with the background
```
AddBackgroundLayer = SLBackground
	PresetName = Background MyMap
	DrawTransparent = 0
	WrapX = 0
	WrapY = 0
	ScrollRatio = Vector
		X = 640
		Y = 480
	BitmapFile = ContentFile
		FilePath = Wrestling.rte/Scenes/Maps/MyMap/Background_MyMap.png
```

- Usually the background is the same size as ones in the `Backgrounds` folder
- For `959X480` scenes. It is recommended to have your background this size `1920 x 480` (Not to be confused with the files in the ACTUAL Backgrounds folder, see default maps for reference)

- Then there is the TerrainObject

- Use palette.bmp to pick the colors for your `FGColorFile` and `BGColorFile` sprite

- Use palettemat.bmp to pick the colors for your `MaterialFile` sprite
- Refer to Data/Base.rte/Material.ini on what type of material you should use
```
AddTerrainObject = TerrainObject
	PresetName = Wrestling MyMap TerrainObject
	AddToGroup = Wrestle Mania - TerrainObject //(Does nothing, subject to change)
	GoldValue = 0
	FGColorFile = ContentFile
		FilePath = Wrestling.rte/Scenes/Maps/MyMap/MatFG.png
	MaterialFile = ContentFile
		FilePath = Wrestling.rte/Scenes/Maps/MyMap/MatMAT.png
	BGColorFile = ContentFile
		FilePath = Wrestling.rte/Scenes/Maps/MyMap/MatBG.png
```
- This is your scenes Terrain which uses the background size you decided to choose!  (Refer to `Backgrounds` folder)
```
Terrain = SLTerrain
	PresetName = MyMap Terrain
	BitmapFile = ContentFile
		FilePath = Wrestling.rte/Scenes/Backgrounds/640X480.png
	WrapX = 0
	WrapY = 0
	BackgroundTexture = ContentFile
		FilePath = Wrestling.rte/Scenes/Backgrounds/640X480.png
```

- This is your preview on what your map will look like in-game
- The size of your preview is to be `110 x 52` to be previewed correctly when choosing a map!
```
AddEffect = MOSRotating
	CopyOf = WM MOSRotating Base
	PresetName = MyMap Preview
	AddToGroup = Wrestle Mania - Preview //(Does nothing, subject to change)
	SpriteFile = ContentFile
		FilePath = Wrestling.rte/Scenes/Maps/MyMap/Preview.png
	FrameCount = 1
```

- Then when you are done with everything above. Combine it all together!
```
AddScene = Scene
	PresetName = MyMap
	LocationOnPlanet = Vector
		X = 20
		Y = 270
	MetagamePlayable = 0
	Terrain = SLTerrain
		CopyOf = MyMap Terrain
	PlaceSceneObject = TerrainObject
		CopyOf = Wrestling MyMap TerrainObject
		Position = Vector
			X = 320.6
			Y = 240
		Team = 0
		PlacedByPlayer = 0
	AddBackgroundLayer = SLBackground
		CopyOf = Background MyMap
	GlobalAcceleration = Vector
		X = 0
		Y = 20
```

- Be sure to change the FilePaths and names to fit to your map!

3. Including your map into the game

- Go back to the main Directory where you see all the folders
- In the Scenes.ini file include your map!

```
IncludeFile = Wrestling.rte/Scenes/Maps/MyMap/MyMap.ini
```

- Congratulations on adding your map! That is the ini portion done!

4. Time for the lua part, unlike adding a Wrestler, it requires a bit of infromation to work!

- Head on over to this folder... `Scripts/Modules/Game/Categorys.lua`

- When you have the file `Categorys.lua` opened look for this function called `Load_DLC_Categorys`

```
function category:Load_DLC_Categorys(menu)

	--ONLY COPY THIS!
	menu:NewLevelCategory()
end
```

- Now you can add your map into that category like this!

`YOU CAN ONLY HAVE 6 MAPS PER CATEGORY`

```
menu:NewLevelCategory(
self.Act:AddLevel("MySceneName", "Display Name", "MyMap Preview", "Wrestling.rte/Scenes/Maps/MyMap/Music/Speed_It_Up.ogg", "MyMap/MyMap.lua") --Last one cannot have a comma ","
)
```

- Be sure to replace the information with your map!

- The `"Display Name"` will be the name to display ontop of your preview when selecting a map! (Not to be confused with `SceneName`)

- If you do not give a song, it'll just use a default soundtrack from CC

- A script is required for your map!

- Just make sure not to have a comma for the last one! (your first map in your category is technically your last)

EX:
```
self.Act:AddLevel("MySceneName", "Display Name", "MyMap Preview", "Wrestling.rte/Scenes/Maps/MyMap/Music/Speed_It_Up.ogg", "MyMap/MyMap.lua"),
self.Act:AddLevel("MySceneName", "Display Name", "MyMap Preview", "Wrestling.rte/Scenes/Maps/MyMap/Music/Speed_It_Up.ogg", "MyMap/MyMap.lua") -- GOOD


--DON'T DO
self.Act:AddLevel("MySceneName", "Display Name", "MyMap Preview", "Wrestling.rte/Scenes/Maps/MyMap/Music/Speed_It_Up.ogg", "MyMap/MyMap.lua"),
self.Act:AddLevel("MySceneName", "Display Name", "MyMap Preview", "Wrestling.rte/Scenes/Maps/MyMap/Music/Speed_It_Up.ogg", "MyMap/MyMap.lua"), -- BAD
)
```

5. Now that your map is added. We aren't done yet! Go back to your map folder

- Open up MyMap.lua

- Paste this template

```
local myMap = {}

function myMap:Create()
	local members = {}
	setmetatable(members, self)
	self.__index = self

	print("MAP DATA CREATED!")
	return members
end

function myMap:StartScript(activity)
	print("START SCRIPT!")
	self.Activity = activity --Recommended
end

function myMap:InitSetup()
	print("INIT SETUP!")
end

function myMap:ActiveGame()
	print("ACTIVE GAME!")
end

function myMap:UpdateScript()
	print("UPDATE SCRIPT!")
end

function myMap:EndScript()
	print("END SCRIPT!")
end

function myMap:UpdateEndScript()
	print("UPDATE END SCRIPT!")
end

--This runs one time when there is a draw
function myMap:Draw()
	print("DRAW!")
end

--This runs one time when there is a victory
function myMap:Victory()
	print("VICTORY!")
end

return myMap:Create() --Make sure to have this at the end!
```

- This template is for you to modify, look at how other maps are setup

- The main functions you need in a StartScript is...

- SetSpawn(postion, dist), SpawnSpectator (OPTIONAL), SetCrate (OPTIONAL), 

- SetSpawn is the location your actors will spawn in, the 2nd argument is the distance between the actors (when not using random spawns)

Congratulations! you've added your first Map!

Now when going to select a Map, there should be a new `View Page` option

![Cortex_Command_lUSYXOOB0g](https://github.com/Bebomonky/WrestleMania/assets/64169768/5f923e1d-77f3-4712-9f75-48cf7c5bb34c)

# Extra Map Information
- Possibly useful stuff for your map script
```
All these functions will run one time
CreateActivity Functions
myMap:StartScript() (Recommended to initialize stuff here)
myMap:EndScript() Once the game has ended
myMap:Draw() What to do when someone wins
myMap:Victory() What to do when it's a draw

All these functions will run more than one time
UpdateActivity Functions
myMap:InitSetup() This constantly runs during setup (Refer to self.StartTimeDelay in Gameplay.lua to know how long!)
myMap:ActiveGame() This updates before the gamemode is currently being updated
myMap:UpdateScript() This updates after the gamemode is currently being updated
myMap:UpdateEndScript() This runs constantly when the game has ended

Scene Info
self.Activity.CenterScene = returns Number
self.Activity.GamemodeType returns String
Base Gamemodes: FFA, LTS

Wrestler Info
self.Activity.TotalHealth = returns Number
self.Activity.TotalWrestlers = returns Number
self.Activity.IsDead[player] = returns Bool
self.Activity.WaitTimer[player] = returns Timer()
self.Activity.RespawnTimer[player] = returns Timer()
self.Activity.GameChar[player] = returns AHuman()
self.Activity.SelectedFighter[player] = returns String
self.Activity.Spawns[player] = returns Vector()

Groups
Wrestle Mania - Spectator (NPC only)
Wrestle Mania - Wrestler (Player)
Wrestle Mania - Camera (Dead Player)
Wrestle Mania - Icon (PLayer Icon)
Wrestle Mania - Container (Box)

NPC Spectator Info (Only when there are Spectators)
self.Activity.TotalSpectators = Number

Sounds
self.Activity.SFXTracks[num] (Refer to Misc.lua for the SoundsList)
```
# Items
W.I.P