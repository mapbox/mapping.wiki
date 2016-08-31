> Hundreds of years ago, map makers mistakenly represented California as an island off the west coast of North America. Today’s digital cartographers wouldn’t dream of making such a huge mistake, but they’re not perfect either. As maps become more advanced and detailed, the technology to improve them also evolves"
 
                                                                    -BY SPENCER MICHELS

In the past people used to travel long destinations following paper maps for navigation but in today’s era of digital maps, the use of paper maps might seem a bit antiquated. Instead, they use Navigation devices which help people to travel from one place to another by using the best route in the form of spoken and visual instructions. The [Navigation map](https://en.wikipedia.org/wiki/Turn-by-turn_navigation) is a feature of [navigation devices](https://en.wikipedia.org/wiki/GPS_navigation_device), where directions for a selected route are continuously presented to the user. 

![navigation_optimized](https://cloud.githubusercontent.com/assets/13744156/18119269/76493c6c-6f77-11e6-8c18-a1daf7845f0b.gif)

*routing in San Francisco*

### Understanding navigation map:
Every navigation device is integrated with a display for representing navigation map, which acts as an interface for the device to interact with the user. It keeps the user up-to-date about the best route to the destination and is often updated according to changing factors such as traffic and road conditions. It typically uses an electronic voice to inform the user whether to turn left or right, the street name and how much distance to the turn and visualize it on the map.

For a navigation device to incorporate the above features it should have three important components, **navigation profiles, route calculations** and **guidance**. 

#### Navigation profile:

The route shown on the map is dependent on the mode of transportation i.e. cars, bicycles, and foot, which have different routes and hence different routing profiles. A routing profile describes whether we are supposed to route along a particular way, or over a particular location, and also how quickly we'll be traveling when we follow its instructions. This feeds into the system where the routing graph is created and thus influences the output routes.

![screenshot_20160831-124644](https://cloud.githubusercontent.com/assets/8401827/18120537/b392baac-6f7d-11e6-9e36-480b3145c429.png)

*Different routing profiles: cars, walking, bicycle in Sirius Android*

#### Route calculation:

Routing is the process of selecting the best optimum path in a network of roads. Everything that modifies the expected travel time along a road influences routing, such as the turn restrictions, which prohibits the access to certain kinds of turns at junctions; maximum speed allowed on a specific road, which defines the default-speed to be followed in the path and so on.

Overall the calculation of a particular route depends on a variety of factors which are taken into account by the routing algorithm:

* Personal factors: fastest route, most scenic route, quietest route, shortest route, facilities requirement
* Vehicle factors: mode of transport, physical category of vehicle, optimum traveling speed, riding surface requirements, fueling requirements
* Route factors (static): classification of road, access restrictions, speed limits, turn restrictions, oneway rules, number of lanes
* Traffic factors (dynamic): traffic conditions, traffic signal cycle duration, weather conditions
* Riding surface factors: surface material, smoothness, barriers, speed breakers, road width, lane width, age

#### Guidance:
Guidance is used to lead a person through the determined optimum path. Once the routing algorithm determines the feasible optimum path, that route is converted into a set of human-readable instructions known as guidance. The guidance represents the street names, the turn lanes marked on the roads, exit numbers, and destinations represented on the sign boards of the roads. Unlike routing, guidance is a separate entity which does not alter the travel time.

### Future of navigation
The world we live tend to change every day and it is hard to track things that have been changed. The same applies to the navigation features because they change on a regular basis depending on the traffic flow. There might be a road construction happening, or a new road being constructed which affects the routing. Here comes the play for futuristic technologies like [updated satellite imagery](https://en.wikipedia.org/wiki/Satellite_imagery), [telemetry](https://en.wikipedia.org/wiki/Telemetry) and Forward facing cameras/streetviews which are defining the future of navigation.

#### Sensing the world for navigation
Every instrument is equipped with sensors, whose purpose is to detect events or changes in its environment, and then provide a corresponding output. The type of the sensors equipped will depend on the usage purposes and the output can be captured and analyzed for further information. For example:

##### Telemetry
Telemetry is the remote measurement or the remote collection of data which can be physical, environmental or biological. The telemetry data is collected with the help of GPS sensors equipped with the instruments like smart the mobile phones. It remotely captures the point data representing location, date and time. There are a lot of use cases for telemetry data but limiting its use cases to navigation it helps to identify the following:

 * **Turn Penalties:** The definition of optimum route is to identify the shortest route in the least possible time. Every destination has n-possible routes where there might be n-turns in which one turn takes more time to cross and the other takes lesser time to cross. The time taken to cross a turn is called *turn penalties* and we can calculate it using the telemetry data. Depending on this turn penalties, we can come up with the best route.
 * **Historic speed:** The travel speed of motor vehicles on highways roads varies depending on a variety of factors. For example, the speed of the vehicle on a rush hour will be different from the speed of the vehicle in non-rush hours, it may vary from weekdays to weekends due to the traffic conditions. This can be analyzed with the help of historic telemetry data collected and used in identifying the best routes for users.
* **Missing street:** Telemetry data also helps us to identify gaps in map data e.g. missing streets. If there are reasonable telemetry traces in an area highlighting people movement but without map data there is a high probability that it could be a missing street.

 * **Real-time:** 
   * Traffic conditions: This is the major use of telemetry where we can get the live traffic conditions and suggest another route where there is lesser traffic.
   * Incidents: If there is a traffic blockage due to an accident or temporary road construction, it can be identified through telemetry and suggest another route for the users.

##### Forward facing cameras/Streetview: 

Street view images from dashcams in cars mounted cameras in vehicles using apps gives highly detailed 360° view of streets. This, in turn, helps in detecting traffic signages, access restrictions, traffic signals, road markings to help add and validate ground features into a map. This is one of the most reliable ways to add navigation data to any map even for a remote mapper. [Google street view](https://en.wikipedia.org/wiki/Google_Street_View) is one of the well-known examples of street level photos. Opensource street view photos include [Mapillary](https://www.mapillary.com/) and [OpenStreetView](http://openstreetview.com/). These are generally in the form of mobile apps and uploads photos traces for a street from a camera mounts in vehicles. 

##### Satellite imagery

[Satellite imagery](https://en.wikipedia.org/wiki/Satellite_imagery) consists of images of Earth or other planets collected by satellites. Imaging satellites are operated by governments and businesses around the world. Satellite imaging companies sell images under a license which can be used to identify the changes made on the ground. Depending on the recentness and the resolution of the satellite imagery the advantages of it changes. Satellite imagery can be used for tracing roads, aligning existing road data, mapping lane guidance features, road markings and also in detection of missing streets and newly constructed streets.