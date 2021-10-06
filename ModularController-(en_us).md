### Controller Customize

Modifications provided to the controller block itself, see the following example for details:

```json5
{
	"registryname": "japanese_barbecue_stall",
	"localizedname": "Japanese Barbecue Stall",
	"controller": {
		"fullBlock": false, // Whether the controller is a full block.
		"alphaEnabled": true, // Whether alpha are allowed in the controller textures.
		"name": "japanese_barbecue_stall", // Custom controller registry name (modularcontroller:japanese_barbecue_stall), if multi machines share one name, then they share the same controller.
		"translationKey": "tile.modularcontroller.japanese_barbecue_stall.name", // Custom controller unlocalize name.
		"lightValue": 15 // Custom controller block light value
	},
	"modifiers": []
}
```


### CraftTweaker Events

#### onMachineRecipeStart

Import : `import mods.modularcontroller.MachineRecipeStartEvent;`

*This event is cancelable.*

ZenGetter

| Method Name | Return Type | Description |
| :----: | :----: | :----: |
| pos | IBlockPos | Get controller's XYZ position in `IBlockPos` format. |
| world | IWorld | Get `IWorld`. |
| recipeID | string | Get the current recipe's recipe ID ("modularmachinery:" + the recipe ID which defined in scripts). |
| machineID | string | Get the current machine's ID ("modularmachinery:" + machine's registry name). |


ZenSetter

| Method Name | Description |
| :----: | :----: |
| setFailed(String message) | Make the recipe execution failed(cancel the event, the machine won't work), then send a failed message. |


#### onMachineRecipeComplete

Import : `import mods.modularcontroller.MachineRecipeCompleteEvent;`

*This event is **not** cancelable.*

ZenGetter

| Method Name | Return Type | Description |
| :----: | :----: | :----: |
| pos | IBlockPos | Get controller's XYZ position in `IBlockPos` format. |
| world | IWorld | Get `IWorld`. |
| recipeID | string | Get the current recipe's recipe ID ("modularmachinery:" + the recipe ID which defined in scripts). |
| machineID | string | Get the current machine's ID ("modularmachinery:" + machine's registry name). |


### Active sound effect

Add a `"activated_sound"` element to the machine's definition JSON.

All the sounds outputted by `/ct soundevents` are available.

Exclusive sounds that added by ModularController:
```text
modularcontroller:machine_activated_industry
modularcontroller:machine_activated_science_fiction
modularcontroller:machine_activated_steam
```

An example:
```json5
{
    "registryname": "japanese_barbecue_stall",
    "localizedname":"placeholder",
    "activated_sound": "modularcontroller:machine_activated_science_fiction",
    "color": "535353",
    "parts": []
}
```


### Custom model and textures for controllers

*In order to use this feature, you need to install the ``ResourcesLoader`` mod.*

#### Blockstates

Enter the `.minecraft/resources/modularcontroller/blockstates/` folder, find the JSON file corresponding to the registry name of the machine.

```json5
{
  "forge_marker": 1,
  "defaults": {
    "model": "modid:filenamedefault" // The model used when the block is placed in the world.
  },
  "variants": {
    "facing=north": {
      "model": "modid:filenamenorth" // The model used when the block is placed in the world facing north.
    },
    "facing=south": {
      "model": "modid:filenamesouth", // The model used when the block is placed in the world facing south.
      "y": 180
    },
    "facing=west": {
      "model": "modid:filenamewest", // The model used when the block is placed in the world facing west.
      "y": 270
    },
    "facing=east": {
      "model": "modid:filenameeast", // The model used when the block is placed in the world facing north.
      "y": 90
    },
    "inventory": [
      {
        "transform": "forge:default-block" // The model used when the block is displayed in the inventory.
      }
    ]
  }
}
```

* `"model": "modid:filenamedefault"` actually point to `.minecraft/resources/modid/models/block/filenamedefault.json`, `modid` and `filename` could be changed according to your own preferences.


#### Model

Open the corresponding model file, as an example:

```json5
{
	"textures": {
		"all": "modid:blocks/testmmall", // Actually point to .minecraft/resources/modid/textures/blocks/testmmall.png, same as below.
		"north": "modid:blocks/testmmnorth",
		"east": "modid:blocks/testmmeast",
		"south": "modid:blocks/testmmsouth",
		"west": "modid:blocks/testmmwest",
		"up": "modid:blocks/testmmup",
		"down": "modid:blocks/testmmdown",
	},
	"elements": [ // The model and UV data of a whole regular block, please do not change it unless you want to replace them with your own custom model.
		{
			"from": [0, 0, 0],
			"to": [16, 16, 16],
			"faces": {
				"north": {"uv": [0, 0, 16, 16], "texture": "#0"},
				"east": {"uv": [0, 0, 16, 16], "texture": "#0"},
				"south": {"uv": [0, 0, 16, 16], "texture": "#0"},
				"west": {"uv": [0, 0, 16, 16], "texture": "#0"},
				"up": {"uv": [0, 0, 16, 16], "texture": "#0"},
				"down": {"uv": [0, 0, 16, 16], "texture": "#0"}
			}
		},
		{
			"from": [0, 0, 0],
			"to": [16, 16, 16],
			"faces": {
				"north": {"uv": [0, 0, 16, 16], "texture": "#north"},
				"east": {"uv": [0, 0, 16, 16], "texture": "#east"},
				"south": {"uv": [0, 0, 16, 16], "texture": "#south"},
				"west": {"uv": [0, 0, 16, 16], "texture": "#west"},
				"up": {"uv": [0, 0, 16, 16], "texture": "#up"},
				"down": {"uv": [0, 0, 16, 16], "texture": "#down"}
			}
		}
	]
}

```
