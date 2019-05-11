:construction: PAGE UNDER CONSTRUCTION :construction:

Due to the way world creation and chunk generation work in Spigot, **Thermostats** cannot remap biomes in the chunks that are initially generated on world creation. The newly-created chunks are generated before **Thermostats** can remap them. If you want them to be included in the biome remapping, they must be reset manually (and since these chunks are most likely in the world spawn area, you probably do want them remapped). World repair is a little complicated. There are three different procedures that can be used to accomplish it. We recommend option 1.

### Initial steps, before executing one of the world repair options
- Make a backup of the server data.
- Configure **Thermostats** to remap the target world.
Edit _**plugins/Thermostats/config.yml**_. Replace _**world_name_goes_here**_ with the name of the target world.
- Start the server. The logs will display the following warning, which may be safely ignored:
  > [Server thread/WARN]: [Thermostats] World with name '_**name_of_target_world**_' was not found
- Create the target world. For **Multiverse-Core**, the command is:
  > mv create _**name_of_target_world**_ normal -s _**seed**_
- Adjust the world settings as desired. In changes are made, remember to reload the settings. For **Multiverse-Core**, the command is:
  > mv reload
- Stop the server.
- Save a backup of the server data.

### Option 1: World regeneration using region deletion
After the target world has been generated, the initial chunks may be removed and regenerated.

This procedure must be executed while the server is stopped.

- Verify that the server is stopped, and that a backup of the server data has been saved.
- Remove all MC regions of the target world. For **Linux**, the command is:
  > rm _**name_of_target_world**_/region/*
- Start the server. The initial chunks will be regenerated, under the influence of **Thermostats**.

### Option 2: World regeneration using **WorldRegen**
After the target world has been generated, the initial chunks may be removed and regenerated. **WorldRegen** supports removal and regeneration of complete worlds (except the primary world).

This procedure will be executed while the server is running.

- Install **WorldRegen**. Note: At this writing, **WorldRegen** was not available for Spigot 1.14.x.
- Start the server.
- Connect to the console.
- Regenerate the target world.
  > worldregen _**name_of_target_world**_

  The initial chunks will be regenerated, under the influence of **Thermostats**. 

### Option 3: Chunk replacement using **WorldEdit**
After the target world has been generated, the initial chunks may be removed and regenerated, while the server is running. **WorldEdit** supports selection and regeneration of existing chunks (or larger areas).

This procedure will be executed while the server is running. It is very labor intensive, so is not recommended. But it is the only method that can regenerate only select portions of a world. Note that if the selected area is large, the server will lag sufficiently that players will be disconnected. 

- Start the server.
- Connect to the server with an account that has full **WorldEdit** permissions.
- Select a chunk (or larger area). To select the current chunk, the command is:
  > //chunk

  To select a larger area, use the **WorldEdit** wand or position-selection commands.
- Regenerate the selected area.
  > //regen
- Repeat until all desired areas have been regenerated.

**WorldEdit** changes may not be reflected until the player disconnects and reconnects.