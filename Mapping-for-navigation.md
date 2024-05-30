---
title: Introduction
---

The most basic use of a map is to find out where one is located. After that, one usually wants to use the map to find the best route to another location. On a [digital map](https://en.wikipedia.org/wiki/Digital_mapping), this is usually provided with [turn by turn navigation](https://en.wikipedia.org/wiki/Turn-by-turn_navigation) using a [navigation device](https://en.wikipedia.org/wiki/GPS_navigation_device).

![navigation_optimized](https://cloud.githubusercontent.com/assets/13744156/18119269/76493c6c-6f77-11e6-8c18-a1daf7845f0b.gif)
_Let the computer find the best route for you!_

## Components of map navigation

A navigations system has user facing components that interact with the user and back end components that computes the best route based on the user input and available data. In this guide we will focus on the back end components that rely on map data.

**User facing components**
- User interface controls for setting the the origin and destination
- Map display that visually represents the route to take
- Turn by turn instructions that accurately describe the navigation maneuvers at the appropriate time
- Route status that includes current progress and the estimated time of arrival (ETA) at the destination

**Back end components**
- A navigation profile that describes the mode of transport to use for the routing algorithm (eg. truck, cycle or foot) 
- A route finder that finds the best possible route between the origin and destination for the selected navigation profile
- A guidance system that converts the route into instructions for turn by turn navigation

### Navigation profile

The navigation profile accurately describes the preferred types of roads to take based on the mode of transport used. A walking profile will have a fairly constant walking speed on any type of road, while a car profile will have avery high traveling speed on a motorway and will be much slower on a residential road. This has a large influence on the route finder.

![screenshot_20160831-124644](https://cloud.githubusercontent.com/assets/8401827/18120537/b392baac-6f7d-11e6-9e36-480b3145c429.png)

*Different routing profiles: cars, walking, bicycle.*

### Routing

[Routing](http://wiki.openstreetmap.org/wiki/Routing) is the process of selecting the best path in a network interconnected of roads on the map. Every road segment on the map has a traveling speed calculated based on various road factors, and the fastest and safest route is selected from all possible combinations.

![](https://farm4.staticflickr.com/3814/12241013316_df99a4ff83_o.png)<br>
_Finding the route between two points involves complex calculations on a [routing graph](https://www.mapbox.com/blog/smart-directions-with-osrm-graph-model/)_

The calculation of an accurate route depends on a variety of factors which are taken into account by the routing algorithm:

* Personal factors: fastest route, most scenic route, quietest route, shortest route, facilities needed, toll rates
* Vehicle factors: mode of transport, physical category of vehicle, optimum traveling speed, riding surface requirements, fueling requirements
* Route factors (static): classification of road, access restrictions, speed limits, turn restrictions, oneway rules, number of lanes
* Traffic factors (dynamic): traffic conditions, traffic signal cycle duration, weather conditions
* Riding surface factors: surface material, smoothness, barriers, speed breakers, road width, lane width, age

### Guidance

![](https://cloud.githubusercontent.com/assets/12932279/16989362/402b3f44-4e94-11e6-8e8a-a60cf0b08705.png)
_A route is converted into a series of easy to follow instructions for the user_

Route guidance is used to lead a person through the determined path. Once the routing algorithm determines the best path, that route is converted into a set of human-readable instructions known as guidance. The guidance represents the street names, the turn lanes marked on the roads, exit numbers, and destinations shown on sign boards. Accurate and relevant guidance can greatly enhance the user experience of using the map for navigation.

## Navigating the future

Providing accurate navigation using maps is dependent on having detailed and updated data about the world. The world is transforming every second and the next generation of navigation will need to have the latest information about the world that will come from various sources.

### Telemetry

<img width="798" alt="screenshot 2016-09-15 21 27 43" src="https://cloud.githubusercontent.com/assets/126868/18557117/46f4f328-7b8b-11e6-856d-c545e21c49ef.png">
_Telemetry traces of Strava users from [Strava Globalheatmap](http://labs.strava.com/heatmap/#14/-74.02871/40.70159/blue/both)_

Telemetry is the remote collection of data which can be physical, environmental or biological. Most internet and GPS enabled phones collect location and other environmental data and reports it to a central service that can aggregate the data to determine traffic conditions on a road. 


### Forward facing cameras & Street-view

![untitled2](https://cloud.githubusercontent.com/assets/126868/18557457/a667474c-7b8c-11e6-844b-e308c650a8b1.gif)
_Crowdsourced streetview photographs from [narrow alleys in India using Mapillary](https://www.mapillary.com/app/?lat=23.018631999999997&lng=72.595325&z=17&pKey=4tjlrGmABA2sxmLLmAIq9Q&focus=photo)_

Street view images from dashcams, mounted cameras in vehicles using apps gives highly detailed 360° view of streets. This can help detect traffic signage, access restrictions, traffic signals, road markings to help add and confirm ground features into a map. Opensource street view photos include [Mapillary](https://www.mapillary.com/) and [OpenStreetView](http://openstreetview.com/).

### Live Aerial & Drone Imagery

<img width="676" alt="screenshot 2016-09-15 21 34 33" src="https://cloud.githubusercontent.com/assets/126868/18557357/364ae05e-7b8c-11e6-81b4-dc9ff629c7a5.png"><br>
_High resolution imagery captured from [UAVs in Srilanka](https://blog.mapbox.com/sri-lanka-uav-survey-for-disaster-preparedness-c6ce3056fcb3)_

[Aerial imagery](https://en.wikipedia.org/wiki/Aerial_photography) using drones can capture the changing surface of the earth at a much higher resolution and lower cost compared to traditional satellite imagery that is expensive to acquire and are updated less frequently.

### Machine learning and image recognition

![untitled2](https://cloud.githubusercontent.com/assets/126868/18557642/4fba4e8e-7b8d-11e6-85fb-c30092aac39b.gif)<br>
_Automatic image segmentation by [Mapillary](http://blog.mapillary.com/update/2016/05/19/austria.html)_

Advances in [machine learning](https://en.wikipedia.org/wiki/Machine_learning) opens up opportunities to automate manual tasks like [digitization of roads from satellite](http://stateofthemap.us/2016/skynet/) imagery and can accelerate the creation and maintenance of map data.

---
title: Modeling Roads for Map Navigation
---

A navigation map is influenced by several road characteristics, such as the turn restrictions, improper way of road tracing and road classification. The most important ones among those are:

### Road geometry
Roads are the main features that are used for rendering a route in all navigational applications. Correct road mapping leads not only to the well-looking map but also to better  navigation experience. With the change in the shape of the traced road, the distance covered will be altered which affects the route. The common approach for road mapping is to trace roads following the center-line from satellite imagery.

![road_with_two_lanes](https://cloud.githubusercontent.com/assets/369696/13230189/1bc4b308-d9ad-11e5-88b7-f85fcd290926.png)

*Roads on satellite imagery*

### Road connectivity / topology:
If you want to travel from point A to point E as shown in the below image, you can either travel from `A to B, B to C and then C to E` or `A to B, B to D and then D to E`.

![screen shot 2016-08-30 at 6 51 58 pm](https://cloud.githubusercontent.com/assets/8401827/18090553/e4e4eabc-6ee2-11e6-9908-8c9064c833af.png)

But, if you have a restriction to enter D from A, the only possible route will be `A to B, B to C and then C to E`. This is where connectivity plays a major role in deciding the final route.

### Road attributes / properties:
If `A to C` is a primary road which is crossing through a service road `B to D` and you want to travel from `A to E`, the navigation map comes up with the route traveling from `A to B, B to C and then C to E` and completely avoids `A to B, B to D and then D to E` because the travel on Primary road is much efficient than a narrow service road. This is how the attributes / properties with which the road is assigned with plays a crucial role in deciding the final route.
 
![screen shot 2016-08-30 at 8 30 14 pm](https://cloud.githubusercontent.com/assets/8401827/18094299/9d9f5454-6ef0-11e6-85de-4f74a43d5657.png)

## OpenStreetMap data model:

The OpenStreetMap data model consists of nodes, ways, relations, and tags. A detailed description of the data model can be found in the [The OpenStreetMap Data Model](https://github.com/mapbox/mapping/wiki/The%20OpenStreetMap%20Data%20Model) guide.

Navigation data is similarly a combination of nodes, ways, relations, and tags. Some of the examples are illustrated below:

### Examples

* Nodes: 
 - Exit numbers: 

![screen shot 2016-08-30 at 5 20 44 pm](https://cloud.githubusercontent.com/assets/13744156/18088263/517c2cf0-6ed7-11e6-8485-2d2761c42e84.png)

* Ways: 
  - Highway=* 

![screen shot 2016-08-30 at 6 17 55 pm](https://cloud.githubusercontent.com/assets/13744156/18089616/6d060d0e-6ede-11e6-829d-47fc464a53a1.png)

*An way tagged with highway=secondary tag*

* Relations:
 - Turn restrictions are a combination of nodes, ways, tags, and relations. It consists of `from way` `via node` and `to way`, tied together by a `restriction=*` relation.
 

![tr_relation](https://cloud.githubusercontent.com/assets/13744156/18089141/0c296c9e-6edc-11e6-916f-716e41c9f685.gif)

* Tags: All the navigation features are differentiated and defined based on how they are tagged. Tags can be on any element: on nodes, ways, and relations.

Examples are: `destination=*`, `ref=*`, `turn:lanes=*`, `restriction=*`, etc.

## Tracing roads

Before tracing, we need to inspect the start and endpoints of the road segment. We need to identify the road direction, general numbers of lanes and the places where there are extra lanes. Based on this we choose our strategy for tracing.

We are not able to draw a road on its center line,  especially if roads join/fork or the number of lanes change. Imagine two roads which join: how would you draw the OSM-way around the point where the roads join?

  ![center_line](https://wiki.openstreetmap.org/w/images/4/47/Lane_Placement_2.png)

  _Center line tracing_

  ![main_direction](https://wiki.openstreetmap.org/w/images/e/e4/Lane_Placement_3.png)

  _Tracing based on road direction_
  
### Tracing roads with more than two lanes

There are two cases:
- Dual carriageway roads

  ![dual_carriageway_road](https://cloud.githubusercontent.com/assets/369696/13230427/fe21579c-d9ad-11e5-86ba-38107d469c54.png)

These are bidirectional roads which have a physical separation between the lanes in both the directions. Both the ways will be counted for lanes and will be tagged with `lanes=*`. Dual carriageways are always `oneway` roads.

![motorway](https://cloud.githubusercontent.com/assets/369696/13231932/5b417e00-d9b5-11e5-854e-dbed2d209d7c.png)
*Placement of nodes of the lines in each direction, opposite to each other*

- Roads which carry traffic in both directions (Bidirectional roads)

  ![bidirectional_road](https://cloud.githubusercontent.com/assets/369696/13230341/9f9db6c0-d9ad-11e5-9f5d-53dd80b40f67.png)
*Road carrying traffic in both directions*

---
title: Road Features Mapping Guide
---

*Detailed guide mapping features for navigation on the OpenStreetMap project. Before you start, please read the guide on [Mapping with OpenStreetMap](https://www.mapbox.com/mapping/)*

[Query OpenStreetMap for Navigation Data via Overpass](http://overpass-turbo.eu/s/iyB)

## Routing features

These are features that help the routing engine find the safest and fastest route between two points.


### 1. Functional Road Class

* `highway=*`
* [OSM Wiki](http://wiki.openstreetmap.org/wiki/Key:highway)

Roads are categorized  according to its order of importance. They are tagged with the `highway=*`. The general order of importance for way types are:

``` xml
highway= motorway > trunk > primary > secondary > ... > living streets > ... > footway
```
![screen shot 2016-08-29 at 1 50 04 pm](https://cloud.githubusercontent.com/assets/13744156/18045336/ff8f31ea-6def-11e6-8692-bb4e082b94b8.png)

*`highway=primary` in San Francisco*

The value of the key helps show the importance of the highway within the road network as a whole. The importance ranges from the most important `motorway` to the least important `service`. The routing engine takes into account this importance of classification when determining optimum routes.

Road classification may varies from country to country. The country specific use cases can be found in detail on separate wiki pages. For example, when mapping roads in India, the local community refer to the [India road tagging wiki](http://wiki.openstreetmap.org/wiki/India:Tags/Highway).

Examples:

* [US roads classification](http://wiki.openstreetmap.org/wiki/United_States_Road_Classification)
* [UK roads classification/numbering](https://en.wikipedia.org/wiki/Great_Britain_road_numbering_scheme)

For an example of an area with a good concentration of different classes of roads on OpenStreetMap, look at [San Francisco](https://www.openstreetmap.org/#map=14/37.7788/-122.4375) area. This [osm query](http://overpass-turbo.eu/s/i4y) can be used to extract and gather numbers of all the highways present in a given bounding box on OpenStreetMap.

[Department of Transportation](https://www.fhwa.dot.gov/about/webstate.cfm) websites and [wikipedia](https://en.wikipedia.org/wiki/United_States_Numbered_Highways) are some of the primary sources for highway information.

### 2. Oneways

* `oneway=yes`
* [OSM Wiki](http://wiki.openstreetmap.org/wiki/Key:oneway)

Oneways generally refer to road segments which allow traffic in only one direction. There are also streets which have oneway characteristics for only on certain times of the day to regulate traffic.

![screen shot 2016-08-29 at 5 47 47 pm](https://cloud.githubusercontent.com/assets/13744156/18051463/5fdc162c-6e12-11e6-8984-c48da11bf73f.png)

*`oneway=yes` shown in Mapillary*

The best source of mapping oneways are again street level photos.

[San Francisco](https://www.openstreetmap.org/#map=12/37.7574/-122.4845) is one area which has been well mapped for oneways in OpenStreetMap. This [overpass query](http://overpass-turbo.eu/s/i50) can be used to extract oneways from OpenStreetMap data.

### 3. Turn-Restrictions

* `type=restriction`
* [OSM Wiki](http://wiki.openstreetmap.org/wiki/Relation:restriction)
* [Mapping guide](../adding-turn-restrictions/)

`type=restriction` is added to a relation in OpenStreetMap which is used to describe turn restrictions at junctions. The relation has a set of tags that describes the type of restriction, for example. `no_left_turn`, `no_right_turn`, `no_u_turn`, etc. These are traffic signs at junctions and this information must be present on the map to find the best route by the routing engine while planning a route.

![screen shot 2016-03-08 at 8 05 36 pm](https://cloud.githubusercontent.com/assets/8401827/13604633/ad8bff4a-e569-11e5-9198-3ac9c88e5619.png)

*Turn restriction denoting `no left turn` along with conditions: opening and closing times*

The main resource for turn restriction data is [street view level images](https://medium.com/mapbox/how-the-car-free-policy-impacted-market-street-traffic-781571412c0), local mapping drives, [DOT websites](http://www1.toronto.ca/wps/portal/contentonly?vgnextoid=83f6e69ae554e410VgnVCM10000071d60f89RCRD)

![turn_restriction](https://cloud.githubusercontent.com/assets/13744156/18047415/7d9254c8-6dfa-11e6-94e6-9d85b58627c1.jpg)
*turn restriction which denotes `no right turn` at the junction*

[San Francisco](https://www.openstreetmap.org/#map=13/37.7696/-122.4891) in OpenStreetMap has an excellent coverage of turn by turn restrictions at junctions. This [overpass query](http://overpass-turbo.eu/s/i4G) can be used to extract current turn restriction in a bounding box.

### 4. Speed limits

* `maxspeed=60` or `maxpseed=40 mph`
* [OSM Wiki](http://wiki.openstreetmap.org/wiki/Key:maxspeed)

The `maxspeed=*` tag defines the maximum legal speed limit for general traffic on a particular road, railway or waterway. The max speed values will be interpreted as kilometers per hour by default. The `maxspeed=*` is an important part of routing as it is used in determining the shortest time taken by a specific route to reach a destination. In the case of two routes, the one with the shortest time (higher maxspeed) and shortest distance will be considered as the optimum route.


![maxspeed](https://cloud.githubusercontent.com/assets/13744156/18046639/6602224c-6df6-11e6-8884-18a58bf4835a.jpg)

*Maxspeed sign shown in Mapillary*

The main data sources for detecting maxspeed signs are: [street view photos](https://www.mapbox.com/blog/mapillary-mapping/), [wikipedia](https://en.wikipedia.org/wiki/Speed_limits_in_Canada), [DOT documents](http://www.qld.gov.au/transport/safety/rules/speed-limits/index.html).

The `maxspeed=*` data on OpenStreetMap (for example, in [London](https://www.openstreetmap.org/#map=14/51.5059/-0.1061)) in an area can be extracted by this [overpass query](http://overpass-turbo.eu/s/i4z).


### 5. Access-Restrictions

* `access=*`
* [OSM Wiki](http://wiki.openstreetmap.org/wiki/Key:access)

Apart from turn restrictions, there are access restrictions for different parts of highways. Some of these tags are `access=no`, `access=private` etc which will end up altering the route to be taken during the journey. For more information on the various kinds of `access=*` tags take a look at [Key:access](http://wiki.openstreetmap.org/wiki/Key:access) and [Conditional restrictions](http://wiki.openstreetmap.org/wiki/Conditional_restrictions) and [access restrictions](http://wiki.openstreetmap.org/wiki/OpenStreetMap_tags_for_routing/Access-Restrictions)

![749px-mutcd_r5-7](https://cloud.githubusercontent.com/assets/13744156/18048743/b688e696-6e01-11e6-80ae-e65ce6743830.png)

*An `access=no` for non-motorized traffic, ends up altering the route for bicycle profiles, source: US MUTDC*

All the `access=private` tags on OpenStreetMap ways, which will not allow that segment of the way to be used in a route can be extracted from this [overpass query](http://overpass-turbo.eu/s/i4J). An example of well-mapped access restrictions in OpenStreetMap can be found in [London](https://www.openstreetmap.org/#map=13/51.5061/-0.1366).

The sources for mapping access restrictions in OpenStreetMap are: [street view photos](http://blog.mapillary.com/update/2016/05/24/use-mapillary-editing-OpenStreetMap.html), local mapping drives.

### 6. Traffic signals

Traffic signals such as: `highway=traffic_signals`, `highway=stop` or `barrier=toll_booth` as well as `traffic_calming=*` are considered during routing. The `type=restriction` more commonly referred to as **turn restrictions** are traffic signage which prohibits certain turns in intersections are also a crucial part of a great `routing` engine. 

More details on mapping `traffic signals` for cars and pedestrians can be found in the [OpenStreetMap wiki](http://wiki.openstreetmap.org/wiki/Tag:highway%3Dtraffic_signals). 

Street view photos from Mapillary, local mapping drives using [OpenStreetMap tracker](http://wiki.openstreetmap.org/wiki/OpenStreetMapTracker_(Android)) can be used as sources to map traffic signals in OpenStreetMap.

![800px-led_traffic_lights](https://cloud.githubusercontent.com/assets/13744156/18049581/cc237796-6e06-11e6-8d51-b8d446b2c3dc.jpg)

*Traffic signal in a junction*


## Guidance features

## 1. Exit & destination signs

**What are exit numbers?**
   * An exit number is a number assigned to a road junction, usually an exit from a freeway. It is usually marked on the same sign as the destinations of the exit, as well as a sign in the gore.
   
  ![](https://slack-imgs.com/?c=1&url=https%3A%2F%2Fcloud.githubusercontent.com%2Fassets%2F17470597%2F15181512%2F4ff5546c-17a5-11e6-83ff-bea9cfa20493.jpg)
   
**Different tags for exit numbers:**
* `ref=*` is used when the exit has a specific number assigned to it.
* `noref=yes` is used when the exit doesn't have any official number assigned to it.

**What are destination tags?**

* Destination tags describe the content of signposts or ground writing indicating the names of the locations that a certain exit from the freeway or a highway is heading to. 
* The key `destination=*` describes where a certain exit leads to. Thus navigation systems can refer to road signs that the driver actually sees.

![24-wa_i-5_n_exit_164a__1_](https://cloud.githubusercontent.com/assets/17887418/15180428/2f96a4c4-179f-11e6-88ee-4b4e8857c441.jpg)

#### Different tags for destinations:
* `destination` tag refers to the place that the way exiting from the freeway leads to.
* `destination:ref` is the reference of the roads directly ahead. 
* `destination:ref:to` is to specify the reference of a major highway ahead.
* `destination:street` refers to the main street the way exiting from the freeway leads to. 

An example of a place with good exit/destination coverage in OpenStreetMap is [Ottawa, Canada](http://www.openstreetmap.org/#map=11/45.4283/-75.8331). These overpass queries for [destination](http://overpass-turbo.eu/s/i61) and [exit numbers](http://overpass-turbo.eu/s/i78) can be used to extract exit/destination data from OpenStreetMap.

The [detailed guide](../adding-exit-and-destination-signs/) on adding exit and destination numbers can be followed for adding exit/destinations. This guide is specifically focused on North America (US/Canada) for now.

### 2. Turn Lanes

As discussed in `Modeling Roads for navigation` page, there are two types of roads: unidirectional and bidirectional. `lanes=*` tag is used to count the number of lanes in both these type of roads.

To set number of [lanes](http://wiki.openstreetmap.org/wiki/Key:lanes) for roads which carry traffic in both directions use [`:backward` and `:forward` suffixes](http://wiki.openstreetmap.org/wiki/Forward_%26_backward,_left_%26_right#Forward_and_backward)

`Forward` means the direction in which the way is drawn in OpenStreetMap, while `backward` means the opposite direction.

``` xml
Example:
  highway=tertiary
  lanes=5
  lanes:forward=3   
  lanes:backward=2
```

In the image below, the number of lanes is two - `lanes=2`. Orange line is the center line of bidirectional way which is the main way direction. When the extra lane starts in a bidirectional way, that segment is tagged as `lanes=3`+`lanes:forward=2`+`lanes:backward=1`. Optionally, we specify [placement](https://wiki.openstreetmap.org/wiki/Proposed_features/placement) of the lanes relative to the way.

 ![residential_road_2](https://cloud.githubusercontent.com/assets/369696/13228435/ae570094-d9a4-11e5-9f3c-4737112a7932.png)

The below image have two tagging variants:
  1. `lanes=2` - 1 lane for each direction, or
  2. `lanes=3` - denote middle lane for left turn as (:point_left: _this is [discussed](http://wiki.openstreetmap.org/wiki/Proposed_features/Suffix_both_ways)_)

  ```
highway=residential
lanes=3
lanes:forward=1
lanes:backward=1
lanes:both_ways=1
turn:lanes:both_ways=left
  ```
  ![residential_road_3](https://cloud.githubusercontent.com/assets/369696/13229045/ab01d6f0-d9a7-11e5-8d8a-1fe5518c84a5.png)

 IN case the number of lanes is even but numbers of lanes for each direction not equal. :point_down:

  ![trunk_link](https://cloud.githubusercontent.com/assets/369696/13229897/b09a811c-d9ab-11e5-935e-25906c94585b.png)

[Turn lanes](http://wiki.openstreetmap.org/wiki/Key:turn#Turning_indications_per_lane) have an influence on the path finding and are one of the most vital components for proper guidance. Choosing the correct turn lane can have a big influence in navigation. Oftentimes, they only help to illustrate a turn better but other times, they are vitally important. In guidance, the aim is to provide a set of instructions, like keep right or keep left by describing the optimum route found by the routing algorithm to a driver.

![screen shot 2016-03-08 at 7 51 36 pm](https://cloud.githubusercontent.com/assets/8401827/13604319/236e84dc-e568-11e5-850a-cf398719db11.png)

*How a driver views turn lanes from the car. For a single direction way, it will be tagged `turn:lanes=left|left;through` while for a bidirectional way it will be tagged `turn:lanes:forward/turn:lanes:backward=left|left|through` depending upon OpenStreetMap way direction*

There are three turn lanes tags in OpenStreetMap:

``` xml
turn:lanes=*
turn:lanes:forward=*
turn:lanes:backward=*
```

Turn lanes can be mapped from high-resolution satellite imagery sources and street level photos. An example of the high density turn lane area in OpenStreetMap is [Los Angeles](https://www.openstreetmap.org/#map=11/33.9883/-118.3303). This [overpass query](http://overpass-turbo.eu/s/ipk) can be used to extract turn lanes data from OpenStreetMap

[Mapping guide for mapping turn lanes](../adding-turn-lanes/): This is a detailed mapping guide for adding turn lanes in general with specific focus on the US. It will be updated as more and more countries are mapped for lane information in OpenStreetMap.


--

The other important attributes in besides `turn:lanes` and `exit/destination` data required to provide the better guidance using OpenStreetMap data are:
``` xml
lanes=*
name=*
ref=*
relation:route
```

Information for [lanes](http://wiki.openstreetmap.org/wiki/Key:lanes), [highway names](http://wiki.openstreetmap.org/wiki/Highways), [highway ref](http://wiki.openstreetmap.org/wiki/Key:ref) and [relation:route](http://wiki.openstreetmap.org/wiki/Relation:route) can be found in their respective OpenStreetMap  wikis.

---
title: Explicit Turn Restrictions
permalink: /adding-turn-restrictions/
layout: post
---

## Turn restrictions
When navigating a street network, it is important to know which maneuver you are permitted to make. Turn restrictions are communicated through road signage and are placed to regulate traffic flow at intersections by restricting certain maneuver. When mapped in OpenStreetMap data, these restrictions have a dramatic impact on an OpenStreetMap based routing experience.

Example, the routing improvement when a missing Not Left Turn restriction (left), is added to the map (right):

![Impact of mapped turn restriction on routing experience.]({{site.baseurl}}/images/explicit-turn-restrictions/turn_restriction_example.png)

## Common turn restrictions found in the US

Turn restrictions come in many forms and combinations, and can vary from country to country. To start things off, this guide focuses on mapping turn restrictions in the United States.

Contrary to the name, turn restrictions are not limited to turns you are not allowed make. They can also be used to communicate the single maneuver you are allowed to make. We can categorize these two restriction types as mandatory (ex. you can only go straight) and prohibitory (ex. you cannot go straight).

In the US you will largely find prohibitory turn restriction signage and sometimes mandatory signs. Most often you will see one of these six signs:

| Sign | Meaning |
|---|---|
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-right.png) | No right turn |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-left-turn.png) | No left turn |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-straight-on.png) | No straight on |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-turns.png) | No turns |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-u-turn.png) | No U turn |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-U-nor-left.png) | No U turn nor left turn |

In this guide we’ll focus on how to map the six most common US turn restrictions described above, then move into the mapping of conditional turn restrictions and a couple less non-standard turn restrictions you may see.

## Mapping an explicit turn restriction in the iD editor

#### Restriction as relation

**Every turn restriction is a relation made of ways and node**.

A turn restriction is a type of relation which should have a minimum of three members: `from`,  `via`  and `to`.

-   The **`from`** member is the **way** which represents driver’s is initial location.
-   The **`to`** member is the **way** which represents driver’s possible end location.
-   To drive from the **`from`** way to the **`to`** way a driver would pass through the **`via`** member, which can be either a **way** or **node** based on current road geometry.(Note: It is possible to have more than one via member in a turn restriction, but this doc will not detail these particular cases.)

For a turn restriction such as No Left Turn and No Right Turn the via member is typically a `node`. For No U Turn the via member can be both `way` and `node`.

---- | ----
<images width="300" alt="image" src="{{site.baseurl}}/images/explicit-turn-restrictions/no-left-members.png"> | <images width="300" alt="image" height="345" src="{{site.baseurl}}/images/explicit-turn-restrictions/no-right-turn-members.png">
Members of No Left Turn Relation | Members of No Right Turn Relation
<images width="350" alt="image" src="{{site.baseurl}}/images/explicit-turn-restrictions/no-u-way-members.png"> | <images width="350" height="400" alt="image" src="{{site.baseurl}}/images/explicit-turn-restrictions/no-u-node-members.png">
Members of No U Turn (via way) Relation | Members of No U Turn (via node) Relation

Once you have identified the location of an un-mapped turn restriction you are ready to create a turn restriction relation.

### Regular turn restrictions

#### No Left Turn / No Right Turn

![No Left Turn]({{site.baseurl}}/images/explicit-turn-restrictions/no-left-turn.png) 

![No Right Turn]({{site.baseurl}}/images/explicit-turn-restrictions/no-right.png)

*Note: Follow the same instructions listed below for both right and left turn restrictions, Make sure to match the direction of the mapping to the direction of the signage.*


1.  Check the **`to`** way to ensure that it is not a oneway.
    -   If a oneway exists which prohibits travel down the road in the way the turn restriction sign prohibits, mapping turn restriction is **not necessary**.
2.  Select the **`via`** node in the map view panel to activate the **Turn Restrictions editor** on the side bar.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/Left-2.gif)

3.  Select the **`from`** way in the **Turn Restrictions editor**.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/Left-3.gif)

4.  Select the arrow pointing left for the road where the restriction exists.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/Left-4.gif)

5.  Check that your relation has been added by scrolling down to **All relations** and clicking on  **`No Left Turn`**. There should be three members.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/Left-5.gif)

6.  If all looks good click **Save** to upload your turn restriction relation.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/SAVE.png)

    *Note: do not close your iD tab until the data has been fully uploaded to OSM. Wait until the "Uploading changes to OpenStreetMap..." window disappears.*

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/upload-changes.png)

#### No Straight On

![]({{site.baseurl}}/images/explicit-turn-restrictions/no-straight-on.png)

1. Check the **`to`** way to ensure that it is not a oneway.
    -   If a oneway exists which prohibits travel down the road in the way the turn restriction sign prohibits, mapping turn restriction is **not necessary**.
2.  Select the **`via`** node in the map view panel to activate the **Turn Restrictions editor** on the side bar.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/No-straight-on-1.gif)

3.  Select the **`from`** way in the **Turn Restrictions editor**.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/No-straight-on-2.gif)

4.  Select the straight on arrow.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/StraightOn-3.gif)

5.  Check that your relation has been added by scrolling down to **All relations**, clicking on **`No Straight On`** and inspecting the relation members.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/StraightOn-4.gif)

6.  If all looks good click **Save** to upload your turn restriction relation.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/SAVE.png)

    *Note: do not close your iD tab until the data has been fully uploaded to OSM. Wait until the "Uploading changes to OpenStreetMap..." window disappears.*

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/upload-changes.png)

#### No Turns / Only Straight On

![]({{site.baseurl}}/images/explicit-turn-restrictions/no-turns.png)


1. **No Turns** means **Only Straight On** restriction.
2. Check the **`to`** way to ensure that it is not a oneway.
    -   If a oneway exists which prohibits travel down the road in the way the turn restriction sign prohibits, mapping turn restriction is **not necessary**.
3.  Select the **`via`** node in the map view panel to activate the Turn Restrictions editor on the side bar.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/Only-straight-on-1.gif)

4.  Select the from way in the **Turn Restrictions** editor.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/Only-straight-on-2.gif)

5.  Select the straight on arrow.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/Only-straight-on-3.gif)

6.  Select the straight on arrow again to change `no_straight_on` to `only_straight_on` relation. 

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/StraightOnOnly-4.gif)

7.  Check that your relation has been added by scrolling down to **All relations**, clicking on `Only Straight On` and inspecting the relation members.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/StraightOnOnly-5.gif)

8.  If all looks good click **Save** to upload your turn restriction relation.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/SAVE.png)

    *Note: do not close your iD tab until the data has been fully uploaded to OpenStreetMap. Wait until the "Uploading changes to OpenStreetMap..." window disappears.*

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/upload-changes.png)


#### No U Turn

---- | ----
![Classic No U Turn signage]({{site.baseurl}}/images/explicit-turn-restrictions/no-u-turn.png)  ![Alternate No U Turn signage]({{site.baseurl}}/images/explicit-turn-restrictions/Alt-No-U-Turn.png)  ![Alternate No U Turn signage]({{site.baseurl}}/images/explicit-turn-restrictions/alt-u-turn-2.png) | ![new u turn]({{site.baseurl}}/images/explicit-turn-restrictions/no-u-turn-left.png)

Inspect the existing road geometry, if it is a [dual carriageway](https://en.wikipedia.org/wiki/Bidirectional_traffic), Follow below steps to add `no_u_turn` restriction where **`via`** will be **`way`**.

1.  Select the node which connects the **`to`** way and **`via`** way to activate **Turn Restrictions editor** on the side bar.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/UTurn-1.gif)

2.  Select the **`from`** way in the **Turn Restrictions editor**.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/UTurn-2.gif)

3.  Select the **`to`** way in the **Turn Restrictions editor**.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/UTurn-3.gif)

4.  Check that your relation has been added by selecting the **`from`** way, scrolling down to **All relations**, and clicking on `No U Turn`.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/UTurn-4.gif)

5.  If all looks good click **Save** to upload your turn restriction relation.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/SAVE.png)

    *Note: do not close your iD tab until the data has been fully uploaded to OSM. Wait until the "Uploading changes to OpenStreetMap..." window disappears.*

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/upload-changes.png)

Inspect the existing road geometry, if it is a [bidirectional way](https://en.wikipedia.org/wiki/Dual_carriageway), Follow below steps to add `no_u_turn` restriction where **`via`** will be a **node**.

1.  Select the node which connects the **`to`** way and **`via`** way to activate Turn Restrictions editor on the side bar.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/viaNode-uTurn1.gif)

2.  Select the from way in the **Turn Restrictions editor**.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/viaNode-uTurn2.gif)

3.  Click the u-turn icon at the junction to apply the restriction.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/viaNode-uTurn3.gif)

4.  Check that your relation has been added by selecting the from way, scrolling down to **All relations**, and clicking on `No U Turn`.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/viaNode-uTurn4.gif)

5.  If all looks good click **Save** to upload your turn restriction relation.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/SAVE.png)

    *Note: do not close your iD tab until the data has been fully uploaded to OSM. Wait until the "Uploading changes to OpenStreetMap..." window disappears.*

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/upload-changes.png)

#### No U Turn nor Left Turn

![No U Turn nor Left Turn]({{site.baseurl}}/images/explicit-turn-restrictions/no-U-nor-left.png)

When you encounter multiple turn restrictions contained within a single sign, it should be mapped as two separate restriction relations. In the case of No U Turn nor Left Turn, first create a no U Turn Relation, then create a No Left Turn relation.

1. Check the **`to`** way to ensure that it is not a oneway.
    -   If a oneway exists which prohibits travel down the road in the way the turn restriction sign prohibits, mapping turn restriction is **not necessary**.
    - Only add No U Turn restriction.
1.  Select the node which connects the **`to`** way and **`via`** way to activate the Turn Restrictions editor on the side bar.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/UTurn-1.gif)

2.  Select the **`from`** way in the **Turn Restrictions** editor.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/UTurn-2.gif)

3.  Select the **`to`** way in the **Turn Restrictions** editor.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/UTurn-3.gif)

4.  Click on the left arrow of the U turn relation.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/UTurn_and_left.gif)

5.  Check that your relations have been added by selecting the from way, scrolling down to **All relations**, and clicking on `No Left Turn` and `No U Turn`.

6.  If all looks good click **Save** to upload your turn restriction relations.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/SAVE.png)

    *Note: do not close your iD tab until the data has been fully uploaded to OSM. Wait until the "Uploading changes to OpenStreetMap..." window disappears.*

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/upload-changes.png)


### Conditional turn restrictions

Some turn restrictions are only applicable under certain conditions. The most common conditions are:

-   day(s)
-   time(s)
-   vehicle type(s)
-   traffic signal
-   vehicle weight/height

Day, time, weight, height based conditions should be mapped, while traffic signal based conditions should not be mapped.

For all conditional restrictions you map the restriction as you would for a regular restriction. After regular restriction is mapped add the conditions to the tags. The general structure of a conditional turn restriction tag looks like:

`restriction:conditional`=`<regular restriction name> @ <condition>`

#### Day/Time Conditions

**Day Conditions**

A turn restriction containing a day condition specifies on which day(s) the restriction applies and some signage lists the day(s) does not apply. Day conditions are tagged using a single schema regardless of how the signage is phrased.

Day conditions are tagged using the Monday through Sunday calendar and are noted by two-character abbreviations:

| Day       | Abbreviation |
| --------- | ------------ |
| Monday    | Mo           |
| Tuesday   | Tu           |
| Wednesday | We           |
| Thursday  | Th           |
| Friday    | Fr           |
| Saturday  | Sa           |
| Sunday    | Su           |

You may also encounter signage which specifies Holiday. In the US this refers to Public Holidays and is abbreviated using `PH`.

When you come across signage which lists `School Days` or `When children are present` (if near a school) tag using `Mo-Fr` as in the US this is typically when school is in session.

**Time Conditions**

Conditional turn restrictions sign sometimes list time(s) along with day(s). When no particular days are listed you must include `Mo-Su` in the tag to specify that the restriction applies throughout the week.

Time conditions are tagged using the [**24 hour clock format**](https://en.wikipedia.org/wiki/24-hour_clock).

Seperators used in conditional turn-restriction syntax -

- When sign has sequence of day(s) mentioned, separate the day(s) range with `-` (Example - `Mo-Su`). 
- Use `-` to separate individiual time ranges and `,` to separate multiple time ranges (Example - `07:30-09:00,14:00-16:00`).
- Use `;` to list exception days after specifying day and time ranges (Example - `07:30-09:00,14:00-16:00; SH off`).
- **Note** - Give extra space while separating between `<days>` `<time>` and `<exception days>` after separator symbol. 

The basic syntax of a day/time conditional turn restriction is as follows:

`restriction:conditional=<regular restriction type> @ (<day(s)-day(s)> <time-time>,<time-time>; <exceptional days>,<>exceptional days>)`

| Sign<br />*(Source: Mapillary)* | Sign Type | Turn restriction type | Tag |
|------|---|----|---|
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-Left-time.png) | No Left Turn | 7AM-9AM<br />3:30PM-5:30PM | `restriction:conditional=no_left_turn @ (Mo-Su 07:00-09:00,15:30-17:30)` |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-right-nightly.png) | No Right Turn | 11 PM-6 AM<br />Nightly | `restriction:conditional=no_right_turn @ (Mo-Su 23:00-06:00)` |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-left-double.png) | No Left Turn | Monday-Friday<br />7AM-9AM,<br />2PM-4PM<br />Sunday 5AM-5PM | `restriction:conditional=no_left_turn @ (Mo-Fr 07:00-09:00,14:00-16:00; Su 05:00-17:00`) |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-left-school-days.png) | No Left Turn | School days - Monday-Friday <br /> <br /> Wednesday - 7:30AM-8:15AM, 12:05PM-12:30PM and <br /> <br /> Monday,Tuesday, Thursday,Friday - 2:15PM-3PM | `restriction:conditional=no_left_turn @ (Mo-Tu 14:15-15:00; Th-Fr 14:15-15:00; We 07:30-08:15,12:05-12:50)` |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-right-nightly.png) | No Right Turn | 11PM-6AM<br />Nightly | `restriction:conditional=no_right_turn @ (Mo-Su 23:00-06:00)` |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-left-u-SH-edgecase.png) | No Left Turn and No U Turn (August to June is school academic year - school days are off) | Monday-Friday<br />7:30AM-9:30AM,<br />1:30PM-3:30PM | `restriction:conditional=no_u_turn @ (Mo-Fr 07:30-09:30,13:30-15:30; SH off)` and `restriction:conditional=no_left_turn @ (Mo-Fr 07:30-09:30,13:30-15:30; SH off)` |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-left-s-s-ph.png) | No Left Turn | Saturday, Sunday & (Public) Holidays | `restriction:conditional=no_left_turn @ (Sa-Su; PH)` |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-U-school.png) | No U Turn | 7AM-8:30AM,<br />2:30PM-3:30PM<br />on School days | `restriction:conditional=no_u_turn @ (Mo-Fr 07:00-08:30,14:30-15:30; SH off)` |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-left-day-exception.png) | No Left Turn | 7AM-6PM<br />except Sunday and Public Holiday | `restriction:conditional=no_left_turn @ (Mo-Sa 07:00-18:00; PH off)` |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-right-sa-su-ph.png) | No Right Turn | 7AM-9AM<br />except Sunday, Saturday and Holidays | `restriction:conditional=no_right_turn @ (Mo-Fr 07:00-09:00; PH off)` |

#### Vehicle Type Conditions

Occasionally you will find signs that specify that a particular vehicle type is excluded from signed turn restriction. In these cases you must add an additional `except=<vehicle type>` tag.

Vehicle types allowed under `except` tag are
- `psv` - Public service vehicles
- `bicycle`
- `hgv` - Heavy goods vehicles
- `taxi`
- `school_bus`
- `commercial_vehicle`

**Adding vehicle exceptions in restriction**

1. Select the added relation
    
    ![]({{site.baseurl}}/images/explicit-turn-restrictions/select-TR.gif)

2. Click on ➕ to add the `except` tags listed in the sign.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/add-except-tag.png)

3. Add the vehicle type as exception per shown in the sign. Use `;` to separate multiple vehicle types.
_Note : `bus`, `metro` vehicle types are classified as `psv`._

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/except-tag-mapping.gif)


| Sign<br />(Source: Mapillary) | Turn Restriction Type | Condition | Tag |
|---|---|---|---|
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-right-school-buses.png) | No Right Turn | 6-9 AM,<br />4-7 PM<br />except School Buses | `restriction:conditional=no_right_turn @ (Mo-Su 06:00-09:00,16:00-19:00)`<br />`except=school_bus` |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-left-commercial.png) | No Left Turn | except Commercial Vehicles | `restriction:conditional=no_left_turn`<br />`except=commercial_vehicle` |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-right-school-buses.png) | No Right Turn | 6-9 AM, 4-7 PM<br />except School Buses | `restriction:conditional = no_right_turn @ (Mo-Su 06:00-09:00,16:00-17:00)`<br />`except=school_bus` |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-left-commercial.png) | No Left Turn | except Commercial Vehicles | `restriction:conditional=no_left_turn`<br />`except=commercial_vehicle` |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/exceptbusandtaxi.png) | No Left Turn | except buses and taxis | `restriction=no_left_turn`<br />`except=bus;taxi`
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/exceptmultiple.png) | No Left Turn | except buses, taxis, bicycles and commercial vehicles | `restriction=no_left_turn`<br />`except=bus;bicycle;taxi;commercial_vehicle` |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/exceptmuni.png) | No Left Turn | except MUNI | `restriction=no_left_turn`<br />`except=psv` |

#### Traffic Signal conditions

In the US there are many situations where a right turn is generally permitted except for when the traffic signal is red. We do not map these turn restrictions.

| Sign<br />(Source: Mapillary) | Turn Restriction Type | Condition | Tag |
|---|---|---|---|
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/right-on-red.png) | No Right Turn | On Red | DO NOT MAP |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/right-on-red-alt.png) | No Right Turn | On Red | DO NOT MAP |

#### Vehicle Weight/Height Conditions

Weight and height conditions are used to restrict the access of large vehicles, notably trucks from certain roads. The vehicle weight and height will be limited by specifying the number in units which the country follows. This guide more focused on car based restriction. Do not map turn restrictions which limits for height or weight of any vehicle type.

| Sign<br />(Source: Mapillary) | Turn Restriction Type | Condition | Tag |
|---|---|---|---|
|  ![]({{site.baseurl}}/images/explicit-turn-restrictions/over-3-4.png) | No U Turn | Over 3/4 Ton | DO NOT MAP |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-right-vehicles.png) | No Right Turn | For vehicles over 40 feet | DO NOT MAP |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/no-right-truck.png) | No Right Turn | For vehicles over 12,000 lbs | DO NOT MAP |


### Look out for

#### Redundant turn restrictions

Redundant turn restriction can exist in two ways -

**Restriction to oneway street**

![]({{site.baseurl}}/images/explicit-turn-restrictions/no-right-oneway.png){:width="100"}

There are some situation where both restriction and oneway are signed together. In such situation, if **`to`** way is a `oneway` then there is no need to add turn restriction.

**Multiple prohibitory = single mandatory turn restriction**

To avoid redundant relations it is important to note and check what are the existing turn-restrictions at the junction -

Example - For No Left Turn and No Right Turn 

There are cases where Only Straight Turn is added, In such cases there is no need to delete existing restriction as it implies the same.

_Note : Always map what is signed at the intersection and do not imply turn restriction. If implied turn restriction is already present, do not delete it and also do not map._


#### Lane-specific restrictions


| Sign<br />(Source: Mapillary) | Turn Restriction Type | Condition | Tag |
|---|---|---|---|
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/lanes-turn.png) | No U Turn | Right lane | DO NOT MAP |


#### Gate Conditions


| Sign<br />(Source: Mapillary) | Turn Restriction Type | Condition | Tag |
|---|---|---|---|
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/gate-cond.png) | No Right Turn | When gate is closed. | DO NOT MAP |


#### Specified to way


| Sign<br />(Source: Mapillary) | Turn Restriction Type | Condition | Tag |
|---|---|---|---|
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/to-way.png) | No Right Turn | to Virgil Avenue | `restriction=no_left_turn`<br />Virgil Avenue is mapped as the `to` way |


#### Temporary Turn Restrictions


| Sign<br />(Source: Mapillary) | Turn Restriction Type | Condition | Tag |
|---|---|---|---|
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/temp-1.png) | No Left Turn | temporary | DO NOT MAP |
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/temp-2.png) | No Right Turn | temporary | DO NOT MAP |


#### Restriction-ahead Warnings


| Sign<br />(Source: Mapillary) | Turn Restriction Type | Condition | Tag |
|---|---|---|---|
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/ahead-1.png) | No Left Turn | ahead | DO NOT MAP |

#### Event-Specific Turn Restrictions

| Sign<br />(Source: Mapillary) | Turn Restriction Type | Condition | Tag |
|---|---|---|---|
| ![]({{site.baseurl}}/images/explicit-turn-restrictions/event.png) | No Left Turn | After Ball Park Events<br />Except Taxis | DO NOT MAP |


#### Removing an explicit turn restriction in the iD editor

Occasionally you'll find an incorrect turn restriction relation. To remove an incorrect relation you must make sure to delete each member of the relation.

1.  Click on the relation node to open the **Turn Restrictions editor** in the sidebar.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/removal-1.gif)

2.  Click on the relation  you want to delete in the **All Relation** list.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/removal-2.gif)

3.  Delete each member of the relation.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/removal-3.gif)

4.  Click on the relation node in the map view and inspect the **Turn Restrictions editor** to ensure that the relation has been fully removed.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/removal-4.gif)

5.  If all looks good, click **Save** to upload your changes.

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/SAVE.png)

    *Note: do not close your iD tab until the data has been fully uploaded to OSM. Wait until the "Uploading changes to OpenStreetMap..." window disappears.*

    ![]({{site.baseurl}}/images/explicit-turn-restrictions/upload-changes.png)

---
title: Adding exit and destination signs
---

# Exit number and destination mapping

Exit numbers and destinations are used as a part of guidance in routing engine. They help the driver in navigation guidance through on-ramps and off-ramps while routing on major roads.

![image](https://user-images.githubusercontent.com/8401827/28310471-359dfff4-6bca-11e7-85a9-7f2a4942c9b6.png)

## What are exit numbers?

An exit number is a unique alpha-numeric identity assigned to a road junction, usually an exit from where a freeway starts. It is usually marked on the same sign as the destinations of the exit, as well as a sign in the [gore](https://en.wikipedia.org/wiki/Gore_(road)). OpenStreetMap based guidance systems such as OSRM can use exit numbers as a way to guide drivers to take the right exit during navigation.

![image](https://d2mxuefqeaa7sj.cloudfront.net/s_9E15E3C9473E7DCE0777B5A1E9261280CC984DAB5FF2C792D39F0C17D7C1920E_1499941784379_I-4_east_exits_111A-B.jpg)


### Different tags for mapping exit numbers:

- `highway=motorway_junction` → is used in representing the specific node as a junction where the exiting way starts
- `ref=*` → is used when the exit has a specific number assigned to it
  - Also tag `junction:ref=*` on the connecting `highway=motorway_link` way
- `noref=yes` → is used when the exit does not have any official number assigned to it

**In California**, exit number signage is inconsistent. The state is gradually adding exit numbers. In the meantime, it’s common for a freeway exit to lack any exit number sign, even if Wikipedia provides an exit number. If there’s already a `ref` tag on the `highway=motorway_junction` node but no exit number sign appears in Mapillary imagery from within the past year, replace the `ref` tag with `unsigned_ref`. Sometimes there’s no exit number at the exit, but an advance guide sign (the one that says “½ mile” or “1 mile”) does display an exit number. In that case, leave the exit number in `ref`, because a driver would be able to use that information while navigating.

## What are destinations?

Destination tags describe the content of road signposts or ground information indicating the names of the locations that a certain exit from the freeway or a highway is heading to, or that a certain entrance to the freeway is heading to. The `destination` tag refers to the place the entering/exiting way is leading to. Thus navigation systems can represent correct guidance with the respect to road signs that the driver actually sees when driving. The destination references are also  alpha-numeric identities which changes from state to state in US. For reference check [the shield dictionary](https://wiki.openstreetmap.org/wiki/United_States_roads_tagging/Routes) to understand how highway shields are represented in different states of US. If you can’t figure out how to map a particular highway shield, look at the `ref` tags on the way that the `motorway_link` way leads to.

![image](https://d2mxuefqeaa7sj.cloudfront.net/s_9E15E3C9473E7DCE0777B5A1E9261280CC984DAB5FF2C792D39F0C17D7C1920E_1499946385542_I-4_east_exits_111A-B+1.jpg)


### Different tags for mapping destination signs:

- `destination=*` → is referring to the place/street that the ramp (link way) leads to.
- `destination:ref=*` → is the route number of the roads that the ramp leads to
- `destination:ref:to=*` → is the route number of the roads that the ramp **indirectly** leads to
- `destination:street=*` → is an alternative name for the numbered route – **only use in Florida, Kentucky, and Maryland**
- `destination:lanes=*`, `destination:ref:lanes`, etc. → Often the destinations of a road differ from lane to lane. To specify those for every lane, `destination:lanes=*` is used.

### Cardinal direction:
Every dual carriage way has two oneways roads having traffic in opposite directions. Considering a dual carriage way as a destination, it is important to provide the cardinal direction of the way to which the route is navigating the user. To get this information we need to add cardinal directions to the `destination:ref` tags of the exit/entrance ways.

<img width="632" alt="screen shot 2017-09-13 at 10 55 21 am" src="https://user-images.githubusercontent.com/8401827/30361068-97d03028-9872-11e7-9f89-f62439cb9b27.png"> 

The [cardinal direction](https://en.wikipedia.org/wiki/Cardinal_direction) of the road is the direction in which a road is linearly-referenced in increasing order. It is an important feature in navigation and helps in guiding the user in write direction.

## How to map exit numbers and destinations?

Ground based imagery or a field survey is the only way one can verify freeway junctions and road signs. For imagery, Mapillary imagery can be used as a reference to verify and add exit numbers and destinations to mapped highways on OpenStreetMap. Sometimes [the pavement is marked with a route shield in each lane](http://www.knoxnews.com/story/news/traffic/2016/10/27/knoxville-road-shields-guide--40-drivers/92823646/), indicating the destination ref, in which case you can also use aerial imagery.

### Node:
Exit numbers are mapped as nodes at the junction's on highways where freeways have exit ways.

| S.No | Mapillary Image | JOSM representation | Tags
---- | ---- | ---- | ----
1| <img width="592" alt="screen shot 2017-07-18 at 11 23 16 am" src="https://user-images.githubusercontent.com/8401827/28302523-8b113ea2-6bab-11e7-9a01-6c61a5db1f60.png"> | <img width="534" alt="screen shot 2017-07-18 at 11 24 50 am" src="https://user-images.githubusercontent.com/8401827/28302567-c1062d1a-6bab-11e7-809e-5f6e4f245b44.png"> | {::nomarkdown}<ul><li><code>highway=motorway_junction</code></li><li><code>noref=yes</code></li></ul>{:/}
2| <img width="613" alt="screen shot 2017-07-18 at 11 48 11 am" src="https://user-images.githubusercontent.com/8401827/28303127-04873aae-6baf-11e7-843c-2f00c455c50d.png"> | <img width="468" alt="screen shot 2017-07-18 at 11 52 15 am" src="https://user-images.githubusercontent.com/8401827/28303220-97fb81aa-6baf-11e7-8f3a-77929984746e.png"> | {::nomarkdown}<ul><li><code>highway=motorway_junction</code></li><li><code>ref=414A</code></li></ul>{:/}
3| <img src="https://wiki.openstreetmap.org/w/images/2/2c/I-83_N_exit_51A-B.jpg" width="300" alt=""> | <img width="300" alt="" src="https://user-images.githubusercontent.com/1231218/28347318-3a747cda-6beb-11e7-8aa9-cf7ffa1e8d6b.png"> | {::nomarkdown}<ul><li><code>highway=motorway_junction</code></li><li><code>ref=51A;51B</code></li><li><code>ref:left=51A</code></li><li><code>ref:right=51B</code></li></ul>{:/}
4| <img width="411" alt="screen shot 2017-07-20 at 12 28 02 pm" src="https://user-images.githubusercontent.com/8401827/28404474-1d175cea-6d47-11e7-88be-ae06eb21af9e.png"> | <img width="279" alt="screen shot 2017-07-20 at 12 28 49 pm" src="https://user-images.githubusercontent.com/8401827/28404498-389d7224-6d47-11e7-9d24-b0f920ec3efe.png"> | {::nomarkdown}<ul><li><code>highway=motorway_junction</code></li><li><code>ref=56</code></li></ul>{:/} Note: Some times exit numbers are placed separately
5| <img width="800" alt="screen shot 2017-07-31 at 1 42 19 pm" src="https://user-images.githubusercontent.com/8401827/28768656-1d649778-75f6-11e7-9631-4cab102fefec.png"> |<img width="294" alt="screen shot 2017-07-31 at 5 18 22 pm" src="https://user-images.githubusercontent.com/8401827/28776451-51729e84-7614-11e7-929d-6e109ff52852.png">| {::nomarkdown}<ul><li><code>highway=motorway_junction</code></li><li><code>ref=236</code></li><li><code>name=Gettysburg Pike<code></li></ul>{:/}

### Way:
Destinations are mapped on the `highway=motorway_link` ways that start from the `highway=motorway_junction` node and connect with another road. These are called off-ramps or freeway exits. Destinations are also mapped on the `highway=motorway_link` ways that start from another road and end on the `highway=motorway` way (without a `highway=motorway_junction` node). These are called on-ramps or freeway entrances.

S.No| Mapillary Image | JOSM representation | OSM tags
---- | ---- | ---- | ----
1| <img width="613" alt="screen shot 2017-07-18 at 11 48 11 am" src="https://user-images.githubusercontent.com/8401827/28303127-04873aae-6baf-11e7-843c-2f00c455c50d.png"> | <img width="545" alt="screen shot 2017-07-18 at 11 49 17 am" src="https://user-images.githubusercontent.com/8401827/28303151-2d0189d0-6baf-11e7-94fe-787240e60159.png"> | {::nomarkdown}<ul><li><code>destination=Hillsdale Boulevard</code></li><li><code>junction:ref=414A</code></li></ul>{:/}
2| <img width="358" alt="screen shot 2017-07-18 at 12 25 22 pm" src="https://user-images.githubusercontent.com/8401827/28304206-3a4c352c-6bb4-11e7-82bd-f3bcbc7df1c8.png"> | <img width="460" alt="screen shot 2017-07-18 at 12 27 49 pm" src="https://user-images.githubusercontent.com/8401827/28304288-8e85011e-6bb4-11e7-8cce-a0cc5cd3e963.png"> | {::nomarkdown}<ul><li><code>destination=Woodward Avenue;Main Street;Detroit Zoo</code></li><li><code>destination:ref=M 1</code></li><li><code>junction:ref=16</code></li></ul>{:/} Note: `M` [represents](https://wiki.openstreetmap.org/wiki/United_States_roads_tagging/Routes#Michigan) that highway belongs to the state trunkline highways of Michigan state
3| <img width="133" alt="screen shot 2017-07-18 at 1 02 35 pm" src="https://user-images.githubusercontent.com/8401827/28305478-68f49838-6bb9-11e7-8277-95c99396fa65.png"> | <img width="425" alt="screen shot 2017-07-18 at 1 04 13 pm" src="https://user-images.githubusercontent.com/8401827/28305545-a0bdfe8a-6bb9-11e7-9e1f-a4be3a38b580.png"> | {::nomarkdown}<ul><li><code>destination:ref=I 71 North;US 50 East</code></li><li><code>destination:ref:to=I 471;US 52 East</code></li><li><code>junction:ref=1B</code></li></ul>{:/} Note: `I` [represents](https://wiki.openstreetmap.org/wiki/United_States_roads_tagging/Routes#Nationwide) Interstate highways and `US` represent U.S. Routes. North and East represent the [cardinal direction](https://wiki.openstreetmap.org/wiki/Highway_Directions_In_The_United_States) of the way. Only enter the cardinal direction that is used on the sign; do not guess based on the physical direction of the road.
4| <img width="172" alt="screen shot 2017-07-18 at 2 16 52 pm" src="https://user-images.githubusercontent.com/8401827/28308433-cec588ca-6bc3-11e7-8c5e-9b94e62e9244.png"> | <img width="441" alt="screen shot 2017-07-18 at 2 18 59 pm" src="https://user-images.githubusercontent.com/8401827/28308527-15a2906c-6bc4-11e7-991c-6881e7375526.png"> | {::nomarkdown}<ul><li><code>destination:ref=KY 1072</code></li><li><code>destination:street=Kyles Lane</code></li><li><code>destination=Fort Wright;Park Hills</code></li><li><code>junction:ref=189</code></li></ul>{:/} Note: `KY` comes from the state of Kentucky, where [oval shields represents state routes](https://wiki.openstreetmap.org/wiki/United_States_roads_tagging/Routes#Kentucky). The small letter font represents `destination:street` and are only available in limited US states
5| [![dearborn2](https://user-images.githubusercontent.com/1231218/27760810-277b9be8-5e05-11e7-8f14-6568f83b2e5c.jpg)](https://www.mapillary.com/map/im/mUDqicHyq4in0_OMpYYdkw) | <img width="172" alt="iD" src="https://user-images.githubusercontent.com/1231218/27760241-724e6ed8-5df7-11e7-974d-6b96aa70360f.png"> | {::nomarkdown}<ul><li><code>destination=Dearborn Street;James Street;Madison Street;Spokane</code></li><li><code>destination:lanes=Dearborn Street;James Street;Madison Street|Spokane</code></li><li><code>destination:ref=I 90 East</code></li><li><code>destination:ref:lanes=|I 90 East</code></li><li><code>junction:ref=164A</code></li></ul>{:/}
6| <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/ed/Idaho_40_western_terminus.jpg/320px-Idaho_40_western_terminus.jpg" width="172"> | <img width="703" alt="" src="https://user-images.githubusercontent.com/1231218/28347182-66f01f86-6bea-11e7-944d-5e7999ab0277.png"> | {::nomarkdown}<ul><li><code>destination=Pocatello</code></li><li><code>destination:ref=I 15 North</code></li></ul>{:/} Note: Make sure to split the `highway=motorway_link` way at the intersection, so that the on-ramp and off-ramp are represented by separate ways.
7| <img width="300" alt="" src="https://user-images.githubusercontent.com/1231218/28347522-793092d2-6bec-11e7-8c9e-95e1e3f1f32d.png"> | <img width="300" src="https://user-images.githubusercontent.com/1231218/28347552-a253fda2-6bec-11e7-97bb-5bb386d862fc.png"> | {::nomarkdown}<ul><li><code>destination:ref=I 275 West</code></li><li><code>destination:ref:to=I 74</code></li><li><code>destination=Indianapolis</code></li></ul>{:/}

**Note:**
* Cardinal direction can be found on the sigh boards but this is not the same in all cases. In case, the cardinal direction is missing on the sign board do look into the route relation of the connecting motorway of the exit/entrance way and get the cardinal direction.
* If you come across missing street level imagery, get the `destination` and `destination:ref` information from the connecting motorway of the exit/entrance way along with the cardinal direction of the way.

### References:
* Shield marks of state routes changes from state to state. Refer to the [shield dictionary](https://wiki.openstreetmap.org/wiki/United_States_roads_tagging/Routes).
* Use [checkautopista2](https://k1wiosm.github.io/checkautopista2/) for identifying missing junctions

### Short forms of common words on sign boards:

|  **Short-form** | **Full-form** |
|  ------ | ------ |
|  Rd | Road |
|  St | Street |
|  Dr | Drive |
|  Br | Bridge |
|  Ave | Avenue |
|  Blvd | Boulevard |
| Pt | Point |
| Pkwy | Parkway|
| Cr | Creek |
| Mtn | Mountain |
| Mt | Mount |
| Jct | Junction |
| Ft | Fort |
| AFB | Air Force Base|
| JR |Junior| 
| MLK | Martin Luther King |
| Co | County |
| Tr | Trail

---
title: Adding turn lanes
---

## What is a turn lane

A turn lane is an auxiliary lane demarcated on the road to specify directions to ongoing vehicles.
Turn lanes serve two purposes:
 * Provide directional information to the ongoing vehicles and
 * Provide the lane information to be chosen for the vehicles changing their direction

### Types of turn lanes

There are a total of 12 different turn lanes demarcated on the roads. They are:

Turn Lane | Representation
--- | ---
turn:lanes = left | ![left](https://cloud.githubusercontent.com/assets/8401827/13217928/1d2fc24e-d98c-11e5-9d20-c526fe6e7f01.jpg)
turn:lanes = right | ![right](https://cloud.githubusercontent.com/assets/8401827/13217945/424f36e0-d98c-11e5-99e7-9d178f2529a1.jpg)
turn:lanes = through | ![through](https://cloud.githubusercontent.com/assets/8401827/13214156/f885d4b4-d973-11e5-9fb7-e9ecb70a932b.jpg)
turn:lanes = left;through | ![through left](https://cloud.githubusercontent.com/assets/8401827/13217986/80786072-d98c-11e5-99c6-db8665977550.png)
turn:lanes = right;through | ![through_right](https://cloud.githubusercontent.com/assets/8401827/13218022/b8aa9352-d98c-11e5-87c2-d8c17ee68305.jpg)
turn:lanes = left;through;right | ![leftthroughright](https://cloud.githubusercontent.com/assets/8401827/13218061/027e10ee-d98d-11e5-9747-c6867e0787b0.JPG)
turn:lanes = left;right | ![left_right](https://cloud.githubusercontent.com/assets/8401827/13217579/8f833c66-d989-11e5-9b2c-dc98fdff09b2.png)
turn:lanes = slight_left | ![slightleft](https://cloud.githubusercontent.com/assets/8401827/13218207/e450feaa-d98d-11e5-938c-a3956de2f7ba.png)
turn:lanes = slight_right | ![slightright](https://cloud.githubusercontent.com/assets/8401827/13218219/07052b56-d98e-11e5-8fc0-82b945fb95c6.png)
turn:lanes = merge_to_left | ![merge to left](https://cloud.githubusercontent.com/assets/8401827/13218244/2ca1fd6c-d98e-11e5-8be9-cb64271f5991.png)
turn:lanes = merge_to_right | ![fahrbahn_2](https://cloud.githubusercontent.com/assets/8401827/13218183/bc5d0790-d98d-11e5-9781-307f80cc0732.png)
turn:lanes:both_ways = * | ![turn lanes both ways](https://cloud.githubusercontent.com/assets/8401827/13217721/a2594d48-d98a-11e5-87f1-11e11ebf57ec.png)

![]({{site.baseurl}}/images/m_1.18_4.jpg)
 _road markings on the ground_ - © [pdd.ua](http://pdd.ua/ua/34/1.18/)

### Pre-requirements for mapping a turn lane in JOSM

Before mapping turn lanes activate the following preferences in JOSM to visualize the mapped turn lanes: `preferences > Map Settings`
* *`Map Paint Styles > Lane and road attributes`*

  ![lane_and_road_attributes](https://cloud.githubusercontent.com/assets/13744156/13218788/c55fab96-d991-11e5-89b2-b281986d704e.gif)

* *`Tagging Presets > lane attributes`*

  ![tagging_presets](https://cloud.githubusercontent.com/assets/13744156/13218902/ad15c902-d992-11e5-872b-1bde24f27f5b.gif)

* Filter out non-road features with inverse filter: `boundary: | leisure: | landuse: | waterway: | amenity: | natural: | building:`

**Plugins**

* Knife-tool: https://gist.github.com/jothirnadh/a10daeaef1498537ea56f0a65f7fdbc2
* TurnLanes-tagging plugin: `JOSM Preferences > Plugins > turnlanes-tagging`

### Mapping a turn lane

* Check all roads in the imagery for turn lanes at junction points

  ![roads_markings](https://cloud.githubusercontent.com/assets/126868/11710074/b58b52e4-9f42-11e5-971a-000a699a0b6d.png)

* Split the road into segments based on the total number of lanes for the segment. The easiest way for splitting the road is by using [Knife_tool](https://gist.github.com/jothirnadh/a10daeaef1498537ea56f0a65f7fdbc2)

  ![residential_road](https://cloud.githubusercontent.com/assets/369696/13223732/34cf7ffa-d98e-11e5-9a33-8f40f6498004.png)

* For each road segment tag the turn lanes based on the road markings in the direction of the way. Eg. `turn:lanes=left|left;through|through`. Check [OSM turn:lanes](http://wiki.openstreetmap.org/wiki/Key:turn:lanes) for reference.

  ![oneway_turn:lanes_tagging](https://cloud.githubusercontent.com/assets/8401827/13252110/a6bdea8a-da5a-11e5-8c79-aa15c0c15f68.gif)

* For bi-directional segments, use `turn:lanes:backward=` and `turn:lanes:forward=` to specify turn lanes in each direction.

  ![bidirectional_tagging](https://cloud.githubusercontent.com/assets/13744156/13219545/acd78f62-d996-11e5-85eb-3e05a7b79d3b.gif)

* Verify correct tagging using the `Lane attributes` style

  ![lane_attributes](https://cloud.githubusercontent.com/assets/8401827/13251884/ddcbdd54-da58-11e5-86ae-c4a2918c9577.gif)

* The simplest way to add turn lanes is by using **[turnlanes-tagging plugin](https://www.mapbox.com/blog/turnlanes-tagging/)**

![turnlenes](https://cloud.githubusercontent.com/assets/8401827/17246767/d086ef48-55ab-11e6-8bce-46c434cb9005.gif)

### `turn:lanes` and relations

We use [relations](http://wiki.openstreetmap.org/wiki/Relation) for different purpose – for indicating [turn restriction](http://wiki.openstreetmap.org/wiki/Relation:restriction) or collect separate ways into solid [route](http://wiki.openstreetmap.org/wiki/Relation:route).
​
JOSM help us to handle them. But sometimes we are faced with not properly denoted relations. JOSM will inform about it while uploading our changes. You may [ignore messages of level "Warnings"](https://github.com/mapbox/mapping/issues/153#issuecomment-185679507) (if you only split ways and didn't edit relations manually) but you have to fix all "Errors".

## QA for turn lanes mapping

While mapping turn lanes, there are a lot of scenarios are encountered in [#153](https://github.com/mapbox/mapping/issues/153) and [#144](https://github.com/mapbox/mapping/issues/144) mapping repos. All these scenarios are drafted in one place for validation purposes.

## Different scenarios we came across while mapping

### 1. Parking lanes

In the U.S., when parallel parking spaces are marked, they are marked in one of [three ways](http://mutcd.fhwa.dot.gov/htm/2009/part3/fig3b_21_longdesc.htm):

  ![parking_lanes](https://cloud.githubusercontent.com/assets/8401827/13172245/326a7bb6-d71d-11e5-8617-a2516f75144b.png)

Here’s an example of the box marking style:

  [![boxes](https://upload.wikimedia.org/wikipedia/commons/thumb/0/03/J.S._Shingler_Bldg_%28East_face%29%2C_McLendon_St%2C_Ashburn.JPG/320px-J.S._Shingler_Bldg_%28East_face%29%2C_McLendon_St%2C_Ashburn.JPG)](https://commons.wikimedia.org/wiki/File:J.S._Shingler_Bldg_%28East_face%29,_McLendon_St,_Ashburn.JPG)

### 2. Counting number of turn lanes

If there are no clear cut demarcations on the road and yet cars are parked on either sides of the road, consider them as drive lanes. Case below:

 ![number_of_lanes](https://cloud.githubusercontent.com/assets/8401827/13142482/5b26d0a0-d663-11e5-90cd-4a65d75e7248.png)

### 3. Starting a turn lane

 Turn lanes should begin exactly as per the marking in the imagery, not before or after.

  ![turn:lanes_start](https://cloud.githubusercontent.com/assets/8401827/13110125/0fe83ad0-d5a4-11e5-82ff-00245d0ba043.png)

### 4. Ending a turn lane

Turn lanes should terminate at the first highway junction after the start of the turn lane.

  ![turn:lanes_end](https://cloud.githubusercontent.com/assets/8401827/13143057/4ff2b3c6-d667-11e5-8069-b028fabf7587.png)

### 5. Turn lane forward

In case of bi-directional ways, the key [turn:lanes:forward=*](http://wiki.openstreetmap.org/wiki/Forward_%26_backward,_left_%26_right) describes only the turning indications on the lanes in the same direction as the osm-way; while adding this we must view the road in the direction to the osm-way(**on the direction where the osm-way arrow is pointing**).

  ![turn:lanes:forward](https://cloud.githubusercontent.com/assets/8401827/13175904/c5c922fc-d733-11e5-91b1-c0f9e5181fda.gif)

### 6. Turn lane backward

In case of bi-directional ways, the key [turn:lanes:backward=*](http://wiki.openstreetmap.org/wiki/Forward_%26_backward,_left_%26_right) describes only the turning indications on the lanes in the opposite direction as the osm-way; while adding this we must view the road in the oppoiste direction to the osm-way(**opposite to direction where the osm-way arrow is pointing**).

  ![turn:lanes:backward](https://cloud.githubusercontent.com/assets/13744156/13172709/859957c4-d71f-11e5-8cd9-ea154ad5d2e8.gif)

  *Adding a `turn:lanes:backward` tag*

### 7. Adding dual carriageways:

When finding roads mapped as single carriageway while the imagery shows clear separation between roads, split the road where the physical separation starts and add dual carriageways.

![dualcarriageway](https://cloud.githubusercontent.com/assets/8401827/13393542/117b59aa-df08-11e5-8fd3-21a931531f84.png)


**When to add dual carriageway?**
- Add Dual-carriage when
 - you see physical separation betweens roads
 - **no relation is attached to the way.**
- Add `turn:lanes` tag to both the ways.


### 8. Bicycle lanes and road shoulders

Road shoulders and bicycle lanes are ignored from the lane count. Both these roads are `lanes=2`

  ![bicycle+shoulders](https://cloud.githubusercontent.com/assets/126868/11715007/628dd90a-9f64-11e5-9e22-58614d2afbf6.png)

  ![bicycle_lanes](https://cloud.githubusercontent.com/assets/13744156/13172922/adc69f08-d720-11e5-8600-7a606d2e9bae.png)

  *lanes=3 for the above example, ignoring the two cycle ways*

* Ignore bicycle lanes even though they are in the middle;example below:

  ![xyz2](https://cloud.githubusercontent.com/assets/8401827/13495220/79a65aca-e16f-11e5-83e7-24d3e4f53ad0.png)

  *The middle way is also a bicycle lane which is not counted while adding the `lanes` tag*

* Additionally, `Strava global-heat cycle` layer can used to verify if a particular lane is a cycle-way.
`tms[16]:http://globalheat.strava.com/tiles/cycling/color3/{zoom}/{x}/{y}.png`

### 9. Lane marked as a separate way

Do not add turn lanes in these cases where the only turn lane is already a mapped as a separate way.

  ![lane_as_separate_way](https://cloud.githubusercontent.com/assets/13744156/13173428/6694c468-d723-11e5-96be-b95502b9f58a.png)

### 10. Bidirectional turn lanes

These are the lanes marked with symbol representing both directions at a time.

  ![turn:lanes:both_ways](https://cloud.githubusercontent.com/assets/8401827/12642951/0162ff9c-c5df-11e5-8a14-a41f263ae086.png)

Tag used for such lanes are `turn:lanes:both_ways=*`

Yellow lines on both sides of a lane also gives an indication of `turn:lanes:both_ways=*`

![screen shot 2016-05-16 at 4 12 49 pm](https://cloud.githubusercontent.com/assets/1933377/15287587/8dd24396-1b81-11e6-8527-b84814804175.png)

![screen shot 2016-05-16 at 4 13 00 pm](https://cloud.githubusercontent.com/assets/1933377/15287591/9165c50a-1b81-11e6-9521-93cea4b7be16.png)
### 11. Mapillary Plugin to verify turn lanes

The imagery at some places is not very clear and at-times the turn-lanes are covered by cars. In situations like these `Mapillary plugin` can be used. If there is Mapillary imagery coverage in that area, they can used to verify the presence of turn-lanes.

**Name of the plugin:** Mapillary

  ![turnlanes_mapillary](https://cloud.githubusercontent.com/assets/4470913/12884912/6b405d1e-ce87-11e5-8d0f-cd8a8a8b3dfd.gif)

### 12. Lanes with restricted access

These are the areas on streets which are restricted for vehicular traffic.

![screen shot 2016-03-15 at 3 36 36 pm](https://cloud.githubusercontent.com/assets/8401827/13776503/84c34002-ead0-11e5-911d-0581fe9173b7.png)

![screen shot 2016-03-14 at 4 46 03 pm](https://cloud.githubusercontent.com/assets/8401827/13776504/84e64138-ead0-11e5-81f0-7918311ec6dc.png)

![screen shot 2016-03-14 at 4 46 29 pm](https://cloud.githubusercontent.com/assets/8401827/13776505/84e71888-ead0-11e5-9135-553c11d99d12.png)

In the above cases the areas with markings on the roads are not considered as a lane

### 13. Reverse direction turn lanes

These are the lanes specifically categorized to take U-turn or reverse-turn.

![screen shot 2016-03-14 at 2 25 28 pm](https://cloud.githubusercontent.com/assets/8401827/13776502/84944b6c-ead0-11e5-92fa-0bb2951760ef.png)

### 14. The order of the directions and valid combinations of values

  - `none` itself is valid value but **not** in conjunction with other

  - ✅ `turn:lanes=none|right` is equal to `turn:lanes=|right` - we use `none` for "_better readability_"

  - 👎  `turn:lanes=left||none|merge_to_right` - this combination of values is valid but there is mixing `none` and `||` (empty) - this is not good choice.

  - 👍  `turn:lanes=left|none|none|merge_to_right` or `turn:lanes=left|||merge_to_right`

  - ❎ `turn:lanes=none|none|none` or `turn:lanes=||` - in this case `turn:lanes=*` tag is redundant, just specify `lanes=3` or real number of lanes

  - ❎ `turn:lanes=none|none;slight_right` - isn't valid combination - "_there are no turn indications_"  on the rightmost lane. Instead, must be used (based on https://github.com/mapbox/mapping/issues/180#issuecomment-225574666)

```
lanes=2
turn:lanes=none|through;slight_right
transit:lanes=continue|new_on_right
```

- using `*right` | `*left` values

  - ✅ `turn:lanes=left|none|none` or `turn:lanes=||right` or `turn:lanes=merge_to_right||` or `turn:lanes=left|left;through|none|slight_right|right|right`- 👍

  - ❎  `turn:lanes=|right|left|` or `turn:lanes=none|right|left|through` or `turn:lanes=none|left|none`- 👎  lanes that go in one direction should not cross with each other

- using `reverse` value

 - `reverse` (u-turn) have to be on the leftmost lane for right-hand traffic or on the rightmost lane for right-hand

### 15.

_to be continued …_

### Further reading:
* [Mapping turn lanes: OSM wiki](http://wiki.openstreetmap.org/wiki/Key:turn)
* [Mapping turn lanes in OpenStreetMap by Andrey Golovin](https://blog.mapbox.com/mapping-turn-lanes-in-openstreetmap-5da9bf764f0d)
* Diary post by @Andygol : [Mapping turn lanes in OpenStreetMap](http://www.openstreetmap.org/user/andygol/diary/35489#)

---
title: Resources and References
---

**Mapbox navigation mapping projects**

Navigation mapping forms a large part of Mapbox's mapping sprints in recent times. Given below are a few examples of some of the latest navigation mapping efforts across US, Canada, and Europe. To get an idea about all our historical mapping projects related to navigation in OSM, look into the [mapping repository](https://github.com/mapbox/mapping/issues). Our mapping projects are conducted in the open with active participation, feedback, and validation from the community.

#### Examples

Location | Description|Start|End(ETA)|Validation
---|---|---|---|---|
[Mapping turn lanes in 30 US cities](https://github.com/mapbox/mapping/issues/180)| Mapping all the turn lanes from satellite imagery in 30 US cities from secondary and above|04/05/2016|Continuing|Continuing
[Updating turn restrictions in Germany](https://github.com/mapbox/mapping/issues/226)| Updating missing turn restriction coverage in 3 german cities: Berlin, Stuttgart, Wolfsburg|29/08/2016|Continuing|Continuing
[Mapping turn restrictions in Canada](https://github.com/mapbox/mapping/issues/213)|Mapping turn restrictions from mapillary in top 5 cities in Canada|22/07/2016|05/08/2016|Completed
[Exit and destination mapping in Canada](https://github.com/mapbox/mapping/issues/220)|Map the exit and destination numbers in top 5 Canada cities using mapillary|11/08/2016|17/08/2016|Completed

**Navigation data tools**

* [Mapillary Explorer](https://www.mapillary.com/app/?lat=37.7722684544772&lng=-122.42339365639796&z=15.45924850796377&signs=true&trafficSign%5B%5D=information--highway-exit--g1&trafficSign%5B%5D=information--highway-interchange--g1&trafficSign%5B%5D=information--street-name--g1&trafficSign%5B%5D=regulatory--no-left-or-u-turn--g1&trafficSign%5B%5D=regulatory--no-left-turn--g1&trafficSign%5B%5D=regulatory--no-right-turn--g1&trafficSign%5B%5D=regulatory--no-left-turn--g2&trafficSign%5B%5D=regulatory--no-right-turn--g2&trafficSign%5B%5D=regulatory--no-straight-through--g1&trafficSign%5B%5D=regulatory--no-u-turn--g3&trafficSign%5B%5D=regulatory--no-u-turn--g1&trafficSign%5B%5D=regulatory--dual-lanes-turn-left-or-straight--g1&trafficSign%5B%5D=regulatory--dual-lanes-turn-right-or-straight--g1&trafficSign%5B%5D=regulatory--go-straight-or-turn-left--g2&trafficSign%5B%5D=regulatory--go-straight-or-turn-right--g2&trafficSign%5B%5D=regulatory--triple-lanes-go-straight-center-lane--g1&trafficSign%5B%5D=regulatory--triple-lanes-turn-left-center-lane--g1&trafficSign%5B%5D=regulatory--triple-lanes-turn-right-center-lane--g1&trafficSign%5B%5D=regulatory--go-straight--g1&trafficSign%5B%5D=regulatory--go-straight-or-turn-left--g1&trafficSign%5B%5D=regulatory--go-straight-or-turn-right--g1&focus=map&x=0.5198323295648553&y=0.5878565770107547&zoom=0.84549356223176): Explore navigation related traffic signs automatically detected from crowdsourced street level imagery.
* [OpenStreetMap navigation map](http://mapbox.github.io/osm-navigation-map/#11.63/37.7896/-122.4363): This map is used to add turn restrictions in OSM. It has a detected signage mapillary layer for easy detection of turn restrictions, oneways and a dataset which displays all the valid, invalid and redundant turn restrictions added. Get more [instructions](https://github.com/mapbox/osm-navigation-map/blob/gh-pages/MAPPING.md) on `how to use the OSM navigation map`.
* [CheckAutopista2](http://k1wiosm.github.io/checkautopista2/): It is a tool to investigate and add highway signboard features on motorways and freeways. For more details look into the [github repository](https://github.com/k1wiosm/checkautopista2) for `checkautopista`.
* [Overpass](https://overpass-turbo.eu/): The place to query and extract all OSM data related to a specific feature. It has a simple query builder feature that helps in querying each and every feature in OSM. Details about [overpass](http://wiki.openstreetmap.org/wiki/Overpass_turbo) can be found [here](http://wiki.openstreetmap.org/wiki/Overpass_API) and [here](http://wiki.openstreetmap.org/wiki/Overpass_API/Language_Guide).
* [Knife tool](https://medium.com/mapbox/introducing-the-knife-tool-for-josm-6e1191c3dcf9): The knife tool can be used for quick splitting of ways while adding navigation features such as turn lanes. For more details, look [here](https://github.com/mapbox/auto-tools/tree/split)
* [Turn lanes tagging plugin](https://blog.mapbox.com/turnlanes-tagging-plugin-for-josm-a93220e9aa0): With this plugin, you can add complex tag combinations for turn lanes at road junctions with ease, and minimize errors. For more details, look [here](https://github.com/JOSM/turnlanes-tagging)



**Country specific navigation guide**
 - Images of traffic signs and road markings : Traffic signs and road markings may undergo small changes and specific cases when mapping turn restrictions using Mapillary. There are subtle differences in turn restrictions between Canada, US, and Germany. *(This section is to be kept updated with new signages every time mapping is done in a separate country with new conventions)*
 
1. **[Turn restriction images in US](https://gist.github.com/abhisheksaikia/7c9329a985816c128aabcba092747816)**
 
2. **[Turn restrictions images in Germany](https://gist.github.com/abhisheksaikia/646b918fc64f9d8109b5d62a8137e86a)**

3. **[Turn restrictions in Canada](https://gist.github.com/abhisheksaikia/bcfbf4ea0dc1e100337244867b2524fc)**

4. **[Turn restrictions in France](https://gist.github.com/jothirnadh/3d0245816dabbf395c447130877c538c)**
 

For more details on cases for turn restrictions and signages in different countries take a look at [QA for mapping turn restrictions](https://gist.github.com/abhisheksaikia/6e12973daa5be78da3ef9ba6d21b8562)

**Data sources and references for navigation data**

* [Mapillary](https://www.mapillary.com/)

* [OpenStreetView](http://openstreetview.org/map/)
- **DOT documents/websites**: Local official websites, documents released by local `Department of Transportation` bodies.
- **Wikipedia**: Exit and destination numbers, highways, highway refs. *(must be verified on ground or with official sources)*
- High resolution satellite imagery: Bing, Mapbox, USGS, open satellite datasets ([Landsat](http://landsat.usgs.gov/), [Sentinel2](http://www.esa.int/Our_Activities/Observing_the_Earth/Copernicus/Sentinel-2/Data_products), [LISS](http://bhuvan.nrsc.gov.in/data/download/index.php), government opendata portals).

---
title: Mapping implicit turn-restrictions
---

## What are implicit turn-restrictions?

Implicit turn restrictions are turn restrictions that are _implied_ by local laws, safe driving norms, or the real-world physical layout of roads, but are not accompanied by explicit signs (posts or road paint). When a junction is missing an implicit turn restriction, a routing engine may direct the driver to make an illegal or dangerous maneuver.

## Types of implicit turn-restrictions

### Sharp turns between ramps or slip roads

Where highway exit ramps join a road implicit turn restrictions are often need. Often a highway _off-ramp_ enters a road from one direction, and an _on-ramp_ branches off in the opposite direction at the same spot or very close by. In these situations, it is sometimes logically possible in the road network to navigate from an off-ramp directly onto an opposing on ramp:

![]({{site.baseurl}}/images/implicit-trs/image3.png)

A similar situation can occur at the node where slip roads from a dual carriageway intersect a single carriageway:

![]({{site.baseurl}}/images/implicit-trs/image2.png)

In these situations a turn-restriction is needed to prevent us from routing from one ramp or slip-road directly onto the other. This maneuver is almost never legal or safe.

Here's another example, where the highway off-ramp and the on-ramp meet the road from the same direction. 


![]({{site.baseurl}}/images/implicit-trs/image14.png)

### Sharp turns against the grain of a slip road

Where a slip road leaves or meets a main road, you will usually need to add up to two turn restrictions. 

The first restriction is _from_ the _slip_ road _to_ the _main_ road to prevent the sharp turn counter to the intended use of the slip road -- for example, a left from a right-hand-turn slip road.

The second restriction is _from_ the _main_ road _to_ the _slip_ road to prevent the sharp turn against the intended direction of the slip road -- for example, driving past an intersection, and then taking a sharp left/U-turn onto a slip road intended for use from the opposite direction:

These are a little tricky, make sure you understand both restrictions in the diagrams below. 

![]({{site.baseurl}}/images/implicit-trs/image6.png)

![]({{site.baseurl}}/images/implicit-trs/image7.png)

### Single/dual carriageway transitions

In general, U-turns are allowed on dual carriageways. However, things get a little tricky when dual carriageways transition to single carriageways.

#### Transitions elsewhere than an intersection

Sometimes a dual carriageway transitions to a single carriageway because without a real intersection -- the road is simply narrowing. In these cases a routing engine will interpret the node as an intersection and allow U-turns. We need to override that behavior by mapping a no-u-turn restriction at the intersection.

![]({{site.baseurl}}/images/implicit-trs/image15.png)

#### Transitions at an intersection

In contrast, where a dual carriageway becomes a single carriageway at an intersection with other roads, it is treated just like any other dual carriageway intersection. In these cases, no implicit turn restriction is needed.

![]({{site.baseurl}}/images/implicit-trs/image5.png)

#### "Sausage Roads"

Sometimes, dual carriageway intersections is modeled like "sausage links", meaning a mapper has collapsed the road down to a single link at each intersection. This looks like a dual-carriageway to single-carriageway transition, but really nothing has changed.

We should remodel these as proper dual-carriageway intersections. 

*Before remodeling*
![]({{site.baseurl}}/images/implicit-trs/image11.png)

*After remodeling*
![]({{site.baseurl}}/images/implicit-trs/image12.png)

Once the road has been remodeled, apply turn restrictions for highway ramps and slip roads as normal.

### Complex intersections and micro-loops

Where multiple dual carriageways, ramps, slip roads, and/or single carriageways join, the complex network of crossing ways can create unpredictable routes. For example, "micro-loops" can enable unintended U-turn options:

![]({{site.baseurl}}/images/implicit-trs/image8.png)

When working with an intersection like this, keep a close eye on all possible maneuvers at each node, and see if each should be permitted or restricted. Test your work in the routing engine to make sure it behaves as you expect, and don't hesitate to ask for a second set of eyes.

## Mapping implicit turn-restrictions

Mapping implicit turn restrictions is the same as adding a regular turn-restriction with one addition: we add an extra `implicit=yes` tag to implicit turn restrictions to differentiate them from explicitly signed restrictions.

![]({{site.baseurl}}/images/implicit-trs/image13.png)

Just as for regular turn restrictions, there are situations where implicit turn restrictions can be added as either `no` or `only` restrictions. In these circumstances, feel to free to use whichever approach you find most clear.

|Option 1 | Option 2|
|--- | --- |
| ![]({{site.baseurl}}/images/implicit-trs/image10.png) Add a `no_u_turn` via the node between `from` and `to`  ramps| ![]({{site.baseurl}}/images/implicit-trs/image9.png)  Add `only_straight_on` via the node.|

---
title: Intersection Modeling
---

An Intersection is where two or more highways meet or cross each other. The traced highway should represent the traffic flow for a navigation software to provide turn-by-turn instruction.

![](https://upload.wikimedia.org/wikipedia/commons/7/75/Makati_intersection.jpg)
_Source Wikipedia By Mike Gonzalez [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0) via Wikimedia Commons_

Over the history of OpenStreetMap, mappers have used different approaches to model various types of intersections. The more the number of roads intersect, the more complex the intersection becomes. In this guide we are capturing different cases of intersections with some best practices and recommendations to follow during mapping.

## Intersection types

### Intersection of two bi-directional ways

A bi-directional highway allows traffic flow in both directions without any physical separation. All the ways passing through the intersection should intersect at a common point to form a junction.

| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][efa2ef0b]][efa2ef0b] | [![][ba05460f]][ba05460f] |

  [efa2ef0b]: ../../images/intersection-modeling/simple_intersection.png "Simple intersection (fullsize view)"
  [ba05460f]: ../../images/intersection-modeling/simple_intersection_error.png "Not recommended drawing of the simple intersection (fullsize view)"

### Bi-directional intersection with traffic island

Bi-directional highway intersection with small traffic island do not require separation in the road geometry. Instead, add the [`traffic_calming=island`](https://wiki.openstreetmap.org/wiki/Tag:traffic_calming%3Disland) tag on the node where the divider begins.

| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][76c562c6]][76c562c6] | [![][787f1fd3]][787f1fd3] |

  [76c562c6]: ../../images/intersection-modeling/simple_intersection_with_the_safety_islands.png "Simple intersection with the traffic islands (fullsize view)"
  [787f1fd3]: ../../images/intersection-modeling/simple_intersection_with_the_safety_islands_error.png "Not recommended drawing of the simple intersection with the traffic islands (fullsize view)"

### Intersection between a bi-directional highway and dual-carriageway

A dual-carriageway is a physically divided highway where the traffic flows in opposite directions. When a dual-carriageway and a bi-directional highway
intersect at a junction, they should be modeled to follow the traffic flow rule by intersecting in parallel and perpendicular to each other. Merging the highway nodes (in a sausage shape) in the middle of the junction leads to confusing turn announcement and route line.

| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][ac1e486c]][ac1e486c] | [![][14300d5a]][14300d5a] |

  [ac1e486c]: ../../images/intersection-modeling/bi-dir_dual_carriageway_intersection.png "Intersection of a bi-directional and dual carriageway roads (fullsize view)"
  [14300d5a]: ../../images/intersection-modeling/bi-dir_dual_carriageway_intersection_error.png "Not recommended drawing of the intersection of a bi-directional and dual carriageway roads (fullsize view)"

### Intersection between dual-carriageways

An intersection where two dual-carriageways intersect should be perpendicular to each other (in the form of **`#`**). Avoid merging the two ways in the middle of the junction.

| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][7b8dcb18]][7b8dcb18] | [![][0c2aea64]][0c2aea64] [![][07cf7615]][07cf7615] |

  [7b8dcb18]: ../../images/intersection-modeling/2x_dual_carriageway_intersection.png "Intersection of dual carriageway roads (fullsize view)"
  [0c2aea64]: ../../images/intersection-modeling/2x_dual_carriageway_intersection_error.png "1st case of not recommended drawing of the intersection of dual carriageway roads (fullsize view)"
  [07cf7615]: ../../images/intersection-modeling/2x_dual_carriageway_intersection_error_1.png "2nd case of not recommended drawing of the intersection of dual carriageway roads (fullsize view)"

### Three-way intersection

A three-way intersection has three arms meeting at a single point forming a **T-shape** (perpendicular connection) or **Y-shape** (non-perpendicular connection). It is not necessary that the highways meeting this junction should be perpendicular to each other but they should not be merged in the middle of the junction.

#### Y-shaped intersection

| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][59eb0e4e]][59eb0e4e] | [![][a2e66349]][a2e66349] |

  [59eb0e4e]: ../../images/intersection-modeling/3way_dual_carriageway_intersection.png "Three way T-shape dual carriageway intersection (fullsize view)"
  [a2e66349]: ../../images/intersection-modeling/3way_dual_carriageway_intersection_error.png "Not recommended drawing of the three way T-shape dual carriageway intersection (fullsize view)"

| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][371b1405]][371b1405] | [![][fd18165a]][fd18165a] |

  [371b1405]: ../../images/intersection-modeling/3way_bidir_and_dual_carriageway_intersection.png "Three way T-shape dual carriageway and bi-directional roads intersection (fullsize view)"
  [fd18165a]: ../../images/intersection-modeling/3way_bidir_and_dual_carriageway_intersection_error.png "Not recommended drawing of the three way T-shape dual carriageway and bi-directional roads intersection (fullsize view)"


| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][3178c41e]][3178c41e] | [![][e20d4278]][e20d4278] |

  [3178c41e]: ../../images/intersection-modeling/3way_bidir_and_dual_carriageway_intersection_single_point.png "Three way T-shape dual carriageway and bi-directional roads single point intersection (fullsize view)"
  [e20d4278]: ../../images/intersection-modeling/3way_bidir_and_dual_carriageway_intersection_single_point_err.png "Not recommended drawing of the three way T-shape dual carriageway and bi-directional roads single point intersection (fullsize view)"

| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][56845a9e]][56845a9e] | [![][b739d579]][b739d579] |

  [56845a9e]: ../../images/intersection-modeling/3way_bidir_and_dual_carriageway_intersection_double_point.png "Three way T-shape dual carriageway and bi-directional roads double point intersection (fullsize view)"
  [b739d579]: ../../images/intersection-modeling/3way_bidir_and_dual_carriageway_intersection_double_point_err.png "Not recommended drawing of the three way T-shape dual carriageway and bi-directional roads double point intersection (fullsize view)"

#### T-shaped intersection

| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][509c01d0]][509c01d0] | [![][51fbf7c8]][51fbf7c8] |

  [509c01d0]: ../../images/intersection-modeling/3way_dual_carriageway_intersection_1.png "Three way T-shape dual carriageway intersection (fullsize view)"
  [51fbf7c8]: ../../images/intersection-modeling/3way_dual_carriageway_intersection_error_1.png "Not recommended drawing of the three way T-shape dual carriageway intersection (fullsize view)"

| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][fae561f7]][fae561f7] | [![][902f4aee]][902f4aee] |

  [fae561f7]: ../../images/intersection-modeling/3way_bidir_and_dual_carriageway_intersection_double_point_1.png "Three way T-shape dual carriageway and bi-directional roads intersection (fullsize view)"
  [902f4aee]: ../../images/intersection-modeling/3way_bidir_and_dual_carriageway_intersection_double_point_err_1.png "Not recommended drawing of the three way T-shape dual carriageway and bi-directional roads intersection (fullsize view)"

## Merging after intersection

In the real world, there are dual-carriageway which becomes a bi-directional highway after crossing the junction. These intersectiona are tricky to map as there are many ways of modeling such intersection which will replicate the actual traffic  flow. After testing different models, merging the junction after crossing the intersection worked well in cases of turn announcement and guidance.

The merging of dual to bi-directional highway shouldn't make a sharp angle too close to junction - keep  a distance of 10-20 meters from the intersection. This type of modeling keeps the balance between cartography and navigation approach to mapping. (_Based on the [discussion in the US-Talk mailing list](https://lists.openstreetmap.org/pipermail/talk-us/2013-October/011899.html)_)

<!---
### Intersection between multiple dual-carriageways and multiple bi-directional highways

Intersection where multiple carriageways with different traffic flow meets gets complicated to decide on when and how to merge them after the junction. Best way to model these intersections is by keeping the **`#`** shaped junction in the middle of the intersection and based on the incoming carriageway types we need to decide on which roads need merging after crossing the junction.

Commenting for now, the examples below should be enough or until we provide good screenshot for more complex merging.
-->

### Intersection between dual-carriageways and bi-directional highways

Here are several examples of highways changing from dual-carriageway to bi-directional highway. Best practice is to form a  **`#`** in the middle of the junction then merge the dual-carriageway afterwards.

| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][eb9d8681]][eb9d8681] | [![][3a4e88da]][3a4e88da] |

  [eb9d8681]: ../../images/intersection-modeling/3way_bidir_and_dual_carriageway_intersection_squared.png "Three way T-shape dual carriageway and bi-directional roads double point intersection (fullsize view)"
  [3a4e88da]: ../../images/intersection-modeling/3way_bidir_and_dual_carriageway_intersection_double_point_err_2.png "Not recommended drawing of the three way T-shape dual carriageway and bi-directional roads double point intersection (fullsize view)"

### Intersection between three dual-carriageways and one bi-directional road


| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][dcb8bcea]][dcb8bcea] | [![][e5c6b7e5]][e5c6b7e5] |

  [dcb8bcea]: ../../images/intersection-modeling/4way_3dual_carriageways_and_bidir_square.png "Intersection of 3 dual carriageways and 1 bi-drectional road (fullsize view)"
  [e5c6b7e5]: ../../images/intersection-modeling/4way_3dual_carriageways_and_bidir_err.png "Not recommended drawing of the intersection of 3 dual carriageways and 1 bi-drectional road (fullsize view)"

### Intersection between two dual-carriageways and two bi-directional roads

On a four-way intersection where there are two dual-carriageways changing to a bi-directional highway, form a  **`#`** at the intersection then merge both the dual-carriageways after the crossing.

| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][9099d2d8]][9099d2d8] | [ ![][057cf80b]][057cf80b] |

  [9099d2d8]: ../../images/intersection-modeling/4way_2dual_carriageways_and_2bidir.png "Intersection between two dual carriageways and two bidirectional road (fullsize view)"
  [057cf80b]: ../../images/intersection-modeling/4way_2dual_carriageways_and_2bidir_bowtie.png "1"

---
title: Modeling Circular Junctions
---

A **roundabout** is a type of circular junction where multiple roads meet and vehicles are directed around an island at the center of the junction in a one-way traffic flow.

![](../../images/intersection-modeling/roundabouts/roundabout_notviken.jpg)
<sup>Aerial view of [Notviken in Luleå](https://sv.wikipedia.org/wiki/Notviken). Wikipedia</sup>

> 💡 Studies by the Federal Highway Administration have found that roundabouts can increase traffic capacity by 30 to 50 percent compared to traditional intersections.

<sup> \*&nbsp;<https://www.wsdot.wa.gov/Safety/roundabouts/BasicFacts.htm></sup>

## Roundabout types

### Mini-roundabout

**Mini-roundabouts**, are smaller than typical roundabouts, have a _right of way_ and a _[traversable](https://wiki.openstreetmap.org/wiki/Traversable)_ center island. The center island can be a painted circle or a low dome but **must be fully traversable** by vehicles. They are also often replaced by stop signs at four-way intersections to slow traffic speeds and reduce accidents in residential neighborhoods that are not designed to accommodate larger vehicles. Vehicles are required to treat the center island as if it were a solid island and drive around it.

![Mini-roundabout](../../images/intersection-modeling/roundabouts/roundabout_mini_roundabout.jpg)

<sup>_by [Eamon Curry](https://www.flickr.com/photos/eamoncurry/) - <https://flic.kr/p/fpUthJ>_</sup>

Mini-roundabouts are sometimes grouped in pairs (a double mini-roundabout) or in "chains", simplifying navigation or otherwise awkward junctions.

![Mini-roundabout chain](../../images/intersection-modeling/roundabouts/roundabout_mini_roundabout_chain.jpg)

<sup>_**Double mini-roundabout, Lammy, Omagh**_</sup>

<sup>_Pictured along Brookmount Road. It is intersected by Tamlaght Road. © Copyright [Kenneth Allen](http://www.geograph.ie/profile/2282) and licensed for [reuse](http://www.geograph.ie/reuse.php?id=3062935) under [Creative Commons Licence](http://creativecommons.org/licenses/by-sa/2.0/)._</sup>

> 💡 In the UK – as well as other highway jurisdictions – the maximum size for a mini-roundabout is 28 meters ICD (inscribed circle diameter).

**How to map a mini-roundabout**

[![][72941a36]][72941a36]

<sup>_Mini-roundabout in OSM_</sup>

  [72941a36]: ../../images/intersection-modeling/roundabouts/roundabout_mapping_mini_roundabout.png "how to map a mini-roundabout"

Select the intersection node and add  **[highway][1108080d]**=**[mini_roundabout][11be223c]** tag. The default direction of a mini-roundabout is counterclockwise 🔄. Please specify the **[direction](https://wiki.openstreetmap.org/wiki/Key:direction)**=**\*** only if the flow of the traffic is in clockwise 🔁 direction.

As the wiki suggests, we mark mini-roundabouts at the place of the traversable center point. In the case of roundabouts with a traffic island in the center, if there is a _roundabout_ sign, tag it with **junction**=**roundabout** and **traffic_calming**=**island** tags on the node of the intersection, otherwise put only **traffic_calming**=**island** tag.

![][7c512a18]

<sup>_Small roundabout with traffic island by **[Elaine Nelson](https://www.flickr.com/photos/epersonae/)** - <https://flic.kr/p/8n4kXv>_</sup>

  [7c512a18]: ../../images/intersection-modeling/roundabouts/roundabout_small.jpg "small roundabout"

Mini-roundabouts are always have to be represented by a **node**. Alternatively, one can draw the roundabout as a circular line in the direction of traffic flow and tag it with  **highway=residential\|unclassified**, **oneway**=**yes** and **junction**=**roundabout** tags.

**Common Misconceptions**

What is not a mini-roundabout?

-   Traffic calming island in the center of a junction – **[traffic_calming](https://wiki.openstreetmap.org/wiki/Key:traffic_calming)**=**[island](https://wiki.openstreetmap.org/wiki/Tag:traffic_calming%3Disland)**
-   Turning circle – this is a circular feature with a traversable center point, which allows vehicles to turn around –  **[highway][1108080d]**=**[turning_circle][496a5a09]**
-   Turning loop – this has the same function as a turning circle but with non-traversable center point –  **[highway][1108080d]**=**[turning_loop][e1236adf]**
-   Smaller roundabout, but not a mini-roundabout. Treat it the same as a large roundabout, and for consistency put  **[junction][f14df547]**=**[roundabout][bca8053e]** tag on the node of the junction.

[1108080d]: https://wiki.openstreetmap.org/wiki/Key:highway
[e1236adf]: https://wiki.openstreetmap.org/wiki/Tag:highway%3Dturning_loop
[496a5a09]: https://wiki.openstreetmap.org/wiki/Tag:highway%3Dturning_circle
[bca8053e]: https://wiki.openstreetmap.org/wiki/Tag:junction%3Droundabout
[f14df547]: https://wiki.openstreetmap.org/wiki/Key:junction

See examples of mini-roundabouts in the [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Tag:highway%3Dmini_roundabout#Mini-roundabouts).

### Roundabout

A [roundabout](https://en.wikipedia.org/wiki/Roundabout) is a generally circular road [junction](https://wiki.openstreetmap.org/wiki/Junctions) where the traffic inside circle has right of way. These are tagged with **[junction][f14df547]**=**[roundabout](https://wiki.openstreetmap.org/wiki/Tag:junction%3Droundabout)** tag. This tag is only used for road intersections where traffic in the roundabout has right of way in the absence of a traffic signal.

[![roundabout][108eb915]][108eb915]
<sup>_Take a look at the [wireframe view][c134f465] of this roundabout_</sup>

  [108eb915]: ../../images/intersection-modeling/roundabouts/roundabout.png "roundabout"
  [c134f465]: ../../images/intersection-modeling/roundabouts/roundabout_wireframe.png "wireframe view"

**<a id="how-to-map-roundabout"></a>How to map a roundabout**

To indicate a roundabout — draw a closed line in the direction of the traffic flow, which aligns to satellite imagery just as one would while tracing a road. Tag the line with **[junction][f14df547]**=**[roundabout](https://wiki.openstreetmap.org/wiki/Tag:junction%3Droundabout)**  tag and the appropriate **highway**=**\*** tag.

Roundabouts are implied to be one-way roads, but you may specify this explicitly by adding **[oneway](https://wiki.openstreetmap.org/wiki/Key:oneway)**=**[yes](https://wiki.openstreetmap.org/wiki/Tag:oneway%3Dyes)** tag. Additionally the number of **[lanes](https://wiki.openstreetmap.org/wiki/Key:lanes)**=**\*** in the circle (_typically 2, where long vehicles will need to use both_) can also be tagged.

Connect all the highways which meets the roundabout based on traffic flows. If a dual carriageway shares traffic with the roundabout, connect each its direction (one arriving, one departing) separately to the respective exit and entrance nodes on the roundabout.

Don’t use the same node as entrance to and exit from a roundabout. Each road has to be connected with the roundabout in a separate node.

| ✅ **Recommended**  | ❌ **Not recommended** |
|---|---|
| [![][9ed94cdc]][9ed94cdc] | [![][5bfbde68]][5bfbde68] |

  [5bfbde68]: ../../images/intersection-modeling/roundabouts/roundabout_exits_incorrect.png
  [9ed94cdc]: ../../images/intersection-modeling/roundabouts/roundabout_exits_correct.png

When two roads share the same exit/entrance node connect them before the roundabout and not at the roundabout.

[![][8c17feb2]][8c17feb2]

  [8c17feb2]: ../../images/intersection-modeling/roundabouts/roundabout_pinch_ways.png

**Roundabout shapes**

Roundabouts are not necessarily circular in shape: there are roundabouts that are oval-shaped or D-shaped (with a straight segment – often created on a square whose one side is along an avenue).

[![][c4d4f134]][c4d4f134]

  [c4d4f134]: ../../images/intersection-modeling/roundabouts/roundabout_o_shape.png "O-shaped roundabout"

See examples of roundabouts in the [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Tag:junction%3Droundabout#Roundabouts).

### Traffic circle

A **traffic circle** is a type of intersection that directs both turning and through traffic onto a [one-way circular roadway](https://www.openstreetmap.org/user/daniel-j-h/diary/40101). Contrary to a roundabout, where entering traffic always yields to traffic already in the circle and merges in directly, the entrances to traffic circles are three-way intersections often controlled either by stop signs or traffic signals, but not in all cases.

![][bceeea1b]

  [bceeea1b]: ../../images/intersection-modeling/roundabouts/roundabout_traffic_circle.png "Traffic circle"

The size of circular junctions can vary from small to very large with several lanes. However, generally **<u> the circular junction should not contain a road network within itself</u>**. This means circular ring roads around a city are not circular junctions. To designate a circular junction use **[junction][f14df547]**=**[circular][d11d94d4]** tag.

  [d11d94d4]: https://wiki.openstreetmap.org/wiki/Tag:junction%3Dcircular

**How to map a circular junction**

To add a circular junction, use the same approach as you would for [drawing a roundabout](#how-to-map-roundabout). Draw a circle line and tag it according to the roadclass of connected roads. Mark all nodes that correspond to traffic lights or traffic signs that control traffic flow within the roundabout.

If a traffic circle or roundabout is bisected by further roads that use different parts of the circle, you may split the closed line into segments with similar tagging and add each segment to its respective route relation.

[![][8d6d5862]][8d6d5862]
<sup>_The Place Charles de Gaulle is the meeting point of twelve straight avenues, creating a large road junction in Paris, France._</sup>

  [8d6d5862]: ../../images/intersection-modeling/roundabouts/roundabout_traffic_circle_paris.png "Place Charles de Gaulle."

## Junctions that are not roundabouts

### Hamburger roundabout/throughabout/cut-through

In spite of their name, [Hamburger roundabouts](https://wiki.openstreetmap.org/wiki/Hamburger_roundabout), also known as [throughabout or cut-through](http://en.wikipedia.org/wiki/Roundabout#Hamburger_roundabout), are not roundabouts. In this situation the tag **[junction][f14df547]**=**[roundabout](https://wiki.openstreetmap.org/wiki/Tag:junction%3Droundabout)** has to be avoided..

|[![][2ff2d8eb]][2ff2d8eb]|[![][b421c5e4]][b421c5e4]|
|---|---|
|<sup>_A throughabout divided by double carriageway_</sup>|<sup>_A throughabout divided by bi-directional way_</sup>|

  [2ff2d8eb]: ../../images/intersection-modeling/roundabouts/roundabout_throughabout_kyiv.png
  [b421c5e4]: ../../images/intersection-modeling/roundabouts/roundabout_throughabout.png

### Turning circle

A Turning circle is a circular feature with a traversable center point, which allows vehicles to turn around – **[highway][1108080d]**=**[turning_circle][496a5a09]**

[![][86003e49]][86003e49]

  [86003e49]: ../../images/intersection-modeling/roundabouts/roundabout_turning_circle.png

### Turning loop

A turning loop is similar to a turning circle but with a non-traversable center point.

![](../../images/intersection-modeling/roundabouts/roundabout_turning_loop.jpg)

<sup>_Turning loop by [Tony Webster](https://www.flickr.com/photos/diversey/), <https://flic.kr/p/4aZCFB>_</sup>

The tag **[highway][1108080d]**=**[turning_loop][e1236adf]** is used for a node to indicate a widened area of a highway with a non-traversable island for turning around. These loops are often circular and located at the end of a road.

|[![][aaf28646]][aaf28646]|[![][41dbfb48]][41dbfb48]|
|---|---|
|<sup>_node with **highway**=**turning_loop** tag_</sup>|<sup>_circular way with **highway**=**residential**_</sup>|

  [41dbfb48]: ../../images/intersection-modeling/roundabouts/roundabout_turning_loop_circle.png
  [aaf28646]: ../../images/intersection-modeling/roundabouts/roundabout_turning_loop_node.png

### "Magic" roundabouts or ring junctions

"Magic roundabouts" direct traffic in both directions around the central island. In order to connect the inner and outer ring with the adjacent roads, small roundabouts or mini-roundabouts are used. Drivers on mini-roundabouts have the right of way, unlike those who are on the inner or outer ring of the magic roundabout. Each nodal element of such a structure, represented by a roundabout, can be considered as an independent intersection that is connected to the rest of the intersections (roundabouts) via link roads.

|[![][834623ed]][834623ed]|[![][bbc5e25f]][bbc5e25f]|
|---|---|
|<sup>_The [Swindon Magic Roundabout](https://en.wikipedia.org/wiki/Magic&#95;Roundabout&#95;&#40;Swindon&#41;)_</sup>|<sup>_The **Greenstead roundabout** in [Colchester, Essex](https://en.wikipedia.org/wiki/Colchester)._</sup>|

[![][8c1b9238]][8c1b9238]
<sup>_[Denham Roundabout](https://en.wikipedia.org/wiki/Denham_Roundabout)_</sup>

  [834623ed]: ../../images/intersection-modeling/roundabouts/roundabout_magic_swindon.png
  [bbc5e25f]: ../../images/intersection-modeling/roundabouts/roundabout_magic__colchester.png
  [8c1b9238]: ../../images/intersection-modeling/roundabouts/roundabout_magic_swindon_denham.png

## See also

-   [Wikipedia article about roundabouts](http://en.wikipedia.org/wiki/Roundabout)
-   [UK Highways Agency Design Manual for Roads and Bridges](http://www.standardsforhighways.co.uk/dmrb/vol6/section2/td1607.pdf) – Volume 6, Section 2, Part 3: Geometric Design of Roundabouts
-   [US Federal Highway Administration Safety Program - Technical Summary](http://safety.fhwa.dot.gov/intersection/roundabouts/fhwasa10006/) – Roundabouts
-   Wiki OpenStreetMap
    -   Mini-roundabouts (**[highway][1108080d]**=**[mini_roundabout][11be223c]**)
    -   Roundabouts (**[junction][f14df547]**=**[roundabout][bca8053e]**)
    -   Rotaries and traffic-circles (**[junction][f14df547]**=**[circular][d11d94d4]**)
    -   Turning circles (**[highway][1108080d]**=**[turning_circle][496a5a09]**)
    -   Turning loops (**[highway][1108080d]**=**[turning_loop][e1236adf]**)

[11be223c]: https://wiki.openstreetmap.org/wiki/Tag:highway%3Dmini_roundabout

---
title: Remodeling Dual-carriageways
---

![]({{site.baseurl}}/images/dual-carriageway/1200px-German_Autobahn_1936_1939.jpg)

_A German dual carriageway in the 1930s ([Wikipedia](https://upload.wikimedia.org/wikipedia/commons/thumb/b/bc/German_Autobahn_1936_1939.jpg/1200px-German_Autobahn_1936_1939.jpg))_

> A divided highway (also separated highway) is any highway where traffic flows are physically separated by a barrier (example : grass, concrete, steel), which prevents movements between said flows.
>
> [OpenStreetMap wiki](https://wiki.openstreetmap.org/wiki/Editing_Standards_and_Conventions#Divided_highways)

We oftentimes come across cases where a bi-directional highway should be mapped as a dual-carriageway to better represent what's on the ground. OpenStreetMap mappers have adopted different approaches to mapping dual-carriageways based on the source of data, local community best practices and personal preference.

Our basic rule of thumb are:

- Keep things simple, add complexity only when necessary.
- Dual-carriageway should have a physical barrier visible from imagery or a road marking that shows its illegal to pass on the other side.
- Enough length of the physical divider is present.
- During remapping, all other elements (for example, turn lanes, turn restrictions, route relation, etc.) associated to the road should be re-tagged based on remodelled road.

### Identifying highway separators from imagery

Satellite imagery is the common reference to identify the physical barriers present between highways. There are two types of separators identifiable in satellite imagery.

| Barrier type      | Satellite view                                               | Streetlevel view                                               |
| ----------------- | ------------------------------------------------------------ | -------------------------------------------------------------- |
| **Concrete pavement** - Is a reservation area which separates the traffic between two carriageways. These separators can be paved or are commonly used to place traffic sign boards or for decorative purposes like trees. | ![]({{site.baseurl}}/images/dual-carriageway/satellite1.png) | ![]({{site.baseurl}}/images/dual-carriageway/streetlevel2.png) |
| **Cement blocks** - Is a modular concrete or plastic blocks employed to separate between two carriageways.| ![]({{site.baseurl}}/images/dual-carriageway/satellite3.png) | ![]({{site.baseurl}}/images/dual-carriageway/streetlevel1.png) |

This guide distills best practices in identifying these road separators and improving road network in OpenStreetMap by re-mapping bi-directional highways to dual-carriageways under various scenarios of existing data.


## Mapping bi-directional highway to a dual-carriageway


### General approach

<!-- https://www.openstreetmap.org/#map=18/37.955426/-121.281075 -->

| Before                    | After                     |
| ------------------------- | ------------------------- |
| [![][4ae13b0b]][4ae13b0b] | [![][082fb704]][082fb704] |

[4ae13b0b]: {{site.baseurl}}/images/dual-carriageway/add-a-way-before.png "Click to enlarge"
[082fb704]: {{site.baseurl}}/images/dual-carriageway/add-a-way-after.png "Click to enlarge"

In the above example, physical barrier is present at East Weber Avenue from North Stanislaus to Aurora Street. This highway section should be modelled as dual-carriageway. As the highway don't have any special tags like turn lanes or turn restriction, re-mapping to a dual-carriageway is straightforward. There are two different ways to remap a bi-directional highway to a dual carriageway.

**Option 1**

1.  Select the bi-directional highway.
2.  Align the existing highway to one side of the dual-carriageway.
3.  Trace the other segment of the dual-carriageway.
4.  Copy the tags from the original highway to the newly created way.
5.  Add **`oneway=yes`** for both ways (mandatory).
6.  Make sure all the highways issues associated with remodelled road are fixed like - alignment based on Satellite imagery, crossing, overlapping or unconnected highways.

![]({{site.baseurl}}/images/dual-carriageway/simple-add-a-way.gif)

**Option 2**

<!-- ![]({{site.baseurl}}/images/dual-carriageway/parallel-way-icon.png) -->

1.  Align the existing highway to one side of the dual-carriageway.
2.  Select the original way.
3.  Use the **Make parallel copies of ways** - (<kbd>Shift</kbd>+<kbd>P</kbd>) to create parallel highways.
4.  Click the **Make parallel copies of ways** (<kbd>Shift</kbd>+<kbd>P</kbd>).
5.  Drag to create a new way parallel to the selected way. This copies all the tags from the reference way.
6.  Connect and align both ways to the road network. Use **Merge Nodes** (<kbd>M</kbd>) or **Join Node to Way** (<kbd>J</kbd>).
7.  Add **oneway=yes** to both ways.
8.  Reverse (<kbd>R</kbd>) way direction of the copied way.

![]({{site.baseurl}}/images/dual-carriageway/parallel-a-way.gif)

### When turn lanes are present

<!-- https://www.openstreetmap.org/#map=20/37.83716908954435/-122.30457356404747 -->

| Before                    | After                     |
| ------------------------- | ------------------------- |
| [![][a907d766]][a907d766] | [![][55088a6b]][55088a6b] |

[a907d766]: {{site.baseurl}}/images/dual-carriageway/turnlanes-before.png "Click to enlarge"
[55088a6b]: {{site.baseurl}}/images/dual-carriageway/turnlanes-after.png "Click to enlarge"

Powell street was mapped as a bi-directional road. Turn lanes were added later on as `turn:lanes:forward` and `turn:lanes:backward`. When re-mapping as dual-carriageway, we will change the `turn:lanes:forward` and `turn:lanes:backward` to `turn:lanes`. To visualize and edit turn lanes, we will use the [Lanes and road attributes](https://josm.openstreetmap.de/wiki/Styles) map style and the [Turnlanes tagging](https://github.com/JOSM/turnlanes-tagging) plugin in JOSM. Check our guide on how to [activate the style and plugin]({{site.baseurl}}/mapping-for-navigation/adding-turn-lanes/#pre-requirements-for-mapping-a-turn-lane-in-josm) in JOSM.

<!-- Should we add instructions for activating paint style and plugin? -->

1.  Change the bi-directional highway to a dual-carriageway using the **Make parallel copies of ways**
    (<kbd>Shift</kbd>+<kbd>P</kbd>). ![]({{site.baseurl}}/images/dual-carriageway/turnlanes-make-dual.gif)
2.  Remove `turn:lanes:\**` added before. ![]({{site.baseurl}}/images/dual-carriageway/turnlanes-delete-tags.gif)
3.  Add the `oneway=yes` tag. Reverse (<kbd>R</kbd>) the way direction to follow the traffic flow.
    ![]({{site.baseurl}}/images/dual-carriageway/turnlanes-oneway.gif)
4.  Select the highway that needs turn lanes update. In this example, we will add `turn:lanes=left||**`.
    ![]({{site.baseurl}}/images/dual-carriageway/turnlanes-leftpipepipe.png)
5.  In the menu, click **Data** > **Turn lanes tagging - editor** (<kbd>Cmd</kbd>+<kbd>T</kbd>) to activate the
    **Turn lanes editor** dialog. ![]({{site.baseurl}}/images/dual-carriageway/turnlanes-editor.gif)
6.  Use **Turn lanes editor** dialog to specify _Number of lanes_ and `turn:lanes` directions. Use the satellite imagery
    for the reference. ![]({{site.baseurl}}/images/dual-carriageway/turnlanes-addturnlanes.gif)
7.  Add the turn-lanes for all the other highways.

### When turn restrictions are present

<!-- https://www.openstreetmap.org/edit?editor=remote#map=18/26.06462/-80.25637 -->

| Before                    | After                     |
| ------------------------- | ------------------------- |
| [![][f132e206]][f132e206] | [![][07d20292]][07d20292] |

[f132e206]: {{site.baseurl}}/images/dual-carriageway/tr-before.png "Click to enlarge"
[07d20292]: {{site.baseurl}}/images/dual-carriageway/tr-after.png "Click to enlarge"

Taking a U-turn along Griffin Road is illegal. Griffin Road was mapped as bi-directional road with a `no_u_turn` restriction relation. After re-mapping as dual-carriageway, we need to make sure that the relation have the correct members and roles.

1.  Create the dual-carriageway by using the **Make parallel copies of ways** (<kbd>Shift</kbd>+<kbd>P</kbd>). Make sure all relevant tags are copied to the other way (i.e. **oneway=yes**). ![]({{site.baseurl}}/images/dual-carriageway/tr-make-dual.gif)
2.  Verify the turn-restrictions from street-level photos (i.e. [Mapillary plugin](https://blog.mapillary.com/update/2015/06/25/josm-mapillary.html)
    or OpenStreetCam plugin) in JOSM. ![]({{site.baseurl}}/images/dual-carriageway/tr-mapillary.gif)
3.  Edit the members of the turn-restriction relation. In this case, we make the recently created
    `highway=tertiary` as the new **`via`** and the `highway=primary` highway going east as the new **`to`** member.
4.  Select the relation in the list. In the **Relations** dialog, click the **Call relation editor for selected relation**
    to open the **Relation editor**. ![]({{site.baseurl}}/images/dual-carriageway/tr-rel-editor.gif)
5.  Delete the existing **`to`** and **`via`** members by selecting them in the **Members**. Click the
    **Remove the currently selected members from this relation** (<kbd>⌥</kbd>+<kbd>⌦</kbd>) to delete. ![]({{site.baseurl}}/images/dual-carriageway/tr-rel-delete-members.gif)
6.  Add the new members by selecting in the main map view to show in **Selection**.
    Click **Add all object selected ...** to include them in the relation. ![]({{site.baseurl}}/images/dual-carriageway/tr-rel-add-members.gif)
7.  In the **Members** dialog, add the roles. Once completed, click **OK**. ![]({{site.baseurl}}/images/dual-carriageway/tr-rel-add-roles.gif)

### When route relations are present

Route relation describes a predetermined route for different type of transport like state routes, bus routes, bicycle routes and many more ([OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Relation:route)).  These are oftentimes long and affects many feature along the route.

Before re-mapping any highway as dual-carriageway, check the tags and relations the highway is part of.

#### Check data for tags/relations

- Select the highway segment which needs remodeling as dual-carriageway and check the tags/relations highway contains.

![]({{site.baseurl}}/images/dual-carriageway/tags-relations.png)
<br>*Highway with a route relation*

- If the selected highway contains route/bus relations, download all the members of the relation.
  - **Right Click** on the relation.
  - Select **Download Members** from the options to download all the members which are part of selected relation.
![]({{site.baseurl}}/images/dual-carriageway/rel-download-members.png)

- Once all the members of relation are downloaded, extend the downloaded area around the intersections where re-mapping is required.
![]({{site.baseurl}}/images/dual-carriageway/remapping-section.png)

#### Re-mapping to dual-carriageway

- Change the bi-directional highway to a dual-carriageway using the **Make parallel copies of ways** (<kbd>Shift</kbd>+<kbd>P</kbd>).

<!-- https://www.openstreetmap.org/#map=19/36.11413/-115.06414 -->

| Before                                                            | After                                                            |
| ----------------------------------------------------------------- | ---------------------------------------------------------------- |
| ![]({{site.baseurl}}/images/dual-carriageway/rel-dual-before.png) | ![]({{site.baseurl}}/images/dual-carriageway/rel-dual-after.png) |

#### Fixing members of route relation after re-mapping

The re-mapping added new segments which should be part of the existing relation. All members of the relation should be connected and not broken in the middle.

**Examine the relation**

- Select the relation and inspect the start/end and the missing members in the middle.
  - **Right Click** on the highway segment with relation and select **Select Relation** from the options. This will select the relation and will be able to visualize the missing members in the relation which are breaking the continuity.

![]({{site.baseurl}}/images/dual-carriageway/rel-select-relation.png)

- Zoom out in the map view of Data Layer to see the selected relation.
- The highlighted pink segments are all the members which are part of the relation and all the segments in the middle are missing members of the relation.

![]({{site.baseurl}}/images/dual-carriageway/rel-missing-members.png)

**JOSM setup to fix relation**

- After identifying the missing members in the relation, download the area around the around the missing members to help in better relation fixing.
- Download [Relation Toolbox](https://wiki.openstreetmap.org/wiki/JOSM/Plugins/Relation_Toolbox) plugin which helps in interfacing with relation members.

![]({{site.baseurl}}/images/dual-carriageway/relation-toolbox.png)

**Add members to relation**

- In case of multiple relation, keep note of the relation `ref` and `name` to make sure members are added to right relation.
- Adding members
  - Select relation in Relation Toolbox to which new members to be added.
    ![]({{site.baseurl}}/images/dual-carriageway/rel-toolbox1.gif)
  - Select the above identified missing highway segments **one at a time** and click ➕ to add it into selected relation. Yellow halo around the highway indicated it to be part of select relation.
    ![]({{site.baseurl}}/images/dual-carriageway/rel-toolbox2.gif)
  - Follow the above step until you all the missing segments identified.
- After adding all missing members, select the relation and check if the there any any missing pieces.
- Completely connected relation.
  ![]({{site.baseurl}}/images/dual-carriageway/complete-relation.png)
- If there are more than one relation, make sure to follow the above steps by downloading each relation members and adding members to the right relation.

<!-- Need to add how to add member roles steps. Looking for example. -->

## Mapping crossroads

Dual-carriageway crossroads are important to provide turns where there are available turns in longer stretches of highways. If these roads are left unmapped the routing engine often recommends longer routes instead of using the crossroads to reach destination faster.

Crossroads found in areas that is not a intersection serves as a channel to take a U-turn or to connect to a nearby highway.

**Common type of crossroad**

|**With/without lane indications** - This type of crossroads are not connected to any other highway but acts as turning channel for drivers to make U-Turn. | ![]({{site.baseurl}}/images/dual-carriageway/cross-road1.png) ![]({{site.baseurl}}/images/dual-carriageway/cross-road2.png)|
**With/without directional lane bays** - This type of crossroads are often connected to service roads and have traffic island to separate the similar traffic flow from opposite direction. | ![]({{site.baseurl}}/images/dual-carriageway/cross-road-3.png) |

#### Mapping crossroads with/without lane indications

- Trace the road based on satellite imagery (refer to [Mapping roads and paths](https://www.mapbox.com/mapping/mapping-common-features/#tracing-roads) guide).
- Tagging of crossroad must follow the `*_link` of the highway it is connects.

  **Example** - If main highway is `highway=secondary`, the crossroad should be tagged with `highway=secondary_link`.

<!-- https://www.openstreetmap.org/#map=19/36.07452/-115.04567 -->

| Before                                                               | After                                                               |
| -------------------------------------------------------------------- | ------------------------------------------------------------------- |
| ![]({{site.baseurl}}/images/dual-carriageway/cross-road1-before.png) | ![]({{site.baseurl}}/images/dual-carriageway/cross-road1-after.png) |

#### Mapping crossroads with directional lane bays

- Trace the road based on satellite imagery.
- Directional lane bay crossroads must be oneway.
- Tagging of crossroad must follow the `*_link` of the highway it is connects.

  **Example** - If main highway is `highway=secondary`, the crossroad should be tagged with `highway=secondary_link`.

<!-- https://www.openstreetmap.org/#map=19/36.14601/-115.24267 -->

| Before                                                               | After                                                               |
| -------------------------------------------------------------------- | ------------------------------------------------------------------- |
| ![]({{site.baseurl}}/images/dual-carriageway/cross-road2-before.png) | ![]({{site.baseurl}}/images/dual-carriageway/cross-road2-after.png) |

## See also

- [Mapping Roads and paths](https://www.mapbox.com/mapping/mapping-common-features/#roads-and-paths)
- [Intersection Modelling]({{site.baseurl}}/mapping-for-navigation/modeling-intersections-for-map-navigation/)
- [Modeling Circular Junctions]({{site.baseurl}}/mapping-for-navigation/circular-junctions/)