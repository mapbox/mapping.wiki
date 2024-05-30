---
title: Reviewing your edits
---

## JOSM Validator

The easiest way to [fix common mapping issues]({{site.baseurl}}/becoming-a-power-mapper/fixing-common-mapping-issues/) is to use the inbuilt validator in JOSM. All edits made in a session are automatically validated and a warning will be displayed before upload if any suspicious data is found.

![screenshot 2015-12-11 14 30 37](https://cloud.githubusercontent.com/assets/126868/11739757/c77832c0-a013-11e5-8568-c6dd6624e127.png)

### Usage

* Select the data you want validated and press `Shift+V` or hit `Validate` from the Validator panel. If no data is selected, the Validator will run on all the data in the active layer.
* A *Validation errors* layer will be added to your *Layers* to highlight features with errors.
* The *Validation Results* panel will display all the detected errors.  Select any of the detected errors to fix. You can right click an entry and zoom to the location if needed.

![using validator]({{site.baseurl}}/images/validator_using.gif)

The **Validation Results** have several buttons activated to navigate and fix errors:
* **Select** – Select the objects of the selected error.
* **Lookup** – Looks up the selected primitives in the error list.
* **Validation** – Start validation process for current selection or all objects (when nothing selected).
* **Fix** – Fix an error (only when automatically fixable).
* **Ignore** – Ignore an error or a group of errors in future tests.

### Customizing error detection

By default the validator checks against a wide range of [data issues](https://josm.openstreetmap.de/wiki/Help/Preferences/Validator), many of which may not be important or may contain false positives. You can customize the settings from *Preferences > Data Validator*

![validator settings]({{site.baseurl}}/images/validator_settings.gif)


For more details check the [OSM Wiki](http://wiki.openstreetmap.org/wiki/JOSM/Validator) and the [LearnOSM Guide](http://learnosm.org/en/coordination/review/#data-validation)

## Overpass Turbo

You can quickly query and visualize OSM data live using **[Overpass Turbo](http://overpass-turbo.eu/s/ddp)**.

![screenshot 2015-12-11 16 14 31](https://cloud.githubusercontent.com/assets/126868/11741952/4795d602-a022-11e5-8043-0e7014baebbc.png)

### Usage

- [Browse the map](http://overpass-turbo.eu) to the area of interest or alternatively set a bounding box using the map tool on the left.
- Write an [Overpass Query](http://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL) in the query editor or use the *Wizard* for simple tag queries like `highway=motorway or highway=trunk`
- Optionally add a [MapCSS](http://wiki.openstreetmap.org/wiki/Overpass_turbo/MapCSS) style to visualize the results
- Hit `Run` to execute the query on the OSM data and display the results.
*Tip: By default small ways are rendered as circles. To fix this check the `Don't display small features as POIs` option from `Settings > Map`*

For more details check the [OSM Wiki](http://wiki.openstreetmap.org/wiki/Overpass_turbo), [Learn Overpass](http://osmlab.github.io/learnoverpass//en/) or some common [example queries](https://gist.github.com/ramyaragupathy/ffb3f225ccba4545398f).

---
title: JOSM shortcuts
---

As you draw using the JOSM editor, or correct map errors on to-fix, keyboard shortcuts can save help you save a great deal of time and increase the quality of your mapping [strokes replaced] if used correctly. Here we'll cover keyboard shortcuts on JOSM - default settings, how you can customize these to suit your preferences, and shortcuts most popular with the data team.

![](https://scontent-frt3-1.xx.fbcdn.net/hphotos-xfl1/t31.0-8/920735_554891274669057_2113729309314231818_o.jpg)
*Use the [JOSM cheatsheet](http://www.openstreetmap.org/user/baditaflorin/diary/37606) by user:baditaflorin*


## Basic Shortcuts [Default]

By default, the JOSM editor comes pre-loaded with approximately 100+ shortcuts which cover everything from downloading/uploading map data from the OpenStreetMap server, adding/editing/deleting tags, validating results, and working with nodes, ways, and polygons. See the [Common Keyboard Shortcuts](https://josm.openstreetmap.de/wiki/Presets/CommonKeyboardShortcuts) on the JOSM wiki for more details.

![image](https://cloud.githubusercontent.com/assets/8562256/7113237/5beb62a8-e1ef-11e4-832d-0fa5e827503e.png)

_Under **Tools** on the menu bar, you can see some of the basic default shortcuts on JOSM_

The default shortcuts on JOSM are a great way to get started, but once you are familiar and start speed mapping, you may want to consider customizing the JOSM shortcuts to fit your mapping preferences. For example, you can customize shortcuts to allow you to map quickly without having to take your right hand off the mouse.

Action | Keyboard Shortcut
---- | ----
Uploading the edit | <kbd>`</kbd><!--`-->
Downloading data | <kbd>Q</kbd>
Deleting data | <kbd>D</kbd>

To access the Shortcuts Menu, go to **Preferences** on the JOSM menu bar. Within **Preferences**, click **Options**  on the left (seventh button).

![configure_image_shortcuts](https://cloud.githubusercontent.com/assets/353700/11626533/8cbfdb90-9d09-11e5-8641-8a1260e232a8.png)


Here is a comprehensive categorized list of shortcuts everyone should be familiar with. 

### JOSM Shortcuts

#### DATA

ACTION | DESCRIPTION | Mac | Win/Linux
---- | ---- | ---- | ----
OPEN | open a file | `Cmd+O` |
SAVE | save current data | `Cmd+S` |
DATA DOWNLOAD | download map data from OSM server | `Cmd+Shift+Down` |
DATA UPLOAD | upload all changes in the active data layer to the OSM server | `Cmd+Shift+Up` |

-----

### Basic map editing

ACTION | DESCRIPTION | Mac | Win/Linux
---- | ---- | ---- | ----
SELECTION | select, move, scale, and rotate objects | `S`| `S`
NODES | draw nodes | `A`| `A`
BUILDINGS | draw building | `B`| `B`
DRAW | fast drawing mode | `Shift + F` |
ZOOM | zoom and move map | `Z`| `Z` 
DELETE | delete nodes or ways | `Cmd + D`
SPLIT WAY | split a way at a selected node | `P`| `P`
COMBINE WAY | combine several ways into one | `C`| `C`
REVERSE WAY | reverse the direction of all selected ways | `R`| `R`
SIMPLIFY WAY | delete unnecessary nodes from a way | `Shift+Y`
ALIGN NODES IN CIRCLE | move the selected nodes into a circle | `O`| `O`
ALIGN NODES IN LINE | move the selected nodes into a line | `L`| `L`
MIRROR | mirror selected nodes and ways | `Shift+M` |
FOLLOW LINE | continues drawing a line that shares nodes with another line | `F`| `F`
ADD NODE | add a node by adding latitude/longitude or easting/northing | `Shift+D` |
CREATE CIRCLE | create a circle from three selected nodes | `Shift+O` |
MERGE NODES | merge nodes into the oldest one | `M`| `M`
JOIN NODE TO WAY | include a node into the nearest way segment | `J`| `J`
MOVE NODE INTO WAY | move node into the nearest way segments and include it | `N`| `N`
DISCONNECT NODE FROM WAY | disconnect nodes from a way they currently belong to | `Alt+J` |
UNGLUE WAYS | duplicate nodes that are used by multiple ways | `G`| `G`
JOIN OVERLAPPING AREAS | join areas that overlap each other | `Shift+J` |
CREATE MULTIPOLYGON | create a multipolygon | `Cmd + B` |
UPDATE MULTIPOLYGON | update a multipolygon | `Cmd+Shift+B` |

----

## Accuracy & precision

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
PARALLEL WAYS | make parallel copies of ways | `Shift+P`
WAY ACCURACY | improve the accuracy of ways | `W`
ORTHOGONALIZE SHAPE | move nodes so all angles are 90 or 180 degrees | `Q`
DISTRIBUTE NODES | distribute the selected nodes to equal distances along a line | `Shift+B`
EXTRUSION | create areas | `X`
BUILDING SIZE | set building size | `Cmd+Alt+B`

----

## Presets

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
SEARCH PRESETS | show preset search dialogue | `F3`


## User interface

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
PREFERENCES | open a preferences dialogue for global settings | `Cmd + ,`
LAYERS WINDOW | open a list of all loaded layers | `Alt+Shift+L`
TAGS/MEMBERSHP WINDOW | open tags window for selected objects | `Alt+Shift+P`
SELECTION WINDOW | open a selection list window | `Alt+Shift+T`
RELATIONS WINDOW | open a list of all relations | `Alt+Shift+R`
WIREFRAME VIEW | enable/disable rendering the map as wireframe only | `Cmd+W`

----

## Imagery

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
IMAGERY OFFSET | download offset for current imagery from a server | `Cmd+Alt+I` 

----

## Conflicts resolution

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
CHECK AUTHOR | open list of people working on a selected object | `Alt+Shift+A`
RESOLVE CONFLICT | resolve a conflict | `Alt+Shift+C`

----

## Review/validation

ACTION | DESCRIPTION | SHORTCUT
---- | ---- | ----
CHANGESET MANAGER | toggle visibility of changeset manager window | `Cmd+Alt+C`
VALIDATION WINDOW | open validation window | `Alt+Shift+V`
VALIDATE | performs data validation | `Shift+V`
FILTERS | filter objects and hide/disable them | `Alt+Shift+F`
HISTORY JOSM | check history of an object | `Ctrl+H`
HISTORY WEB | check the history of object on web | `Cmd+Shift+H`

---
title: Saving and loading a JOSM session
---

It is possible to save a JOSM session similar most GIS software (in QGIS we call it a project file).  The JOSM session saves your current map view, OSM data and loaded layers such as imagery. 

The JOSM session is available in **File** menu.  You need to be in **Expert mode** to access this feature.  
To activate Expert mode, go to JOSM Preferences, activate **Expert mode** by clicking the checkbox.

## Saving a JOSM session

Load any of your preferred layers in JOSM.  
Save the JOSM session file clicking, **File > Session > Save session as ...**
Select any layers you want loaded when you start a new JOSM session.

![josm_session_save2]({{site.baseurl}}/images/saving-a-josm-session.gif)

## Loading a JOSM session

To load a previously saved JOSM session, click **File > Session > Load session**.
Select the `.jos` you saved.

![josm_session_load2]({{site.baseurl}}/images/loading-a-josm-session.gif)

NOTE: Do not save any OSM data within your `.jos` file.  Always load new data to avoid data conflicts. 

Examples of session files we use in the [/mapping repo](https://github.com/mapbox/mapping/tree/master/JOSM/sessions).

---
title: Reverting changes
---

* https://help.openstreetmap.org/questions/731/how-can-i-revert-a-changeset
* http://wiki.openstreetmap.org/wiki/JOSM/Plugins/Reverter

---
title: Advanced JOSM customization
---


Hidden settings in JOSM can be configured directly from the advanced preferences panel. This also gives you access to export and import your configuration profiles.

The panel is hidden by default and is shown as the last option when `Expert mode` is enabled.

![screenshot 2015-10-15 14 42 52](https://cloud.githubusercontent.com/assets/126868/10509569/890e64b8-734b-11e5-988f-26596f9d42d9.png)

**Note** JOSM will need  to be restarted for any changes to take effect.

---
title: Advanced mapping guide
---

## Roads

**Neighborhood grid**

Residential buildings are usually located on a `residential` or `living_street` and has access to a road only on one side, and optionally on the backside via a `service alleyway`. A building with residential roads on multiple sides is a sign of mistaking building shadows for streets. The street grid in an an area will have repeating patterns that make it easy to guess how the roads are laid even if they are obscured by trees.
![untitled](https://cloud.githubusercontent.com/assets/126868/9808707/434854d4-587f-11e5-9132-c9e0824bd9e5.gif)


**Using Fast draw plugin**

* Install and use **Fast draw** plugin (`shift + F`).
* Press down arrow to simplify way, up arrow to add more complexity and then `Enter`.
* `Q` to simplify straight segments of roads.
* Shortcuts to tag each type of road classification **Preferences > Customize the icons in the toolbar > Presets > highways/ features that require shortcut > highways/streets > select the road you want to add as shortcut > right click on the shortcut and add a shortcut**.

*Video* [Faster draw in JOSM](https://youtu.be/xqDd-Crk3o4)

## Buildings

* **Parallel buildings** can be traced using the **building tools** plugin (`B`). Select a building and using the tool align subsequent buildings to the first one in one step.
![untitled](https://cloud.githubusercontent.com/assets/126868/9729213/73f5971e-562b-11e5-8c86-a1fa91eb969e.gif)

* You can use the **Area extrude** tool (`x`), to quickly add details to the outlines by creating new nodes (double click) and then dragging the faces.
![untitled](https://cloud.githubusercontent.com/assets/126868/9730603/419f04bc-5635-11e5-8ab8-bda7b1223892.gif)

* **Compound buildings** To combine overlapping buildings, select both building and click *Join overlapping Areas* (`Shift + J`). For several intersecting buildings, use `I > Shift+J`. Or, use the *Auto Tools > Combine LA buildings*.

![untitled](https://cloud.githubusercontent.com/assets/126868/9731646/c5816cd8-563b-11e5-84c4-497d9ac7536f.gif)


* In *Extrusion mode* (`X`), do `Ctrl + Cmd` to redraw/reshape buildings for irregularly shaped buildings.


![x-ctrl cmd](https://cloud.githubusercontent.com/assets/13744156/25951924/cf3403da-367c-11e7-84d7-fa43187b38f4.gif)


* In *Extrusion mode* (`X`), add four nodes in a segment, hold the `Ctrl + Cmd` key, and drag the middle segment to create pyramidal extrusions.

![pyramidal buildings](https://cloud.githubusercontent.com/assets/13744156/25951031/190971be-367a-11e7-9de1-12bae8b9a056.gif)

* Double tap `A` to draw buildings with irregular sized extrusions. Or create several smaller buildings 

![double tap a](https://cloud.githubusercontent.com/assets/13744156/25951540/aab0855c-367b-11e7-814d-e874320fc4ab.gif)

* For buildings sharing the same wall, draw buildings (`B`) and, select intersecting node and click *Join Node to a Way* (`J`) or *Move Node unto Way* (`N`).

![join j](https://cloud.githubusercontent.com/assets/13744156/25953311/90f74560-3680-11e7-8936-254744c3aeb3.gif)

* To split a single building into two, select two nodes and select *Split Object* (`Alt + X`)

![alt x_split_buildings1](https://cloud.githubusercontent.com/assets/13744156/25953093/03458b0a-3680-11e7-91dc-b5e1bfc81e12.gif)

* Use *Terracer* plugin for multiple same shaped buildings sharing the same wall (`Shift + T`)

![terrace](https://cloud.githubusercontent.com/assets/353700/25843868/63539886-34c6-11e7-9ac1-84419da6e512.gif)

* For circular features, draw the diameter, select the way, and click *Tools > Create Circle* (`Shift + O`).

* Use *Resize* tool (`Ctrl + Alt`) to re-size shape.

*Videos*

* [Drawing different types of buildings](https://www.youtube.com/watch?v=VNPfKh_ZI58&feature=youtu.be)
* [Tracing touching buildings in JOSM](https://www.youtube.com/watch?v=7GQtNnjIO0Q&feature=youtu.be)

## Others

**Individual parking spaces**

Draw a box enclosing the parking spaces and use the [terracer plugin](http://wiki.openstreetmap.org/wiki/JOSM/Plugins/Terracer) to create a grid. Replace the default `building=yes` tag with `amenity=parking_space`. If you created adjacent grids, you would want to use the validator to automatically merge the overlapping nodes.
![untitled](https://cloud.githubusercontent.com/assets/126868/9601159/7ae06fd6-50bd-11e5-85ac-4fc3d00d7fbb.gif)

**Tagging driveway through a building**

![screen shot 2015-05-28 at 12 40 31 pm](https://cloud.githubusercontent.com/assets/10308123/7854419/f19e7898-0536-11e5-8e57-ffa455325588.png)

Relevant tagging option for building would be 

 `building=roof` and `layer=1`  

Highway road under the roof tagging options

    covered=yes
    highway=footway
    highway=residential
    highway=service

**Tagging stadium tracks**

![image](https://cloud.githubusercontent.com/assets/369696/7835918/184508f2-0485-11e5-8378-b7b405c7c843.png)

Relevant tagging option for Stadium would be 

- trace centerline of track  as line (`leisure=track;area=no`)
- connect centerlines with surrounding foot paths or streets where possible

---
title: Fixing common mapping issues
---

Identifying common mistakes made by mappers for road network and knowing how to fix them is important to improve the quality of the map. If you spot mistakes which needs major fixing, send a friendly message on the users' changeset on what is wrong and how it could be fixed. You can use this guide as a reference while fixing data errors in JOSM.

### Highway errors

| Issue | Whats wrong | How to fix it | Tips |
| ----- |------------ | ------------- | ---- |
|**Overlapping ways** | [![](https://cloud.githubusercontent.com/assets/11504548/7966913/a0edc5a6-09ec-11e5-9583-fd510c0ab6fd.png)](https://cloud.githubusercontent.com/assets/11504548/7966913/a0edc5a6-09ec-11e5-9583-fd510c0ab6fd.png)  A highway which run over itself or another way with the exact same road classification. (Note the arrows on the selected way) | Run validator `shift+V` —> Among validator errors/warnings select `Overlapping ways` —> Delete the overlapping way, make sure there are no gaps or missing pieces left behind. | 
|**Untagged Ways**|[![untagged](https://cloud.githubusercontent.com/assets/6770741/11389187/c0354348-9363-11e5-9441-5c9833d8b4b2.gif)](https://cloud.githubusercontent.com/assets/6770741/11389187/c0354348-9363-11e5-9441-5c9833d8b4b2.gif) Ways with no tags associated with the geometry | Run validator `shift+V` —> Among validator errors/warnings select `Untagged ways` —> Select individual ways and add appropriate highway tags| Refer OpenStreetMap wiki on [highway tagging schema](http://wiki.openstreetmap.org/wiki/Key:highway)|
|**Crossing ways**|![crossing_way1](https://user-images.githubusercontent.com/13744156/36120674-f4338f9c-1011-11e8-84b0-17b2bed75ade.png) The ways (with highway/railway/waterway tags) that crosses in same [layer](https://wiki.openstreetmap.org/wiki/Key:layer) with no crossing/intersecting node | Run validator `shift+V` —> Among validator errors/warnings select `Crossing ways` —> `shift+I` to add the intersecting node | Install [`utilsplugin2`](https://www.mapbox.com/mapping/mapping-with-josm/#plugins) to get advanced intersection modeling features. Refer to this [guide](https://www.mapbox.com/mapping/becoming-a-power-mapper/josm-shortcuts/) for JOSM shortcuts.|
|**Self-intersecting ways**|![ ](https://user-images.githubusercontent.com/13744156/36121254-96ca175c-1013-11e8-99d3-b8cbd36a4006.png) A highway which intersects itself, possibly sharing same nodes at intersection.| Run validator `shift+V` —> Among validator errors/warnings select `Self-intersecting way` —> Split using shortcut (`P`) at the intersection (common node) and delete the segment which is intersecting the highway||
|**Way end node near other highway**|![way end](https://user-images.githubusercontent.com/13744156/36121644-d783bb94-1014-11e8-8871-b8e30e212f99.png) A highway node which ends near to other highways but dont connect each other.| Run validator `shift+V` —> Among validator errors/warnings select `Way end node near other highway` —> Select individual node and press `shift+J` to form the connection.||
| **Add `layer=1` for bridges**|[![bridgefilter](https://cloud.githubusercontent.com/assets/6770741/11365662/e2c2b5bc-92cd-11e5-830d-2a165b896181.gif)](https://cloud.githubusercontent.com/assets/6770741/11365662/e2c2b5bc-92cd-11e5-830d-2a165b896181.gif)If there is a lot bridges without `layer=1` tag, you can filter bridges easily.|Go to every bridge and look into imagery for it's layers (layer=1, layer=2 etc) and add |OSM Wiki on [bridge](http://wiki.openstreetmap.org/wiki/Key:bridge)|
|**Add junction=roundabout**|[![junction](https://cloud.githubusercontent.com/assets/6770741/11375904/cd5a8336-9303-11e5-8cb3-2ea99a610142.gif)](https://cloud.githubusercontent.com/assets/6770741/11375904/cd5a8336-9303-11e5-8cb3-2ea99a610142.gif)|Add `junction=roundabout` for circle| OSM Wiki for [roundabout](http://wiki.openstreetmap.org/wiki/Tag:junction%3Droundabout)|
|**Possibility to improve alignment**|[![improvement](https://cloud.githubusercontent.com/assets/6770741/11390603/e4807660-9371-11e5-94e8-fabf25e62fa4.gif)](https://cloud.githubusercontent.com/assets/6770741/11390603/e4807660-9371-11e5-94e8-fabf25e62fa4.gif)| Use `W` to align the lines/polygons to the imagery| |

### Non-Highway errors

|**Overlapping buildings**|[![screen shot 2015-11-24 at 5 50 20 pm](https://cloud.githubusercontent.com/assets/6770741/11366588/222087f6-92d4-11e5-8a45-2189e3b2e961.png)](https://cloud.githubusercontent.com/assets/6770741/11366588/222087f6-92d4-11e5-8a45-2189e3b2e961.png) Buildings which are overlapping, should be separated | Run Validator and separate manually, use 'Q' to orthogonalise it| Check OSM wiki on [building](http://wiki.openstreetmap.org/wiki/Buildings) for more information.|
|**Split bridge at exact location**|[![image](https://cloud.githubusercontent.com/assets/1152236/7830938/6a645932-046f-11e5-8f6b-560054ac584c.png)](https://cloud.githubusercontent.com/assets/1152236/7830938/6a645932-046f-11e5-8f6b-560054ac584c.png) Should split bridge exactly to match imagery| Switch between Bing/Mapbox to clear confusion| OSM wiki on [bridge](http://wiki.openstreetmap.org/wiki/Key:bridge)|
|**Crossing waterways/highways**|[![crossingwater](https://cloud.githubusercontent.com/assets/6770741/11389332/779fd81c-9365-11e5-9467-7cdd96b3a2a3.gif)](https://cloud.githubusercontent.com/assets/6770741/11389332/779fd81c-9365-11e5-9467-7cdd96b3a2a3.gif)| Run `shift+v` to get all crossing waterways and highways| Add `layer=1` to bridges to solve the issue|[bridge](http://wiki.openstreetmap.org/wiki/Key:bridge)|
|**Missing highway names**|[![missingnames](https://cloud.githubusercontent.com/assets/6770741/11389598/44b162d8-9368-11e5-8b53-7228fd992ebc.gif)](https://cloud.githubusercontent.com/assets/6770741/11389598/44b162d8-9368-11e5-8b53-7228fd992ebc.gif) The names of highways should be added using recent TIGER (Only for USA) data| Steps to add predefined [imagery sources](https://josm.openstreetmap.de/wiki/Help/Preferences/Imagery) in JOSM | OSM wiki on [TIGER](http://wiki.openstreetmap.org/wiki/TIGER)| 
|**Abbreviated road names**|[![abbreviated](https://cloud.githubusercontent.com/assets/6770741/11389977/8352e5a4-936b-11e5-9b0c-c3b01e9e7857.gif)](https://cloud.githubusercontent.com/assets/6770741/11389977/8352e5a4-936b-11e5-9b0c-c3b01e9e7857.gif)| Do not abbreviate street names, write full name| E.g: Boulevard as Blvd, Street as St, Court as Ct, Drive as Dr etc|

---
title: Useful Overpass queries
---


## Newer than a given date

```css
{% raw %}
[out:xml][timeout:600];
(
  way["highway"](newer:"2015-05-30T07:00:00Z")({{bbox}});
);
out body;
>;
out skel qt;
{% endraw %}
```

## Changes in a given time period

```css
{% raw %}
[out:xml][timeout:600];
(
  way["highway"](changed:"2015-05-14T07:00:00Z","2015-05-30T07:01:00Z")({{bbox}});
);
out body;
>;
out skel qt;
{% endraw %}
```

## Provide two dates and generate a difference between the two

```css
{% raw %}
[diff: "2015-06-30T15:00:00Z","2015-09-21T15:00:00Z"][out:xml][timeout:25];
(
  way["highway"]({{bbox}});
);
out body;
>;
out skel qt;
{% endraw %}
```

## Extract edits of a user

```css
{% raw %}
[out:json][timeout:25];
(
  node(user:"ramyaragupathy")({{bbox}});
  way(user:"ramyaragupathy")({{bbox}});
  relation(user:"ramyaragupathy")({{bbox}});
);
out body;
>;
out skel qt;
{% endraw %}
```

## Extract a particular tag

```css
{% raw %}
[out:json][timeout:25];
(
  node["amenity"="hospital"]({{bbox}});
  way["amenity"="hospital"]({{bbox}});
  relation["amenity"="hospital"]({{bbox}});
);
out body;
>;
out skel qt;
{% endraw %}
```

## Extract all amenities

```css
{% raw %}
[out:json][timeout:25];
(
  node["amenity"]({{bbox}});
  way["amenity"]({{bbox}});
  relation["amenity"]({{bbox}});
);
out body;
>;
out skel qt;
{% endraw %}
```

## Find a particular tag without someother key value

```css
{% raw %}
[out:json][timeout:25];
(
  node["highway"="footway"]["footway"!~"."]({{bbox}});
  way["highway"="footway"]["footway"!~"."]({{bbox}});
  relation["highway"="footway"]["footway"!~"."]({{bbox}});
);
out body;
>;
out skel qt;
{% endraw %}
```

## Query within query

```css
{% raw %}
[out:json][timeout:250];
(
  (
    way({{bbox}})[highway='primary'];
    relation({{bbox}})[highway='primary'];
  )->.a;
  node.a[name='Sand Hill Road'];
);
out body;
>;
out skel qt;
{% endraw %}
```

## Search for a tag in an area

```css
{% raw %}
[out:json][timeout:250];
(
  area[name="Palo Alto"];
  way(area)["building"];
  relation(area)["building"];
);
out body;
>;
out skel qt;
{% endraw %}
```
---
title: Useful OSM resources
---
The OSM ecosystem has an array of tools that you can use to extract, modify, visualize data, and contribute to!

## Mapping
- [OSM Map features](http://wiki.openstreetmap.org/wiki/Map_Features)
- [Taginfo - tagging stats](http://taginfo.openstreetmap.org/)

## Survey tools
- [Fieldpapers](http://fieldpapers.org) for paper based surveying
- [Mapillary](http://mapillary.com/) for crowdsourcing streetview imagery

### Tasking Tools
- [To-fix](http://osmlab.github.io/to-fix/)
- [Map Roulette](http://maproulette.org/)
- [Map tasking manager](http://tasks.openstreetmap.us/) for coordinating mapping in a continuos area

## Data
- [Awesome GeoJSON](https://github.com/tmcw/awesome-geojson) - list of some awesome tools around GeoJSON
- [Overpass Turbo](http://overpass-turbo.eu/) for querying OSM by properties
- [GeoJSON.io](http://geojson.io/) for creating / editing GeoJSON data
- [Dropchop](http://dropchop.io/) for GIS based actions
- [Flatten GeoJSON attributes](http://batpad.github.io/geojson-flatten-tags/) Converter
- [Merge GeoJSONs](https://github.com/mapbox/geojson-merge)
- [Minjur](https://github.com/mapbox/minjur) for converting large OSM data to GeoJSON 
- [tippecanoe](https://github.com/mapbox/tippecanoe) Builds vector tilesets from large collections of GeoJSON features 
- [Collection of useful GeoJSON tools](https://github.com/tmcw/awesome-geojson)
- [toGeoJSON](http://mapbox.github.io/togeojson/) toGeoJSON turns KML & GPX into GeoJSON


### Visualization
- [OSM Changes Visualization](https://github.com/ericfischer/osm-animate)
- [Compare OSM and Google Maps](http://lxbarth.com/compare/#17/33.81196/-117.91879)

### Extracts
- [OSM planet extracts](http://planet.osm.org)
- [Geofabrik region extracts](http://download.geofabrik.de/openstreetmap/)
- [Mapzen metro extracts](https://mapzen.com/data/metro-extracts)
- [OSM QA Tiles](http://osmlab.github.io/osm-qa-tiles/)

### QA and Activity Tracking
- [OSM Inspector](http://wiki.openstreetmap.org/wiki/OSM_Inspector) 
- [WHODIDIT](http://zverik.osm.rambler.ru/whodidit/) OpenStreetMap Changeset Analyzer
- [Heatmap](http://yosmhm.neis-one.org/)

For full list check the [OSM Wiki](http://wiki.openstreetmap.org/wiki/Quality_assurance)


## Community
- Use the [history tab on the map](http://www.openstreetmap.org/history#map=14/51.5150/-0.0972) to find and message active mappers nearby
- Write on your [OSM Diaries](http://www.openstreetmap.org/diary) to bring up issues for community discussion
- Join your local [community mailing list]() for discussions on various topics
- [Who is around me?](http://resultmaps.neis-one.org/oooc) Find local mappers

### Contribute
- To the [OSM Homepage](https://github.com/openstreetmap/openstreetmap-website)
- To the development of the [OSM map style and cartography](https://github.com/gravitystorm/openstreetmap-carto/issues)
- By publishing your tool on [osmlab](https://github.com/osmlab)
- [OSM wiki: Contribute](http://wiki.openstreetmap.org/wiki/How_to_contribute)

### Guides and FAQ
- [OSM wiki FAQ](http://wiki.openstreetmap.org/wiki/FAQ)
- [OSM help](https://help.openstreetmap.org)
- [LearnOSM mapping guides](http://learnosm.org)
- [HOT OSM tracing guides](http://hotosm.github.io/tracing-guides/)
- [Mapbox Guides](https://www.mapbox.com/guides/)
- [State of Satellite imagery](http://satsummit.github.io/landscape/)
- [Satellite and Sensor Database](https://www.itc.nl/research/products/sensordb/searchsat.aspx)
