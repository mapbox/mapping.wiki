## What are turn restrictions?

A turn restriction at a junction is represented by a [relation](http://wiki.openstreetmap.org/wiki/Relation) that has a set of tags describing the type of turn restriction. Turn restrictions, like `No-left-turn` and `No-U-turn`, regulate traffic flow at intersections and accurately mapping them is critical for calculating valid routes on a map. 

![image](https://cloud.githubusercontent.com/assets/3423533/15504805/5d678d70-21de-11e6-8290-d20db2380d4d.png)

## Traffic signs to be added

Refer to the table given below to spot/match the traffic sign in the Mapillary image against the list of traffic signs and it also consists of the OSM tags: 


Symbol | Description | OSM Tag | Node/Way/Relation | 
------ | ----------- | ------- | ----------------- |
![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a9/MUTCD_R3-27.svg/80px-MUTCD_R3-27.svg.png)| No straight through | restriction=no_straight_on | [Relation](http://wiki.openstreetmap.org/wiki/Relation:restriction) | 
![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/8f/MUTCD_R3-1.svg/80px-MUTCD_R3-1.svg.png)| No Right Turn | restriction=no_right_turn | [Relation](http://wiki.openstreetmap.org/wiki/Relation:restriction) |
![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/11/MUTCD_R3-2.svg/80px-MUTCD_R3-2.svg.png)| No Left Turn | restriction=no_left_turn | [Relation](http://wiki.openstreetmap.org/wiki/Relation:restriction) |
![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/2b/MUTCD_R3-3.svg/80px-MUTCD_R3-3.svg.png)| No Turns	| restriction=only_straight_on | [Relation](http://wiki.openstreetmap.org/wiki/Relation:restriction) |
![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d1/MUTCD_R3-4.svg/80px-MUTCD_R3-4.svg.png)| No U-turn | restriction=no_u_turn | [Relation](http://wiki.openstreetmap.org/wiki/Relation:restriction) |
![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a1/MUTCD_R3-18.svg/80px-MUTCD_R3-18.svg.png)| No Left or U-turn | restriction=no_left_turn; restriction=no_u_turn | [Relation](http://wiki.openstreetmap.org/wiki/Relation:restriction) |

 _The last two columns of the table enlists the correct tagging convention for adding the traffic data to OpenStreetMap._


## Using OSM Navigation Map

The [Navigation map](http://mapbox.github.io/osm-navigation-map/) helps us in recognizing the detected signage overlay from Mapillary on the map. These signage are represented using small circles in 3 colours:

- **Green** - to be validated
- **Blue** - Reviewed and found valid
- **Yellow** - Reviewed and found redundant
- **Red** - Reviewed and found invalid

When we click on the green circle, the area is automatically opened in JOSM and popup to select the review is opened in the Navigation map. The same can be opened in iD editor by clicking on **Edit Map** button on top right of the popup. Once done with the review, please add your OSM username.

![](https://cloud.githubusercontent.com/assets/126868/16987647/ffa78c4a-4eaa-11e6-8bfd-b509b20e482b.gif)


## Mapping turn restrictions with iD editor

The new version of iD, the web editor for OpenStreetMap, makes it even simpler to add turn restrictions to OpenStreetMap.

### Adding Absolute Turn Restriction:
![epl4xsg](https://cloud.githubusercontent.com/assets/17887418/17285386/fe7453f6-57df-11e6-9d1d-e65ba060bc0b.gif)

### Adding Conditional Turn Restriction:
 ![conditional tr](https://cloud.githubusercontent.com/assets/17887418/17285391/055b6240-57e0-11e6-9c9f-16880b5c6cd2.gif)

#### Mapillary overlay and Traffic Sign Overlay:
 Mapillary has an efficient tool in iD that helps in seeing detected restrictions. Here's how you enable it:
 
 ![traffic overlay mapillary](https://cloud.githubusercontent.com/assets/17887418/17285393/069163a8-57e0-11e6-9564-293d91b276bc.gif)

#### Pain Points in adding Turn Restrictions in iD editor:
1. iD editor provides no way of adding a `no_u_turn` restrictions via way. If there is a via way `no_u_turn`, you have to add it using JOSM editor.
 
 ![image](https://cloud.githubusercontent.com/assets/17887418/17285567/1a145830-57e1-11e6-8e2f-0581bc16695e.png)

2. In certain cases, adding [no_u_turn turn via node](https://github.com/mapbox/mapping/issues/213#issuecomment-234221535) is also not possible. For such cases, it is better to add it using JOSM.


# Mapping turn restrictions with JOSM

In order to be able to map traffic data easily, there are some plugins that JOSM needs to be configured with:

  - **Plugins to be downloaded**:
      - [Mapillary plugin for JOSM](http://blog.mapillary.com/update/2015/06/25/josm-mapillary.html): This plugin allows the user to view mapillary images in JOSM.
      - [Turn restrictions plugin for JOSM](http://wiki.openstreetmap.org/wiki/JOSM/Plugins/Turnrestrictions): This plugin allows to add turn restrictions to the selected roads with ease.

  ![mapi_plugins](https://cloud.githubusercontent.com/assets/1933377/11438854/cf4768fa-951d-11e5-819a-737d2e03342c.gif)
  
  - **Map-paint styles to be added**:
      - traffic_signs: It displays all the existing traffic signs that have been already mapped on OSM.

  ![mapi_paint](https://cloud.githubusercontent.com/assets/1933377/11442184/3493f780-9539-11e5-985a-ac6a9095dcee.gif)

## Guide to use the mapillary and turn restriction plugins
  
  **Using the Mapillary plugin** 
  
  - The Mapillary imagery can be added by clicking on `imagery -> Mapillary` in JOSM. This will add the mapillary layer 
      over the dataset layer.
  - The explanation for how the plugin works can be found [here](http://blog.mapillary.com/update/2015/06/25/josm-mapillary.html).
 
    **Note**: Every time a new data layer is added, you need to delete the existing **Mapillary layer** and add a new one

**Using the turn restriction plugin**
  - The explanation for how the turn restriction plugin works
      can be found [here](http://overpass-turbo.eu/s/gTO).


## Start mapping Turn Restrictions

- This **[Over-pass query](http://overpass-turbo.eu/s/grv)** can be used to get the current count of turn-restrictions present in a city that one is going to work on. This will help us in determining the current state of restrictions and further help in calculating the number of restrictions added by the team.

**Note:** Change the city name in the above query

- Use the **[navigation data coverage on OSM](http://mapbox.github.io/osm-navigation-map/#9.56/37.8188/-122.5575) map** to spot the Mapillary signage detections.
- Turn on the `Turn Restrictions`, `Oneways` and `Mapillary Street Photos` layers in the above map
- Click on the turn-restriction traffic symbols detected by Mapillary (which are denoted by green dots on the map) for it to open in JOSM.

  ![navigation](https://cloud.githubusercontent.com/assets/4470913/15466843/26bd5588-20f9-11e6-9eaa-0126e5c83c39.gif)

- In the Mapillary layer in JOSM, detected traffic signs are represented by a tiny `red triangle` next to the green arrow. Please note that this layer might not be up-to-date.

  ![screen shot 2015-11-27 at 1 41 55 pm](https://cloud.githubusercontent.com/assets/4470913/11436699/1fa70b72-950d-11e5-8e05-9e09013c1f64.png)

- Probe the previous and next images as well as the satellite imagery data to get a clear idea of the surroundings and then compare them with the existing Mapillary image to find the exact location of the `traffic-sign`.

  ![turn_res](https://cloud.githubusercontent.com/assets/1933377/11443497/a109430c-9543-11e5-8ef9-6907269d6145.gif)

- Be cautious while adding an `U-turn` via a way in OSM, here is how you add it:
  - Select the participating ways
  - Go to `Presets -> Relations -> Turn Restrictions`
  - Select `no_u_turn` in the `Restriction` field from the drop-down and click on `New Relation`
  - In the `Members` section add the respective roles for all the ways enlisted


  ![u-turn](https://cloud.githubusercontent.com/assets/4470913/15538899/ae22ff9c-229c-11e6-8d82-08b9e18c5540.gif)


 **Note**
  - To get a better idea about the area/road and to see the clear image, always inspect multiple consecutive images.
  - With the help of the plugins, look for **traffic restrictions icons** at junctions which are already present on the road/area.
  - We should avoid adding `turn restriction` to roads that are leading to one-ways going in the opposite direction, like the example below. It will only result in redundant data:
  
   ![screen_shot_2015-11-30_at_11_36_26_pm](https://cloud.githubusercontent.com/assets/4470913/11480317/deeac0c6-97bc-11e5-8d0a-852e3ae2f69f.png)
  _Here we should avoid adding `turn-restriction` as it will result in redundant data_
   ![screen shot 2016-05-24 at 6 37 06 pm](https://cloud.githubusercontent.com/assets/4470913/15538956/1a068350-229d-11e6-9931-56770c643131.png)
  _This situation is a clear indication of a redundant restriction_
  - Add a conditional restrictions when specific conditions are written on the turn-restriction sign-board.
     - On certain times of the day. eg. Restriction during peak hours 7AM-10AM
     - On a certain day of the year. eg. Restriction on baseball game days only

## Adding Conditional turn restrictions

**Special cases**
* [Conditional restrictions](http://wiki.openstreetmap.org/wiki/Conditional_restrictions) during peak hours are common in SF. Tag them as `restriction:conditional=no_left_turn @ (Mo-Sa 07:00-09:00,16:00-18:00)`<br>![](https://cloud.githubusercontent.com/assets/4470913/14850426/9d4643f8-0c96-11e6-8c0c-dc94887e1613.png)
* Conditional restriction during baseball games. Ignore<br>
<img width="205" alt="screenshot 2016-04-27 16 51 33" src="https://cloud.githubusercontent.com/assets/126868/14850687/6208c57a-0c98-11e6-8535-2d434b9bf8fe.png">

* In the case below, we are leaning towards adding this as a regular `restriction` since it applies for all regular personal vehicles.

  ![screenshot 2016-05-02 12 01 18](https://cloud.githubusercontent.com/assets/12103383/14948422/b9f1838a-105d-11e6-9604-2781de0d6d96.png)

* If you come across the below instance where the restriction is applicable only on `School Days`. Per discussion we will be adding the restriction for `Monday - Friday`

  ![screen shot 2016-05-06 at 2 57 43 pm](https://cloud.githubusercontent.com/assets/1933377/15074787/7c6594d4-13be-11e6-9c01-1d277070960e.png)

## QA for turn restrictions

Check out **[QA for turn restrictions page](https://gist.github.com/abhisheksaikia/6e12973daa5be78da3ef9ba6d21b8562)** to understand special cases of turn restrictions you may come across in different countries.
 

**Reference**

- OSM tags for routing http://wiki.openstreetmap.org/wiki/OSM_tags_for_routing
- Turn restrictions http://wiki.openstreetmap.org/wiki/Relation:restriction
- Access restrictions http://wiki.openstreetmap.org/wiki/Key:access
- Conditional restrictions http://wiki.openstreetmap.org/wiki/Conditional_restrictions

**Spanish version [here](https://github.com/mapbox/mapping/wiki/Gu%C3%ADa-de-mapeo-para-a%C3%B1adir-restricciones-de-giro-utilizando-mapillary)!**