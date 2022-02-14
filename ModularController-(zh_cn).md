# 模块化控制器文档

## 控制器自定义

对控制器方块本身提供的修改, 详见下例.

```json5
{
    "registryname": "japanese_barbecue_stall",
    "localizedname": "Japanese Barbecue Stall",
    "controller": {
        "fullBlock": false, // 控制器是否为完整方块
        "alphaEnabled": true, // 控制器材质是否允许半透明
        "name": "japanese_barbecue_stall", // 自定义控制器注册名 (modularcontroller:japanese_barbecue_stall), 如两个机器的控制器注册名相同, 则两个机器共用一个控制器
        "translationKey": "tile.modularcontroller.japanese_barbecue_stall.name", // 自定义控制器未本地化名
        "lightValue": 15 // 自定义控制器方块亮度
    },
    "modifiers": []
}
```

### 成型音效

向对应定义机器的 JSON 文件中, 添加 `"activated_sound"` 元素.

所有 `/ct soundevents` 输出的音效均可使用.

本模组添加的音效:

```text
modularcontroller:machine_activated_industry
modularcontroller:machine_activated_science_fiction
modularcontroller:machine_activated_steam
```

使用例:

```json5
{
    "registryname": "japanese_barbecue_stall",
    "localizedname":"placeholder",
    "activated_sound": "modularcontroller:machine_activated_science_fiction",
    "color": "535353",
    "parts": []
}
```

### 自定义模型和材质

*要使用此功能, 需要安装 ``ResourcesLoader`` 模组.*

#### Blockstates

进入 `.minecraft/resources/modularcontroller/blockstates/` 文件夹, 找到机器注册名对应的 JSON 文件.

```json5
{
  "forge_marker": 1,
  "defaults": {
    "model": "modid:filenamedefault" // 方块被放置在世界中时使用的模型
  },
  "variants": {
    "facing=north": {
      "model": "modid:filenamenorth" // 方块朝北放置时使用的模型
    },
    "facing=south": {
      "model": "modid:filenamesouth", // 方块朝南放置时使用的模型
      "y": 180
    },
    "facing=west": {
      "model": "modid:filenamewest", // 方块朝东放置时使用的模型
      "y": 270
    },
    "facing=east": {
      "model": "modid:filenameeast", // 方块朝西放置时使用的模型
      "y": 90
    },
    "inventory": [
      {
        "transform": "forge:default-block" // 方块在物品栏中显示时使用的模型
      }
    ]
  }
}
```

* `"model": "modid:filenamedefault"` 实际指向 `.minecraft/resources/modid/models/block/filenamedefault.json`, `modid` 和 `filename` 均可凭自己喜好更改.

#### 模型

打开对应模型文件, 以下为示例:

```json5
{
    "textures": {
        "all": "modid:blocks/testmmall", // 实际指向 .minecraft/resources/modid/textures/blocks/testmmall.png, 以下同理
        "north": "modid:blocks/testmmnorth",
        "east": "modid:blocks/testmmeast",
        "south": "modid:blocks/testmmsouth",
        "west": "modid:blocks/testmmwest",
        "up": "modid:blocks/testmmup",
        "down": "modid:blocks/testmmdown",
    },
    "elements": [ // 一整个方块的模型及 UV 数据, 非更换自定义模型请勿改动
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

## CraftTweaker 事件

### RecipeModifierOperation

RecipeModifierOperation 定义了 [配方修饰符](https://github.com/HellFirePvP/ModularMachinery/wiki/13.-Recipe-Modifiers-%5BAdvanced%5D) 的信息。

导包：

* `import mods.modularcontroller.RecipeModifierOperation;`
* `import mods.modularcontroller.RecipeModifierOperationWithAmount;`

`RecipeModifierOperation` 是一个枚举，它有以下成员。

```zenscript
RecipeModifierOperation.addition();
RecipeModifierOperation.multiplier();
RecipeModifierOperation.additionChance();
RecipeModifierOperation.multiplierChance();
```

`RecipeModifierOperation` 允许用乘法设定数量，将会返回 `RecipeModifierOperationWithAmount`。如 `RecipeModifierOperation.multiplier() * 5` 代表了一个将配方要求数量乘上 5 的配方修饰符。

### MachineRecipeBaseEvent

是下文的三个事件的基类。下文的事件可以使用该类的所有方法。

导包：`import mods.modularcontroller.MachineRecipeBaseEvent;`

ZenGetter

| 方法名 | 返回类型 | 描述 |
| :----: | :----: | :----: |
| pos | IBlockPos | 获取 `IBlockPos` 格式的控制器坐标. |
| world | IWorld | 获取 `IWorld`. |
| recipeID | string | 获取执行的配方的 ID ("modularmachinery:" + 脚本中定义的配方ID). |
| machineID | string | 获取执行配方的机器的 ID ("modularmachinery:" + 机器注册名). |
| facing | IFacing | 控制器的朝向 |

ZenMethod

* `IBlockPos getOffsetByFacing(int x, int y, int z);`

根据机器的朝向、坐标，将相对坐标转换为绝对坐标。如机器定义 json 将物品输入仓的位置设置为 `(2, 2, 2)`，则能用 `event.getOffsetByFacing(2, 2, 2);` 获取世界内物品输入仓的坐标。

* `addModifier(String requirementType, RecipeModifierOperationWithAmount modifier);`

额外添加配方修饰符。`requirementType` 参数是目标配方组成部分（物品、流体等）的 ID。你可以用 `/ct requirementTypes` 查看所有配方组成部分的 ID。对于 Start 事件，修饰符将会影响配方输入，Complete 事件则为输出，Tick 事件不可用这个方法。注意该方法与模块化控制器的配方修饰符相同，会影响所有物品输入/输出。若你需要只影响个别物品，见下文的 `ConditionalRequirement`。

### onMachineRecipeStart

当机器开始执行配方时触发。

导包: `import mods.modularcontroller.MachineRecipeStartEvent;`

*此事件可被取消*

ZenSetter

| 方法名 | 描述 |
| :----: | :----: |
| setFailed(String message) | 使配方执行失败(取消事件, 机器不工作), 并发送一条失败消息. |

### onMachineRecipeComplete

当机器完成执行配方时触发。

导包: `import mods.modularcontroller.MachineRecipeCompleteEvent;`

*此事件不可被取消*

### onMachineRecipeTick

当机器执行配方时，每 tick 触发一次。

导包：`import mods.modularcontroller.MachineRecipeTickEvent`

*此事件可被取消*

ZenSetter

| 方法名 | 描述 |
| :----: | :----: |
| setFailed(String message) | 使配方执行失败(取消事件, 机器不工作), 并发送一条失败消息. |

## ConditionalRequirement

ConditionalRequirement 允许对个别物品根据条件设置修饰符。

在配方添加时，使用 `RecipePrimer` 的 `addConditionalRequirement` 方法。

`addConditionalRequirement(String description, IRequirementSupplier requirementSupplier, IRecipeModifierFunction modifierFunction)`

* `description`: 该物品的描述，会显示在 JEI 显示配方的对应物品的 tooltip 内。可以直接填 lang key。
* `requirementSupplier`: 以 `RecipePrimer` 为参数，无返回值的函数。通过调用函数传入的 `RecipePrimer` 的方法，来指定将会受到条件影响的部分。你只能添加一个输入/输出，多余的将被忽略。
* `IRecipeModifierFunction`: 以 `RecipeProcessingContext` 为参数，返回 `RecipeModifierOperationWithAmount` 的函数。用于指定条件的具体逻辑，将会应用怎样的修饰符。这个函数在检查输入是否足够、输出是否能装进输出仓、消耗输入仓材料、填入输出仓材料时均会调用，所以你不应该在这个函数进行随机数操作！

`RecipeProcessingContext` 除了没有 `addModifier` 方法外，其他与 `MachineRecipeBaseEvent` 相同。

```zenscript
import mods.modularmachinery.RecipeBuilder;
import mods.modularcontroller.RecipeModifierOperation;
import mods.modularcontroller.RecipeModifierOperationWithAmount;
import mods.modularcontroller.MachineRecipeCompleteEvent;

RecipeBuilder.newBuilder("test001", "iron_centrifuge", 300)
    .addItemInput(<minecraft:apple>)
    .addItemOutput(<minecraft:dirt>)
    .addEnergyPerTickInput(20)
    // 只有下雨时才会额外输出个石头
    .addConditionalRequirement("Output while raining", function(primer) {
            primer.addItemOutput(<minecraft:stone>); // 设置会被给定条件影响的配方组成部分
        }, function(context) {
            if (!context.world.raining) {
                return RecipeModifierOperation.multiplier() * 0.0f; // 如果没有下雨，则将输出数量乘上零，即不输出
            } else return null; // 否则不返回修饰符，即保持原来设定的数量
        }
    )
    .build();
```
