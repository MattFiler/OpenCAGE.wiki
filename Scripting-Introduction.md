Alien: Isolation uses a custom engine named Cathode. Cathode relies on a bespoke scripting system for the logic in each level - this scripting system was developed for Alien: Isolation, and named "Cathode Scripting". The scripting system was edited through a graphical flowchart interface in a tool named "CAGE" (the Creative Assembly Game Editor).

All scripts for the game are available to add as a node in CAGE. Adding a script as a node imports it to the level, and allows you to edit its parameters. Scripts have a series of editable parameters, able to be tweaked on the node (think of UE4 Blueprints). It is these parameters that compile to COMMANDS.PAK, and are read by Cathode at runtime. This allowed scripts to be tweaked at runtime, and more importantly, allows modding of script parameters such as integers and strings.

OpenCAGE currently allows minor script editing functionality through an "alpha" release of my Cathode scripting tool. Eventually the goal is to have a fully 3D editor with graphical flowgraph support, but while work continues on understanding how to fully parse the COMMANDS.PAK format, the alpha tool's feature set is limited, with a limited UI.

Some functionality in this alpha editor is still a work in progress, so some buttons may be disabled for the time being. This is not a bug!

## Loading a script

To edit a script, launch the editor by going to "Experimental Tools" > "Edit Cathode Scripts". You can then select a level from the game in the dropdown in the top left and press "Load".

All flowgraphs (scripts) will be displayed in the hierarchy on the left hand side of the toolset.

Select a script and you will then see all of the nodes contained within that flowgraph. Nodes are displayed with their name, and their type in brackets after. To view all available node types, [click here](https://github.com/MattFiler/OpenCAGE/wiki/Cathode-Nodes).

You can select each node to load up its parameters and links. Imagine the UE4 Blueprint interface when thinking of node child/parent links - parent links come in to the node on the left hand side, and child links go out on the right.

## Editing a script

When you've loaded a node, you can edit some of its parameters. Select the dropdown of the parameter you wish to change to view all available parameters. You can either select a new parameter value from this list to change to, or you can edit the parameter's value manually by pressing the "*" button on the left of the dropdown.

Be aware that editing a parameter value through the "*" button will update the value for ALL node parameters which use it. This is a limitation of the current parsing capabilities of the COMMANDS.PAK format, and eventually will be solved to be unique for each edit.

Certain parameters may only be able to be viewed currently and not edited. This is all a work in progress - feel free to contribute towards the understanding of the format by submitting a pull request!

## Understanding Cathode

An important point to note about the Cathode scripting logic is that everything executes in a hierarchy. The "entry point" shown in the top right of the editor allows you to see the first flowgraph that the game will execute. Executing this flowgraph will execute any others it references (typically mission and environment scripts - with mission being objective based gameplay, and environments being positioning of geometry, sounds, and FX). As this is all done in consecutive order down through the child links to other flowgraphs, things like positions will stack. So for example, if a flowgraph call has a position applied, every position in that flowgraph will then be offset by that parent position.

Keep this in mind when editing values in flowgraphs called down the line. You can easily trace calls to a flowgraph by selecting the referencing node in the node list and clicking "go to" in the top right.