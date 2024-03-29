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
W.I.P
# Items
W.I.P