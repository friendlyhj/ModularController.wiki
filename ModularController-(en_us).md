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


#### Custom model and textures for controllers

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


## CraftTweaker Events

### RecipeModifierOperation

RecipeModifierOperation defines information about the [Recipe modifier](https://github.com/HellFirePvP/ModularMachinery/wiki/13.-Recipe-Modifiers-%5BAdvanced%5D).

Import:

* `import mods.modularcontroller.RecipeModifierOperation;`
* `import mods.modularcontroller.RecipeModifierOperationWithAmount;`

`RecipeModifierOperation` is an enum class that has the following members.

```zenscript
RecipeModifierOperation.addition();
RecipeModifierOperation.multiplier();
RecipeModifierOperation.additionChance();
RecipeModifierOperation.multiplierChance();
```

`RecipeModifierOperation` allows to set the quantity by multiplication and will return `RecipeModifierOperationWithAmount`. For example, `RecipeModifierOperation.multiplier() * 5` represents a recipe modifier that multiplies the recipe requirement by 5.

### MachineRecipeBaseEvent

MachineRecipeBaseEvent is the base class for the three events below. The following events can use all the methods of this class.

Import: `import mods.modularcontroller.MachineRecipeBaseEvent;`

ZenGetter

| Method | Return Type | Description |
| :----: | :----: | :----: |
| pos | IBlockPos | Get the controller position in `IBlockPos` format. |
| world | IWorld | Get `IWorld` instance. |
| recipeID | string | Gets the ID of the executed recipe ("modularmachinery:" + the recipe ID defined in the script). |
| machineID | string | Get the ID of the machine executing the recipe ("modularmachinery:" + machine registration name). |
| facing | IFacing | Controller orientation. |

ZenMethod

* `IBlockPos getOffsetByFacing(int x, int y, int z);`

Converts relative coordinates to absolute coordinates based on the machine's orientation and coordinates. If the machine defined by JSON to set the position of item input hatch to `(2, 2, 2)`, you can use `event.getOffsetByFacing(2, 2, 2);` to get the position of item input hatch in the world.

* `addModifier(String requirementType, RecipeModifierOperationWithAmount modifier);`

Add additional recipe modifiers. The `requirementType` parameter is the ID of the target recipe component type (item, fluid, etc.) You can use the `/ct requirementTypes` command to see the IDs of all recipe component types. for Start events, the modifier will affect the recipe input, for Complete events it is the output. This method is not available for Tick events. Note that this method is the same as the modular controller's recipe modifier and will affect all inputs/outputs of the same type. If you need to affect only individual items, see `ConditionalRequirement` below.

### onMachineRecipeStart

Triggered when the machine finishes executing the recipe.

Import: `import mods.modularcontroller.MachineRecipeStartEvent;`

*This event is cancelable.*

ZenSetter

| Method | Description |
| :----: | :----: |
| setFailed(String message) | Fails the recipe execution (cancels the event, the machine does not work), and sends a failure message. |

### onMachineRecipeComplete

Triggered when the machine finishes executing the recipe.

Import: `import mods.modularcontroller.MachineRecipeCompleteEvent;`

*This event is **not** cancelable.*

### onMachineRecipeTick

Triggered once every tick when the machine executes a recipe.

Import: `import mods.modularcontroller.MachineRecipeTickEvent`

*This event is cancelable.*

ZenSetter

| Method | Description |
| :----: | :----: |
| setFailed(String message) | Fails the recipe execution (cancels the event, the machine does not work), and sends a failure message. |

## ConditionalRequirement

ConditionalRequirement allows to set modifiers for individual items based on conditions.

Use the `addConditionalRequirement` method of `RecipePrimer` when adding a recipe.

`addConditionalRequirement(String description, IRequirementSupplier requirementSupplier, IRecipeModifierFunction modifierFunction)`

* `description`: Description of the item. It will be displayed in the tooltip of the corresponding item in the JEI display recipe. You can fill in the lang key directly.
* `requirementSupplier`: function with `RecipePrimer` as argument and no return value. Specify the part that will be affected by the condition by calling the method of the `RecipePrimer` passed to the function. You can only add one input/output, the extra ones will be ignored.
* `IRecipeModifierFunction`: Function that returns `RecipeModifierOperationWithAmount` with `RecipeProcessingContext` as argument. Used to specify the specific logic of the condition, what modifier will be applied. This function is called when checking if the input is sufficient, if the output will fit in the output hatch, when consuming the input bin material, and when filling the output hatch with ingredients, so you shouldn't do random number operations in this function!

`RecipeProcessingContext` is the same as `MachineRecipeBaseEvent` except there is no `addModifier` method.

```zenscript
import mods.modularmachinery.RecipeBuilder;
import mods.modularcontroller.RecipeModifierOperation;

RecipeBuilder.newBuilder("barbecue", "japanese_barbecue_stall", 300)
    .addItemInput(<minecraft:apple>)
    .addItemOutput(<minecraft:dirt>)
    .addEnergyPerTickInput(20)
    // output additional <minecraft:stone> when it's raining
    .addConditionalRequirement("Output while raining", function(primer) {
            primer.addItemOutput(<minecraft:stone>); // set the recipe components that will be affected by the given conditions
        }, function(context) {
            if (!context.world.raining) {
                return RecipeModifierOperation.multiplier() * 0.0f; // If there is no rain, the output quantity is multiplied by zero, i.e., no output
            } else return null; // Otherwise, no modifier is returned, i.e., the original set number is maintained
        }
    )
    .build();
```
