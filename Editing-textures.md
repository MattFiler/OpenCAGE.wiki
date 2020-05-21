<img src="https://i.imgur.com/O4BbbZl.png" align="right" width="50%">

The Alien: Isolation Mod Tools have the functionality to import and export textures from the game. Alien: Isolation uses a proprietary "TEX4" texture format, however most of these can be handled as DDS. The tool allows import/export of DDS textures with a variety of DDS versions supported. Some texture files do fail to convert however, and will cause issues. If you come across a broken texture file, please report it using the [GitHub Issues tab](https://github.com/MattFiler/LegendPlugin/issues). A few failures are known (and expected) such as the SDF text files; since these are not DDS images!

Early support for DDS conversion has been implemented into the toolkit, with the ability to import/export some textures as PNG available. This is not possible for all textures just yet due to format issues, however this is a work in progress!

Similarly, preview support is also now available for some textures - select a texture in the editor to see it in the preview pane on the right side!

# Recommended Tools

There are a few tools recommended for use when working with textures from Alien: Isolation.

 * [Pico Pixel](https://pixelandpolygon.com/) is recommended for viewing exported texture .DDS files.
 * [DirectXTex](https://github.com/microsoft/DirectXTex/releases) compiled binary is recommended for converting to/from DDS formats.

# Exploring Textures

Navigate to "Content Tools" and select "Texture Import/Export". You will be presented with the texture tool, this is a decompiled view of the game's texture archive for whatever map is selected in the bottom right of the window. To understand which map is which, check out [the wiki page](https://github.com/MattFiler/LegendPlugin/wiki/Map-Names).

Every map in the game utilises its own textures, so to change a texture used across all maps, you will have to swap through each map in the editor's map select dropdown and replace the texture for each.

Underneath the map selection dropdown is a button: "Launch Game To Selected Map". This will open Alien: Isolation to the map which is currently loaded into the texture tool which can be useful for quickly jumping into the game to test out edits. Be aware, as this functionality launches the game with certain parameters, you may have to tab into Steam for the game to open, where you will be presented with a launch options warning. This is an issue with Steam - not the mod tools!

All textures within the loaded map's archive are displayed on the left of the screen. Files are grouped into folders which can be expanded by pressing the "+" icon on their left hand side. Folders are represented by a folder icon, and files are represented by a file icon.

Click on a file in the left of the window to see more information about it on the right hand side.

# Exporting/Importing Textures

To export a texture, select it from the list and press "Export" under "File Utilities". Similarly, press "Import" to import a new file.

Some textures support PNG export/import. Select on the types dropdown in the save panel to see if this is the case for the texture you're working with! Typically the rule is that if the preview is working, you'll also have PNG support.