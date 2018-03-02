### QGIS3

Current version of the plugin was migrated to support QGIS 3.0 by following this instruction: https://github.com/qgis/QGIS/wiki/Plugin-migration-to-QGIS-3

Getting started with PyCharm for QGIS3: http://spatialgalaxy.net/2018/02/13/quick-guide-to-getting-started-with-pyqgis3-on-windows/

### Development 

From Plugin Builder:

* Copy or link the entire directory containing your new plugin to the QGIS plugin directory (Unix: ~/.local/share/QGIS/QGIS3/profiles/default/python/plugins Windows: ~/AppData/Roaming/QGIS/QGIS3/profiles/default/python/plugins)
* Compile the resources file using Qt5 pyrcc5: pyrcc5 -o resources.py resources.qrc
* Run the tests (``make test``)
* Test the generated sources using make test (or run tests from your IDE) 
* Test the plugin by enabling it in the QGIS plugin manager 
* Customize it by editing the implementation file: ``qgis-earthengine-plugin.py``
* Modify your user interface by opening EarthEnginePlugin.ui in Qt Designer

* More information on QGIS plugin development: http://www.qgis.org/pyqgis-cookbook/index.html
