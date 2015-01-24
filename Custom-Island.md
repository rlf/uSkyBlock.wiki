uSkyBlock supports custom-islands by world-edit (or mcedit) schematics.

Rules:
* Schematic must be placed in `/plugins/uSkyBlock/schematics`
* Schematic must contain
  * 1 (and only ONE) BEDROCK
  * 1 (or more) Chests (the one closest to bedrock defines the spawn point).

## Creating a Schematic
1. Create an island following the above rules.
1. Use World-Edit to mark the island (`//wand` or what-ever suits you).
1. Copy the island using World-Edit (`//copy`)
1. Save the copy as a schematic (`//schem save MyIsland`)

Now World-Edit will have placed a schematic in your `/plugins/WorldEdit/schematics` folder.

## Installing the Schematic in uSkyBlock
1. Copy the schematic to your `/plugins/uSkyBlock/schematics` folder.
1. Make sure to change the `config.yml` to name the schematic:
    ```yml
      island:
        # [filename] The schematic to use for island generation.
        # Put your schematic in the 'uSkyBlock/schematics' folder,
        # you don't need to add the '.schematic' part below.
        schematicName: MyIsland
    ```
1. Reload config `/usb reload`

Tada, now players should get your custom made schematic when they do `/is create`.