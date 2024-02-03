The zone importer can be found in the file menu under `EQ->Assets->Import Zone`. You can also use the shortcut `ALT + Z`.

![image](https://github.com/LanternEQ/LanternUnityTools/assets/287216/70b1458b-2568-4aae-be8b-baa1f47d567b width="100" height="100">)

The zone importer support both single, and batch zone importing. For a single zone, you must use the short name of the zone. A reference can be found [here](https://lanterneq.com/reference/zones). You can also import several single zones at once by separating multiple shortnames with a semicolon (e.g. `airplane;akanon;arena`).

You may optionally preinstantiate the zone objects and doors in the zone prefab. This is a good option if you the zone to look correct in the editor. If you are importing zones for the LanternEQ client, leave these both disabled as the client will stream in objects and doors as you walk around the world which improves performance.

It's best to import zones in batches as it can take several hours to finish importing all of them.

When the process is complete, you can find the imported zone in `Assets/Content/AssetBundleContent/Zones/`. At the root level, you will find the assembled zone prefab containing the zone instance, object instances (if pre-instantiated), light instances, door instances (if pre-instantiated), sound instances and music instances. In the `Zone` and `Objects` subfolders, you will find the the zone and object prefabs as well as their components (meshes, materials, textures, animations).