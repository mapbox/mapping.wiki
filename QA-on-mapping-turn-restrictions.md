During turn restrictions mapping in various cities, we have come across certain special cases where we need to pay more attention while mapping. These cases are noted down here for your reference.

----

# Be cautious when you come across these turn restrictions

**1. Restrictions on Red**

Be careful with interpreting signage and always verify Mapillary signage overlay with the image and the kind of restriction. The image below shows a sign for no free right that Mapillary interpreted as `no-right-turn`. This is NOT a turn restriction. If you are not sure, consult the community before mapping. 
<br><img width="232" alt="screenshot 2016-04-26 21 39 06" src="https://cloud.githubusercontent.com/assets/126868/14825399/67567b40-0bf7-11e6-9b61-dc875160ccc1.png">

A similar restriction found in Canada depicts that **left turn** cannot be taken when the signal is red, otherwise it is permitted to turn left. We are **not** adding such turn restrictions.

![no_right_turn_on_red_sign](https://cloud.githubusercontent.com/assets/4470913/17021102/28acf658-4f63-11e6-8266-b380071706c4.jpeg)
_Picture by Share Bear - Own work - [Public Domain](https://commons.wikimedia.org/w/index.php?curid=8626974)_

**2. Location and bearing of Mapillary Signage overlay**

The location and bearing of the Mapillary photo is not reliable and is prone to usual GPS errors. Cross check the photograph with the map to confirm you are looking at the intersection from the correct bearing. This photograph is facing the reverse of actual heading.
<br><img width="835" alt="screenshot 2016-04-27 12 28 12" src="https://cloud.githubusercontent.com/assets/126868/14844241/91873ce8-0c73-11e6-9785-a591f8534f89.png">

**3. Single restriction per image detection**

Mapillary will detect only one sign type per image. Lookout for multiple restrictions in the image<br>
<img width="178" alt="screenshot 2016-04-27 17 49 34" src="https://cloud.githubusercontent.com/assets/126868/14851913/a6235e66-0ca0-11e6-8180-366006e7fc7b.png">

**4.  Careful with Turn restrictions plugin in JOSM**

Sometimes the **Turn restictions plugin** does not detect the correct signs i.e. even though it's a `no-right-turn`, the plugin detects it as `no-left-turn`. So be extra sure before adding the restriction
![turn_restrictions_plugin_bug](https://cloud.githubusercontent.com/assets/4470913/15529626/4f438044-226c-11e6-919e-02481acb5ad1.gif)

**5. Advantage of previous/next images**

There might be an offset in the Mapillary images, that is the image may appear after/before the actual location. It is ideal to inspect the previous and next images and also look for road names and other clues from the satellite imagery to verify it's exact location and bearing.
![offset_mapillary](https://cloud.githubusercontent.com/assets/4470913/15539155/712f0296-229e-11e6-8675-fecc95f4be51.png)

**6. Temporary turn restrictions**

When the roads are in construction or under repair, you might see temporary turn restrictions placed similar to shown in the below image. We are not adding temporary turn restrictions.
![pjimage](https://cloud.githubusercontent.com/assets/8921295/17290390/d8808ac2-57fb-11e6-8816-d681033e2a8f.jpg)



**7. Restriction-ahead warnings**

In the below image, there is a no_left_turn sign board as detected from the Mapillary image. This sign board means that there is a ```no_turn_restriction``` ahead. But this signage itself is **not** a turn restriction, so we do not map this.
[![screenshot 2016-07-26 15 31 15](https://cloud.githubusercontent.com/assets/8921295/17133998/03bf2e10-5346-11e6-949f-dcd4f554560b.png)](https://cloud.githubusercontent.com/assets/8921295/17133964/e83159fc-5345-11e6-935a-5b535390f730.jpg)


# Different conventions for turn restrictions in different countries

## Canada

**Case:1**

The image below shows two signages, the first one is in French and translates to 'Wait for arrow to turn left' and the second one is a `no_u_turn`. In such cases, we ignore the the first signage and go ahead mapping `no_u_turn`.

[![screenshot 2016-07-26 14 34 36](https://cloud.githubusercontent.com/assets/8921295/17132558/efc2a398-533f-11e6-93d7-7dc0e87978ae.png)](https://d1cuyjsrcm0gby.cloudfront.net/4ZA3OT0nHoDQ7F7JILG-pg/thumb-2048.jpg)


**Case:2**


In the below image, the first board for ```no_left_turn``` says Monday to Friday 8am-10am and 3pm-7pm (Lun-Ven 8h-10h,15h-19h in French). The second board is a ```no_u_turn``` **except authorized vehicles**. In this case, first one would be a conditional turn restriction; second, an absolute ```no_u_turn``` turn restriction.

[![screenshot 2016-07-26 14 48 15](https://cloud.githubusercontent.com/assets/8921295/17132580/093ab860-5340-11e6-9863-ffe150f7c8c8.png)](https://d1cuyjsrcm0gby.cloudfront.net/IYi6WjwOQDnPW1HTTGyh8A/thumb-2048.jpg)

**Case:3**

The below image indicates that all the drivers (no matter the lane they are on) must follow this/these direction(s) at the intersection. This means that the driver needs to only turn right/left on the days mentioned in the sign and during that duration of the day.

![image](https://cloud.githubusercontent.com/assets/3423533/17128539/0b5166e0-532b-11e6-96e6-69d21603f183.png)

**Syntax to be used:** `restriction:conditional=only_right_turn @ (Mo-Fr 07:00-09:00,16:00-18:00)`

## Germany

In Germany, instead of signages to prohibit turns, the signages describe the legally allowed turns at the junction. Hence a signage for a no right turn will indicate only turns for left and straight.

![screen shot 2016-08-17 at 4 12 05 pm](https://cloud.githubusercontent.com/assets/11845908/17733853/568ce2b6-6496-11e6-8665-8983fe1c94db.png)

_An example of a `restriction=no_right_turn` traffic sign in Germany_

### Turn restriction signs of Germany and what it means:

![screen shot 2016-08-17 at 4 27 33 pm](https://cloud.githubusercontent.com/assets/11845908/17734070/a6125f5e-6497-11e6-8d70-d55248e938ec.png)

*Courtesy: [German wiki](http://wiki.openstreetmap.org/wiki/DE:Relation:restriction)*



