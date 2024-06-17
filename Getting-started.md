To [get started editing OpenStreetMap using JOSM](https://www.mapbox.com/blog/making-the-most-josm/), set up your work environment with the tools you would need.

## Setting up an OpenStreetMap Account

1. Go to OpenStreetMap.org and create an account: [https://www.openstreetmap.org/user/new](https://www.openstreetmap.org/user/new).
2. **IMPORTANT** add a picture of yourself to your profile.
3. Add a profile description like below:

### Profile description

It is useful to include:

- The areas you are interested in mapping;
- A nice message that allows others to get in touch;
- Links to your homepage/twitter etc that allows people to follow you.

*(format in [Markdown]( http://en.wikipedia.org/wiki/Markdown))*

Here is a good example:

![image](https://github.com/mapbox/mapping/assets/78322165/ef15b4ee-eb39-439c-aeb4-50ede1cf2ca1)

## Installing JOSM

We are using the Java OpenStreetMap Editor (JOSM) for most tasks. Here's how to get set up.

**1. Download and install JRE**

JOSM requires the Java Runtime Environment - JRE. [Download and install JRE]( http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html).

**2. Download JOSM**

Go to the [JOSM website](https://josm.openstreetmap.de/wiki/Download) to download the `tested` version. Place it in a common location for applications on your operating system.

- OSX: `/Applications/`
- Windows: `C:\Program Files\`

**3. Open JOSM**

Open the JOSM application you downloaded with a double click.

If you want JOSM to use more memory and you're using [Linux](http://wiki.openstreetmap.org/wiki/JOSM/Linux) you can also run it with:

    ~$ java -Xmx1024M -DproxyHost=$PROXY -DproxyPort=8080 -jar josm-tested.jar

Once JOSM is up and running it looks like this. Go find the **Preferences** dialog, you'll need it for the next couple of steps. You can access it from under the light switch icon.

![image](https://github.com/mapbox/mapping/assets/78322165/81d6a7d6-63d7-4dde-9adc-aadad506cc92)

**4. Enable expert mode**

Open the **Preferences** dialog and enable **Expert mode**.

![image](https://github.com/mapbox/mapping/assets/78322165/56bb3a4a-b02b-4b66-9bbc-b40c65ee76b6)

**5. Add user and password**

Now it's time to connect to OpenStreetMap. Add the user name and password of the account you created on OpenStreetMap to JOSM.

![image](https://github.com/mapbox/mapping/assets/78322165/3edc92d0-88a9-456d-b16a-601cad6d1565)

Now you should be able to retrieve data from OpenStreetMap by clicking on the button with the green down arrow in the top left:

![f0858adc-b711-461f-beb9-2d3c5ec22900](https://github.com/mapbox/mapping/assets/78322165/bff6394f-5bb3-46b8-b7fb-e5be461a103d)

**6. Enable Remote Control**

Remote control allows you to launch JOSM directly from the map on OpenStreetMap.org. To enable Remote Control, check this box in the settings:

![image](https://github.com/mapbox/mapping/assets/78322165/651a66f2-5774-40c3-842d-a63227765d7c)

Also check the **Download objects to a new layer** option. Now you should be able to retrieve data directly starting on OpenStreetMap.org like this:

![484b8491-55a1-4064-82cd-7c7ed286dadf](https://github.com/mapbox/mapping/assets/78322165/286ee2ba-f894-46d0-9afe-8b856e164a4a)

**7. Increasing the allocated memory for JOSM**

By default JOSM is allocated with 247-1024 MB of memory depending on the operating system. When JOSM reaches its maximum handling limit it pops up an error highlighting `JOSM is out of memory`

![image](https://github.com/mapbox/mapping/assets/78322165/419085d4-590e-42d1-b5ba-3093136be92d)

To get rid of this error increase the default allocated memory for JOSM by following [these steps](https://gist.github.com/jothirnadh/00352fff58ce2628cc4f#supply-parameters). If you are not sure of fixing this, do contact someone from the data team.

## Using a gaming mouse

Using a gaming mouse can increase your productivity by assigning shortcuts to common mapping tasks. This section outlines the basic configuration to use a gaming mouse in JOSM.

**Systems:** Linux and Mac

**Equipment:** Razer Gaming mouse

**General guidelines:** Increase mouse speed in `System Preferences> Mouse` for Mac

**Example Feature**

**Buildings**

**Configure gaming mouse and keyboard**

1. Install Razer Naga config software: https://www.razerzone.com/synapse/
2. Create an account in razer ID: https://razer-id.razerzone.com/new
3. Build your profile using your email id
4. Configure the mouse:

**Common shortcuts essential to configure in your gaming mouse for buildings**: Enter, Extrude (`X`), building tracing (`B`), upload and download data to OSM (use the default keyboard shortcuts in your JOSM).

**Good to have**: Join and merge nodes/ways (`J` and `M`), select overlapping ways (`I`), join overlapping areas (`Shift + J`), Split objects (`Alt + X`)

**Note**: Pattern to follow in setting up your mouse:

**Left hand (shortcuts in the keyboard)**:

   * Upload

   * Select

   * Orthogonalize

   * Rotate

**Right hand (shortcuts in your mouse)**:

   * Enter

   * X

   * B

   * Merge two nodes(M)

   * Join node to way (N)

   * Select intersecting ways (I)

   * Join overlapping ways (shift+J)

 Configure any other shortcut according to the mapper choices.

**Note**: For mapping other features like roads and to fix task, create separate configurations with the shortcuts required only for those features.
