### Development 

From Plugin Builder:

* Copy or link the entire directory containing your new plugin to the QGIS plugin directory (~/.qgis2/python/plugins)
* Compile the resources file using pyrcc4: pyrcc4 -o resources.py resources.qrc
* Run the tests (``make test``)
* In your plugin directory, compile the resources file using pyrcc4 (simply run make if you have automake or use pb_tool) 
* Test the generated sources using make test (or run tests from your IDE) 
* Test the plugin by enabling it in the QGIS plugin manager 
* Customize it by editing the implementation file: ``qgis-earthengine-plugin.py``
* Modify your user interface by opening EarthEnginePlugin.ui in Qt Designer

* More information on QGIS plugin development: http://www.qgis.org/pyqgis-cookbook/index.html

