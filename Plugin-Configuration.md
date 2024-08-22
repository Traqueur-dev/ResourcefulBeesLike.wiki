# Plugin Configuration

Welcome to the Plugin Configuration guide for **ResourcefulBeesLike**. This page provides detailed instructions on how to configure the various aspects of the plugin to suit your needs. Below, you will find explanations for each configuration file and how to use them effectively.

IMPORTANT: NEVER TOUCH `config-version` value in the *.yml file ! It's for developement and manage automatic addition to your files if i develop new entry.

## languages Folder

The `languages` folder contains all the language files used by the plugin. Here, you can create or modify the language settings for the plugin’s interface and messages. 

- **Supported Languages:** Currently, the plugin supports both French and English. If you want to add another language, you can create a new file in this folder and translate the strings accordingly.

To configure or add a new language:
1. Navigate to the `languages` folder.
2. Open an existing language file or create a new one using the appropriate language code (e.g., `fr_FR.yml` for French).
You can set the key of each lang on `languages.yml` file and change your lang in it.

languages.yml :
```yml
languages:
- fr_FR: fr.yml
- en_US: en.yml

used_lang: en_US
```

<any-lang>.yml
```yml
sand_bee: Sand Bee
[...]
andesite_bee: Andesite Bee

sand_bee_honey_name: Sand Honeycomb
[...]
andesite_bee_honey_name: Andesite Honeycomb

sand_bee_honeycomb_block_name: Sand Honeycomb Block
[...]
andesite_bee_honeycomb_block_name: Andesite Honeycomb Block

upgrade_1_name: Tier 1

bee_give_beehive: You have received a Beehive &upgrade& !
bee_give: You have received a &beetype& !
bee_jar_give: You have received a Bee Jar !
[...]
spawn_egg_name: '&beetype& Spawn Egg'

no_permission: '&cYou do not have permission to use this command.'
only_player: '&cOnly players can use this command.'
missing_args: '&cMissing arguments.'
arg_not_recognized: '&cArgument &e%arg% &cnot recognized.'
requirement_message: '&cYou need &e%requirement% &cto use this command.'
```
3. Customize the text strings as needed.

## beetypes.yml

The `beetypes.yml` file allows you to define and customize different types of bees within the plugin. You can adjust various attributes such as their food sources, preferred flowers, and display names.

- **Customization Options:**
  - **Food:** Define what type of food the bees consume.
  - **Flower:** Specify which flowers bees are attracted to.
  - **Type:** Set the type key using in code for each type of bee.

To modify bee types:
0. Backup `beetypes.yml` file.
1. Open the `beetypes.yml` file.
2. Locate the bee type you want to edit or create a new entry.
3. Adjust the settings such as `food`, `flower`, and `tyoe` according to your preferences.

Exemple :
```yml
- id: 5
  type: cobblestone_bee
  food: COBBLESTONE
  flower: COBBLESTONE
```
Just stay focus to not have id in double.
Be focus you must add to <any_lang_file>.yml the key `<type>`, `<type>_honey_name` and `<type>__honeycomb_block_name`

You can manage the natural spawning options, determining which types of bees can spawn naturally.
```yml
natural_spawning:
- normal_bee: 20
- dirt_bee: 20
- sand_bee: 20
- gravel_bee: 20
- cobblestone_bee: 20
```
The number is chance to spawn (no worry if it's over 100%)

## breeds.yml

In the `breeds.yml` file, you can configure how bees breed and the outcomes of different breeding combinations.

- **Same-Type Breeding:** Bees of the same type can breed together to produce offspring of the same type. (Native in plugin)
- **Cross-Type Breeding:** When bees of different types breed, there is a 50/50 chance that the offspring will be of either parent’s type. (Native in plugin)
- **Custom Breeds:** You can configure specific breeding pairs to produce a bee of a completely different type, allowing for unique breeding possibilities. (Can be configured)

To configure breeding outcomes:
0. Backup `breed.yml` file.
1. Open the `breeds.yml` file.
2. Define the breeding rules for each type combination.
3. Specify the chance or outcome for each breed pair, including any custom third-type bees.

Exemple:
```yml
- chance: 1.0
  parents: cobblestone_bee,dirt_bee
  child: gravel_bee
```

The chance is between 0 and 1.
And you must use the `type` value of beetype to register it.

## mutations.yml

The `mutations.yml` file is where you can create or configure block mutations. These mutations occur when a bee with nectar flies over a specific block, leading to the creation of a bee spawn egg of a different type.

- **Block Mutations:** Set up specific conditions where bees interacting with blocks can cause mutations.
  
To configure block mutations:
0. Backup `mutations.yml` file.
1. Open the `mutations.yml` file.
2. Define the blocks and the conditions under which mutations can occur.
3. Specify the resulting bee type when a mutation is triggered.

Exemple:
```yml
- parent: cobblestone_bee
  block: ANDESITE
  child: andesite_bee
```
It's like breeds, enter `type` value of beetype for `parent` and `child` and Material for `block`.

## upgrades.yml

The `upgrades.yml` file allows you to create or configure upgrades for beehives. These upgrades can enhance the functionality and efficiency of your beehives in various ways.

- **Beehive Upgrades:** Customize how upgrades improve beehive performance, such as increasing production speed or capacity.

To configure beehive upgrades:
0. Backup `upgrades.yml` file.
1. Open the `upgrades.yml` file.
2. Define the types of upgrades available.
3. Set the effects and benefits of each upgrade.

Exemple:
```yml
- multiplier: 1.0
  upgrade_level: 1
  craft:
    pattern:
    - XXX
    - XBX
    - XXX
    ingredients:
      X: SHORT_GRASS
      B: BEEHIVE
  produce_blocks: false
  reducer: 1.0
```

In next version, i add the possibility to have mutltiple type of craft.
`reducer` value doesn't work for the moment.
`upgrade_level` value is name of upgrade it's must be integer. Be focus you must add to <any_lang_file>.yml the key `upgrade_<upgrade_level>_name`

## tools.yml

The `tools.yml` file is used to manage the attributes of various tools related to bees, such as the bee jar and bee box.

- **Tool Attributes:** Adjust the properties of these tools to fit your gameplay needs.

To configure tools:
1. Open the `tools.yml` file.
2. Define the attributes for each tool.
3. Customize how each tool interacts with bees and the environment.

```yml
bee-box-max-bees: 10
custom_data_jar: 100
custom_data_box: 101
crafting_enabled: true
tools-crafts:
  bee-jar:
    pattern:
    - ' X '
    - X X
    - XXX
    ingredients:
    - X: GLASS_PANE
  bee-box:
    pattern:
    - XXX
    - XBX
    - XXX
    ingredients:
    - X: OAK_PLANKS
    - B: HONEYCOMB
```

You can manage maximum bees in bee box, the custommodeldata of tools, if crafting is enable for the items and crafts (only ShapedCrafting are enable for the moment).
