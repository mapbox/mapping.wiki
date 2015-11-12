### Getting familiar with shortcuts in JOSM

As you draw using the JOSM editor, or correct map errors on to-fix, keyboard shortcuts can save help you save a great deal of time and increase the quality of your mapping [strokes replaced] if used correctly. Here we'll cover keyboard shortcuts on JOSM - default settings, how you can customize these to suit your preferences, and shortcuts most popular with the data team.

##### Basic Shortcuts [Default]

By default, the JOSM editor comes pre-loaded with approximately 100+ shortcuts which cover everything from downloading/uploading map data from the OpenStreetMap server, adding/editing/deleting tags, validating results, and working with nodes, ways, and polygons.

![image](https://cloud.githubusercontent.com/assets/8562256/7113237/5beb62a8-e1ef-11e4-832d-0fa5e827503e.png)

_Under **Tools** on the menu bar, you can see some of the basic default shortcuts on JOSM_

The default shortcuts on JOSM are a great way to get started, but once you are familiar and start speed mapping, you may want to consider customizing the JOSM shortcuts to fit your mapping preferences. For example, you can customize shortcuts to allow you to map quickly without having to take your right hand off the mouse.

Action | Keyboard Shortcut
---- | ----
Uploading the edit | ` 
Downloading data | Q
Deleting data | D

To access the Shortcuts Menu, go to `Preferences` on the JOSM menu bar. Within `Preferences`, click the `Options` button on the left (seventh button).

![Insertar imagen](https://cloud.githubusercontent.com/assets/8562256/7113851/91ed7494-e1f5-11e4-81ab-c867f164518e.png)

Here is a comprehensive categorized list of shortcuts everyone should be familiar with. 

#### JOSM Shortcuts

*DATA*

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
OPEN | open a file | **COMMAND + O**
SAVE | save current data | **COMMAND + S**
DATA DOWNLOAD | download map data from OSM server | **Double tap spacebar**
DATA UPLOAD | upload all changes in the active data layer to the OSM server | **COMMAND + SHIFT + UP ARROW**

-----

*BASIC MAP EDITING*

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
SELECTION | select, move, scale, and rotate objects | **S**
NODES | draw nodes | **A**
BUILDINGS | draw building | **B**
DRAW | fast drawing mode | **SHIFT + F**
ZOOM | zoom and move map | **Z**
DELETE | delete nodes or ways | **COMMAND + D**
SPLIT WAY | split a way at a selected node | **P**
COMBINE WAY | combine several ways into one | **C**
REVERSE WAY | reverse the direction of all selected ways | **R**
SIMPLIFY WAY | delete unnecessary nodes from a way | **SHIFT + Y**
ALIGN NODES IN CIRCLE | move the selected nodes into a circle | **O**
ALIGN NODES IN LINE | move the selected nodes into a line | **L**
MIRROR | mirror selected nodes and ways | **SHIFT + M**
FOLLOW LINE | continues drawing a line that shares nodes with another line | **F**
ADD NODE | add a node by adding latitude/longitude or easting/northing | **SHIFT + D**
CREATE CIRCLE | create a circle from three selected nodes | **SHIFT + O**
MERGE NODES | merge nodes into the oldest one | **M**
JOIN NODE TO WAY | include a node into the nearest way segment | **J**
MOVE NODE INTO WAY | move node into the nearest way segments and include it | **N**
DISCONNECT NODE FROM WAY | disconnect nodes from a way they currently belong to | **ALT + J**
UNGLUE WAYS | duplicate nodes that are used by multiple ways | **G**
JOIN OVERLAPPING AREAS | join areas that overlap each other | **SHIFT + J**
CREATE MULTIPOLYGON | create a multipolygon | **COMMAND + B**
UPDATE MULTIPOLYGON | update a multipolygon | **COMMAND + SHIFT + B**

----

*ACCURACY & PRECISION*

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
PARALLEL WAYS | make parallel copies of ways | **SHIFT + P**
WAY ACCURACY | improve the accuracy of ways | **W**
ORTHOGONALIZE SHAPE | move nodes so all angles are 90 or 180 degrees | **Q**
DISTRIBUTE NODES | distribute the selected nodes to equal distances along a line | **SHIFT + B**
EXTRUSION | create areas | **X**
BUILDING SIZE | set building size | **COMMAND + ALT + B**

----

*PRESETS*

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
SEARCH PRESETS | show preset search dialogue | **F3**


*JOSM USER INTERFACE*

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
PREFERENCES | open a preferences dialogue for global settings | **COMMAND + ,**
LAYERS WINDOW | open a list of all loaded layers | **ALT + SHIFT + L**
TAGS/MEMBERSHP WINDOW | open tags window for selected objects | **ALT + SHIFT + P**
SELECTION WINDOW | open a selection list window | **ALT + SHIFT + T**
RELATIONS WINDOW | open a list of all relations | **ALT + SHIFT + R**
WIREFRAME VIEW | enable/disable rendering the map as wireframe only | **COMMAND + W**

----

*IMAGERY*

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
IMAGERY OFFSET | download offset for current imagery from a server | **COMMAND + ALT + I** 

----

*CONFLICTS*

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
CHECK AUTHOR | open list of people working on a selected object | **ALT + SHIFT + A**
RESOLVE CONFLICT | resolve a conflict | **ALT + SHIFT + C**

----

*REVIEW/VALIDATION*

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
CHANGESET MANAGER | toggle visibility of changeset manager window | **COMMAND + ALT + C**
VALIDATION WINDOW | open validation window | **ALT + SHIFT + V**
VALIDATE | performs data validation | **SHIFT + V**
FILTERS | filter objects and hide/disable them | **ALT + SHIFT + F**
HISTORY JOSM | check history of an object | **CONTROL + H**
HISTORY WEB | check the history of object on web | **COMMAND + SHIFT + H**