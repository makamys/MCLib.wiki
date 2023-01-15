# UpdateCheck

This is a library module Minecraft mods can use to check for updates. When there are mods with updates available, a button will appear in the main menu.
![](img/menu_gui.png)
Clicking this button will open a simple HTML file containing the results of the update check.

This HTML is generated in `<instance folder>/updates.html`, even on servers. The button only exists for convenience's sake.
![](img/updates_html.png)

*Note: the results in the picture are dummy data provided by test cases, not real world results.*

You can also add update check tasks for non-mod *components* such as resource packs, or custom categories you define.

# Usage

Use `MCLibModules.updateCheckAPI`'s methods to register update check tasks before the post-init phase.

## Example
```java
@EventHandler
public void onConstruction(FMLConstructionEvent event) {
	MCLib.init();
}

@EventHandler
public void preInit(FMLPreInitializationEvent event) {
	MCLibModules.updateCheckAPI.submitModTask(MODID, "@UPDATE_URL@");
}
```

Here `@UPDATE_URL@` is a URL to an update JSON file that you have to host somewhere, like GitHub.

# Update JSON file format

The format is a superset of the [Forge update JSON file](https://docs.minecraftforge.net/en/1.12.x/gettingstarted/autoupdate/) format.

```json
{
  "homepage": "<homepage/download page for your mod>",
  // OR
  "homepages": {
    "<website name>": "<url>",
    ...
  },
  "promos": {
    "<mcversion>-latest": "<modversion>"
    // Declare the latest "bleeding-edge" version of your mod for the given Minecraft version
  }
}
```
* Define the download page in either the `homepage` or `homepages` member.
  * `homepage` lets you specify a single URL with no custom display name
  * `homepages` lets you specify multiple URLs with custom display names. Useful if your mod is released on multiple 
platforms.
    * (Not part of the original Forge spec. Only available in MCLib 0.3.7+.)
* Define the latest version in the `promos`.`<mcversion>-latest` member.
* The `<mcversion>` member and `promos`.`<mcversion>-recommended` member mentioned in the Forge documentation are ignored.

## Example

This is a valid update JSON with multiple homepages.

```json
{
  "homepages": {
    "GitHub": "https://github.com/me/mymod/releases",
    "Modrinth": "https://modrinth.com/mod/mymod/versions",
    "CurseForge": "https://www.curseforge.com/minecraft/mc-mods/mymod/files"
  },
  "promos": {
    "1.7.10-latest": "1.3.3.7"
  }
}
```