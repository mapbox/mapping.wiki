
## JOSM Validator

The easiest way to [fix common mapping issues](https://github.com/mapbox/mapping/wiki/Fixing-Common-Mapping-issues) is to use the inbuilt validator in JOSM. All edits made in a session are automatically validated and a warning will be displayed before upload if any suspicious data is found.

![screenshot 2015-12-11 14 30 37](https://cloud.githubusercontent.com/assets/126868/11739757/c77832c0-a013-11e5-8568-c6dd6624e127.png)

#### Using the Validator tool

* Select the data you want validated and click the **Tick** ![tick](images/validator_button.png) button or 
press `Shift+V`. If no data is selected, the Validator will run the test to all the data in the active layer.
* A *Validation errors* layer will be added to your *Layers* to highlight features with errors.
* The *Validation Results* panel will display all the detected errors.  Select any of the detected errors to fix. You can right click an entry and zoom to the location if needed.

![using validator](images/validator_using.gif)

The **Validation Results** have several buttons activated to navigate and fix errors:
* **Select** – Select the objects of the selected error.
* **Lookup** – Looks up the selected primitives in the error list.
* **Validation** – Start validation process for current selection or all objects (when nothing selected).
* **Fix** – Fix an error (only when automatically fixable).
* **Ignore** – Ignore an error or a group of errors in future tests.

#### Customizing error detection

By default the validator checks against a wide range of [data issues](https://josm.openstreetmap.de/wiki/Help/Preferences/Validator), many of which may not be important or may contain false positives. You can customize the settings from **Preferences > Data Validator**

![validator settings](images/validator_settings.gif)


####See also
* [JOSM Validator](http://wiki.openstreetmap.org/wiki/JOSM/Validator)
* [LearnOSM Reviewing Data](http://learnosm.org/en/coordination/review/#data-validation)