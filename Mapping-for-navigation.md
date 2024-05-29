## Introduction

The most basic use of a map is to find out where one is located. After that, one usually wants to use the map to find the best route to another location. On a [digital map](https://en.wikipedia.org/wiki/Digital_mapping), this is usually provided with [turn by turn navigation](https://en.wikipedia.org/wiki/Turn-by-turn_navigation) using a [navigation device](https://en.wikipedia.org/wiki/GPS_navigation_device).

![navigation_optimized](https://cloud.githubusercontent.com/assets/13744156/18119269/76493c6c-6f77-11e6-8c18-a1daf7845f0b.gif)
_Let the computer find the best route for you!_

### Components of map navigation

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

#### Navigation profile

The navigation profile accurately describes the preferred types of roads to take based on the mode of transport used. A walking profile will have a fairly constant walking speed on any type of road, while a car profile will have avery high traveling speed on a motorway and will be much slower on a residential road. This has a large influence on the route finder.

![screenshot_20160831-124644](https://cloud.githubusercontent.com/assets/8401827/18120537/b392baac-6f7d-11e6-9e36-480b3145c429.png)

*Different routing profiles: cars, walking, bicycle.*

#### Routing

[Routing](http://wiki.openstreetmap.org/wiki/Routing) is the process of selecting the best path in a network interconnected of roads on the map. Every road segment on the map has a traveling speed calculated based on various road factors, and the fastest and safest route is selected from all possible combinations.

![](https://farm4.staticflickr.com/3814/12241013316_df99a4ff83_o.png)<br>
_Finding the route between two points involves complex calculations on a [routing graph](https://www.mapbox.com/blog/smart-directions-with-osrm-graph-model/)_

The calculation of an accurate route depends on a variety of factors which are taken into account by the routing algorithm:

* Personal factors: fastest route, most scenic route, quietest route, shortest route, facilities needed, toll rates
* Vehicle factors: mode of transport, physical category of vehicle, optimum traveling speed, riding surface requirements, fueling requirements
* Route factors (static): classification of road, access restrictions, speed limits, turn restrictions, oneway rules, number of lanes
* Traffic factors (dynamic): traffic conditions, traffic signal cycle duration, weather conditions
* Riding surface factors: surface material, smoothness, barriers, speed breakers, road width, lane width, age

#### Guidance

![](https://cloud.githubusercontent.com/assets/12932279/16989362/402b3f44-4e94-11e6-8e8a-a60cf0b08705.png)
_A route is converted into a series of easy to follow instructions for the user_

Route guidance is used to lead a person through the determined path. Once the routing algorithm determines the best path, that route is converted into a set of human-readable instructions known as guidance. The guidance represents the street names, the turn lanes marked on the roads, exit numbers, and destinations shown on sign boards. Accurate and relevant guidance can greatly enhance the user experience of using the map for navigation.

### Navigating the future

Providing accurate navigation using maps is dependent on having detailed and updated data about the world. The world is transforming every second and the next generation of navigation will need to have the latest information about the world that will come from various sources.

#### Telemetry

<img width="798" alt="screenshot 2016-09-15 21 27 43" src="https://cloud.githubusercontent.com/assets/126868/18557117/46f4f328-7b8b-11e6-856d-c545e21c49ef.png">
_Telemetry traces of Strava users from [Strava Globalheatmap](http://labs.strava.com/heatmap/#14/-74.02871/40.70159/blue/both)_

Telemetry is the remote collection of data which can be physical, environmental or biological. Most internet and GPS enabled phones collect location and other environmental data and reports it to a central service that can aggregate the data to determine traffic conditions on a road. 


#### Forward facing cameras & Street-view

![untitled2](https://cloud.githubusercontent.com/assets/126868/18557457/a667474c-7b8c-11e6-844b-e308c650a8b1.gif)
_Crowdsourced streetview photographs from [narrow alleys in India using Mapillary](https://www.mapillary.com/app/?lat=23.018631999999997&lng=72.595325&z=17&pKey=4tjlrGmABA2sxmLLmAIq9Q&focus=photo)_

Street view images from dashcams, mounted cameras in vehicles using apps gives highly detailed 360° view of streets. This can help detect traffic signage, access restrictions, traffic signals, road markings to help add and confirm ground features into a map. Opensource street view photos include [Mapillary](https://www.mapillary.com/) and [OpenStreetView](http://openstreetview.com/).

#### Live Aerial & Drone Imagery

<img width="676" alt="screenshot 2016-09-15 21 34 33" src="https://cloud.githubusercontent.com/assets/126868/18557357/364ae05e-7b8c-11e6-81b4-dc9ff629c7a5.png"><br>
_High resolution imagery captured from [UAVs in Srilanka](https://blog.mapbox.com/sri-lanka-uav-survey-for-disaster-preparedness-c6ce3056fcb3)_

[Aerial imagery](https://en.wikipedia.org/wiki/Aerial_photography) using drones can capture the changing surface of the earth at a much higher resolution and lower cost compared to traditional satellite imagery that is expensive to acquire and are updated less frequently.

#### Machine learning and image recognition

![untitled2](https://cloud.githubusercontent.com/assets/126868/18557642/4fba4e8e-7b8d-11e6-85fb-c30092aac39b.gif)<br>
_Automatic image segmentation by [Mapillary](http://blog.mapillary.com/update/2016/05/19/austria.html)_

Advances in [machine learning](https://en.wikipedia.org/wiki/Machine_learning) opens up opportunities to automate manual tasks like [digitization of roads from satellite](http://stateofthemap.us/2016/skynet/) imagery and can accelerate the creation and maintenance of map data.

---
## Modeling Roads for Map Navigation
---

A navigation map is influenced by several road characteristics, such as the turn restrictions, improper way of road tracing and road classification. The most important ones among those are:

#### Road geometry
Roads are the main features that are used for rendering a route in all navigational applications. Correct road mapping leads not only to the well-looking map but also to better  navigation experience. With the change in the shape of the traced road, the distance covered will be altered which affects the route. The common approach for road mapping is to trace roads following the center-line from satellite imagery.

![road_with_two_lanes](https://cloud.githubusercontent.com/assets/369696/13230189/1bc4b308-d9ad-11e5-88b7-f85fcd290926.png)

*Roads on satellite imagery*

#### Road connectivity / topology:
If you want to travel from point A to point E as shown in the below image, you can either travel from `A to B, B to C and then C to E` or `A to B, B to D and then D to E`.

![screen shot 2016-08-30 at 6 51 58 pm](https://cloud.githubusercontent.com/assets/8401827/18090553/e4e4eabc-6ee2-11e6-9908-8c9064c833af.png)

But, if you have a restriction to enter D from A, the only possible route will be `A to B, B to C and then C to E`. This is where connectivity plays a major role in deciding the final route.

#### Road attributes / properties:
If `A to C` is a primary road which is crossing through a service road `B to D` and you want to travel from `A to E`, the navigation map comes up with the route traveling from `A to B, B to C and then C to E` and completely avoids `A to B, B to D and then D to E` because the travel on Primary road is much efficient than a narrow service road. This is how the attributes / properties with which the road is assigned with plays a crucial role in deciding the final route.
 
![screen shot 2016-08-30 at 8 30 14 pm](https://cloud.githubusercontent.com/assets/8401827/18094299/9d9f5454-6ef0-11e6-85de-4f74a43d5657.png)

### OpenStreetMap data model:

The OpenStreetMap data model consists of nodes, ways, relations, and tags. A detailed description of the data model can be found in the [The OpenStreetMap Data Model](https://github.com/mapbox/mapping/wiki/The%20OpenStreetMap%20Data%20Model) guide.

Navigation data is similarly a combination of nodes, ways, relations, and tags. Some of the examples are illustrated below:

#### Examples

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

### Tracing roads

Before tracing, we need to inspect the start and endpoints of the road segment. We need to identify the road direction, general numbers of lanes and the places where there are extra lanes. Based on this we choose our strategy for tracing.

We are not able to draw a road on its center line,  especially if roads join/fork or the number of lanes change. Imagine two roads which join: how would you draw the OSM-way around the point where the roads join?

  ![center_line](https://wiki.openstreetmap.org/w/images/4/47/Lane_Placement_2.png)

  _Center line tracing_

  ![main_direction](https://wiki.openstreetmap.org/w/images/e/e4/Lane_Placement_3.png)

  _Tracing based on road direction_
  
#### Tracing roads with more than two lanes

There are two cases:
- Dual carriageway roads

  ![dual_carriageway_road](https://cloud.githubusercontent.com/assets/369696/13230427/fe21579c-d9ad-11e5-86ba-38107d469c54.png)

These are bidirectional roads which have a physical separation between the lanes in both the directions. Both the ways will be counted for lanes and will be tagged with `lanes=*`. Dual carriageways are always `oneway` roads.

![motorway](https://cloud.githubusercontent.com/assets/369696/13231932/5b417e00-d9b5-11e5-854e-dbed2d209d7c.png)
*Placement of nodes of the lines in each direction, opposite to each other*

- Roads which carry traffic in both directions (Bidirectional roads)

  ![bidirectional_road](https://cloud.githubusercontent.com/assets/369696/13230341/9f9db6c0-d9ad-11e5-9f5d-53dd80b40f67.png)
*Road carrying traffic in both directions*

## Road Features Mapping Guide

### Routing features
These are features that help the routing engine find the safest and fastest route between two points.


#### 1. Functional Road Class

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

#### 2. Oneways

* `oneway=yes`
* [OSM Wiki](http://wiki.openstreetmap.org/wiki/Key:oneway)

Oneways generally refer to road segments which allow traffic in only one direction. There are also streets which have oneway characteristics for only on certain times of the day to regulate traffic.

![screen shot 2016-08-29 at 5 47 47 pm](https://cloud.githubusercontent.com/assets/13744156/18051463/5fdc162c-6e12-11e6-8984-c48da11bf73f.png)

*`oneway=yes` shown in Mapillary*

The best source of mapping oneways are again street level photos.

[San Francisco](https://www.openstreetmap.org/#map=12/37.7574/-122.4845) is one area which has been well mapped for oneways in OpenStreetMap. This [overpass query](http://overpass-turbo.eu/s/i50) can be used to extract oneways from OpenStreetMap data.

#### 3. Turn-Restrictions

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

#### 4. Speed limits

* `maxspeed=60` or `maxpseed=40 mph`
* [OSM Wiki](http://wiki.openstreetmap.org/wiki/Key:maxspeed)

The `maxspeed=*` tag defines the maximum legal speed limit for general traffic on a particular road, railway or waterway. The max speed values will be interpreted as kilometers per hour by default. The `maxspeed=*` is an important part of routing as it is used in determining the shortest time taken by a specific route to reach a destination. In the case of two routes, the one with the shortest time (higher maxspeed) and shortest distance will be considered as the optimum route.


![maxspeed](https://cloud.githubusercontent.com/assets/13744156/18046639/6602224c-6df6-11e6-8884-18a58bf4835a.jpg)

*Maxspeed sign shown in Mapillary*

The main data sources for detecting maxspeed signs are: [street view photos](https://www.mapbox.com/blog/mapillary-mapping/), [wikipedia](https://en.wikipedia.org/wiki/Speed_limits_in_Canada), [DOT documents](http://www.qld.gov.au/transport/safety/rules/speed-limits/index.html).

The `maxspeed=*` data on OpenStreetMap (for example, in [London](https://www.openstreetmap.org/#map=14/51.5059/-0.1061)) in an area can be extracted by this [overpass query](http://overpass-turbo.eu/s/i4z).


#### 5. Access-Restrictions

* `access=*`
* [OSM Wiki](http://wiki.openstreetmap.org/wiki/Key:access)

Apart from turn restrictions, there are access restrictions for different parts of highways. Some of these tags are `access=no`, `access=private` etc which will end up altering the route to be taken during the journey. For more information on the various kinds of `access=*` tags take a look at [Key:access](http://wiki.openstreetmap.org/wiki/Key:access) and [Conditional restrictions](http://wiki.openstreetmap.org/wiki/Conditional_restrictions) and [access restrictions](http://wiki.openstreetmap.org/wiki/OpenStreetMap_tags_for_routing/Access-Restrictions)

![749px-mutcd_r5-7](https://cloud.githubusercontent.com/assets/13744156/18048743/b688e696-6e01-11e6-80ae-e65ce6743830.png)

*An `access=no` for non-motorized traffic, ends up altering the route for bicycle profiles, source: US MUTDC*

All the `access=private` tags on OpenStreetMap ways, which will not allow that segment of the way to be used in a route can be extracted from this [overpass query](http://overpass-turbo.eu/s/i4J). An example of well-mapped access restrictions in OpenStreetMap can be found in [London](https://www.openstreetmap.org/#map=13/51.5061/-0.1366).

The sources for mapping access restrictions in OpenStreetMap are: [street view photos](http://blog.mapillary.com/update/2016/05/24/use-mapillary-editing-OpenStreetMap.html), local mapping drives.

#### 6. Traffic signals

Traffic signals such as: `highway=traffic_signals`, `highway=stop` or `barrier=toll_booth` as well as `traffic_calming=*` are considered during routing. The `type=restriction` more commonly referred to as **turn restrictions** are traffic signage which prohibits certain turns in intersections are also a crucial part of a great `routing` engine. 

More details on mapping `traffic signals` for cars and pedestrians can be found in the [OpenStreetMap wiki](http://wiki.openstreetmap.org/wiki/Tag:highway%3Dtraffic_signals). 

Street view photos from Mapillary, local mapping drives using [OpenStreetMap tracker](http://wiki.openstreetmap.org/wiki/OpenStreetMapTracker_(Android)) can be used as sources to map traffic signals in OpenStreetMap.

![800px-led_traffic_lights](https://cloud.githubusercontent.com/assets/13744156/18049581/cc237796-6e06-11e6-8d51-b8d446b2c3dc.jpg)

*Traffic signal in a junction*

### Guidance features

#### 1. Exit & destination signs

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

##### Different tags for destinations:
* `destination` tag refers to the place that the way exiting from the freeway leads to.
* `destination:ref` is the reference of the roads directly ahead. 
* `destination:ref:to` is to specify the reference of a major highway ahead.
* `destination:street` refers to the main street the way exiting from the freeway leads to. 

An example of a place with good exit/destination coverage in OpenStreetMap is [Ottawa, Canada](http://www.openstreetmap.org/#map=11/45.4283/-75.8331). These overpass queries for [destination](http://overpass-turbo.eu/s/i61) and [exit numbers](http://overpass-turbo.eu/s/i78) can be used to extract exit/destination data from OpenStreetMap.

The [detailed guide](../adding-exit-and-destination-signs/) on adding exit and destination numbers can be followed for adding exit/destinations. This guide is specifically focused on North America (US/Canada) for now.

#### 2. Turn Lanes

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
