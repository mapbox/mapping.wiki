
## JOSM Validator

The **Validator** tool is core feature in JOSM that allows you to detect and fix errors in the data.  
After every editing session, always run the **Validator** to ensure that you don't upload wrong data in OSM.

### Loading the Validator preferences

* **Validator** preferences allows you to select specific errors you want the **Validator** to test.  By default 
it tests all errors.  If you are focused on editing specific features, select only the errors you want tested.
* Got to **Preferences > Data Validator**.

![validator settings](images/validator_settings.gif)

### Using the Validator tool

* Select the data you want validated and click the **Tick** ![tick](images/validator_button.png) button or 
press `Shift+V`. If no data is selected, the Validator will run the test to all the data in the active  layer.
* A **Validation errors** layer will be added to your **Layers** to highlight features with errors.
* The **Validation Results** panel will display all the detected errors.  Select any of the detected errors to fix.

![using validator](images/validator_using.gif)

The **Validation Results** have several buttons activated to navigate and fix errors:
* **Select** – Select the objects of the selected error.
* **Lookup** – Looks up the selected primitives in the error list.
* **Validation** – Start validation process for current selection or all objects (when nothing selected).
* **Fix** – Fix an error (only when automatically fixable).
* **Ignore** – Ignore an error or a group of errors in future tests.

### Types of errors

Displayed errors are categorized depending on the severity of the error:
* **errors** - critical errors to fix and should not be ignored. 
* **warnings** - important to fix, but, if you don't have further information about the error, 
they can be ignored.
* **other** - other errors.

For a list of errors detected by the **Validator** tool, check 
[JOSM's Validator preferences page](https://josm.openstreetmap.de/wiki/Help/Preferences/Validator).
For ways to fix errors, visit the [Fixing Common Mapping Issues page](https://github.com/mapbox/mapping/wiki/Fixing-Common-Mapping-issues)

**See also**
* [JOSM Validator](http://wiki.openstreetmap.org/wiki/JOSM/Validator)
* [LearnOSM Reviewing Data](http://learnosm.org/en/coordination/review/#data-validation)