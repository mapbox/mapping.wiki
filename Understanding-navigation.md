Navigation is a service which helps people to get from one place to another by using the best route. For a proper navigation system to work it should have two important components, routing and guidance. In general it seems to be the same, but their functionality is completely different. Routing is used specifically for finding a path, and guidance is describing it in the form of a human-readable list of instructions.

The navigation part looks at the road network as a form of connections and an expected travel time along the segments in between. In this part, turn restrictions, the shape of the road, or even traffic signals can influence the navigation. Everything that modifies the expected travel time along a road influences the navigation.

### Routing
Routing is used to **find an optimum path in a map**. For determining the optimum path in a map, there are key OSM tags which are used for developing robust routing engines using OpenStreetMap data, such as the `type=restriction`, which prohibits the access to certain kinds of turns at junctions, `maxspeed=*`, which defines the default-speed to be followed in the path and so on.

The most important attributes required to provide the optimum route using OpenStreetMap data are:

**1. Road types**

The way types are considered according to their order of importance. The general order of importance for way types are:

``` xml
highway=motorway	
highway=motorway_link	
highway=trunk
highway=trunk_link	
highway=primary	
highway=primary_link		
highway=secondary
highway=secondary_link		
highway=residential		
highway=residential_link	
highway=service	
highway=tertiary	
highway=tertiary_link	
highway=road	
highway=track	
highway=unclassified	
highway=undefined	
highway=unknown	
highway=living_street	
highway=private	
highway=footway	
highway=pedestrian	
highway=steps	
highway=bridleway	
highway=construction	
highway=cycleway	
highway=path		
highway=bus_guideway	
route=ferry
```

**2. Maxspeed limits**

The maxspeed=* tag is used to define the maximum legal speed limit for general traffic on a particular road, railway or waterway. The max speed values will be interpreted as kilometers per hour by default. The `maxspeed=*` is an important part of routing as it is used in determining the shortest time taken by a specific route to reach a destination. In case of two routes, the one with the shortest time take(higher maxspeed) and shortest distance will be the optimum route.

**3. Turn-Restrictions**

`type=restriction` is the relation in OSM which is used to describe turn restrictions at junctions. The relation has a set of tags, e.g. `no_left_turn`, `no_right_turn`, `no_u_turn`, etc which describes the type of turn restriction. These are traffic signage at junctions and this information must be present on the map to find the best route by the routing engine while planning the journey.


**4. Access-Restrictions**

Apart from turn restrictions, there are access restrictions for different parts of highways. Some of these tags are `access=no`, `access=private` etc which will end up altering the route to be taken during the journey. For more information on the various kind of `access=*` tags take a look at [Key:access](http://wiki.openstreetmap.org/wiki/Key:access) and [Conditional restrictions](http://wiki.openstreetmap.org/wiki/Conditional_restrictions).

**5. Traffic signals**

Traffic signals such as: `highway=traffic_signals`, `highway=stop` or `barrier=toll_booth` as well as `traffic_calming=*` are considered during routing. The `type=restriction` more commonly referred to as **turn restrictions** are traffic signage which prohibits certain turns in intersections are also a crucial component of a great `routing` engine. 

**6. Other attributes**

Everything that modifies the expected travel time along a road influences the navigation. Considering this, there are some other tags apart from the above mentioned tags which play a significant role in routing. They are:
``` xml
  oneway=yes
  oneway=reversible
  junction=roundabout
  bridge=yes
  tunnel=yes
  surface=*
  access=*
```
### Guidance

Guidance is used in **guiding a person through the determined optimum path**. Once the routing algorithm determines the feasible optimum path, that route is converted into a set of human-readable instructions known as guidance. For proper guidance, there are some key OSM tags being used in OpenStreetMap, such as the `lanes=*` tag to count the number of lanes, `turn:lanes=*` tag to specify the lane to be chosen in the routing path and so on.

These tags also influence the travel times, such as lanes information which in the form of HOV lanes can both positively and negatively influence travel times, while turn lanes have an influence on the path finding and are one of the most vital components for proper guidance. Choosing the correct turn lane can have a big influence in navigation. In many cases, they only help to illustrate a turn better but other times, they are vitally important. In guidance, the aim is to provide a set of instructions, like keep right or keep left by describing the optimum route found by the routing algorithm to a driver. The goal is to find an unambiguous set of these instructions.

For example consider two turns, one to the left and the other one to the right following each other in close succession. The first segment offers two turn lanes to turn to the left. In this case it is irrelevant which turn lane one takes. After the left turn, the road offer a through lane on left and a turn to the right in the rightmost lane. Here taking the right most lane is crucial if one has an intention to turn right. At this point, the navigation system have to guide a driver to use the right most lane before hand to turn right.

![screen shot 2016-03-01 at 6 18 25 pm](https://cloud.githubusercontent.com/assets/8401827/13427460/3114c4fe-dfda-11e5-83a4-d71ba1e40879.png)

The most important attributes required to provide the better guidance using OpenStreetMap data are:
``` xml
lanes=*
turn:lanes=*
name=*
ref=*
relation:route
```
