**Introduction**

This plugin can be considered an upgrade of the already existing and very good photo2shape plugin (http://hub.qgis.org/projects/photo2shape), developed by Alexander Bruy. The Geotag and import photos plugin was developed by Alexander Bruy and funded/designed by Giovanni Manghi (NaturalGIS, http://www.naturalgis.pt/) and Lolita Bizzarri (Museo Regionale di Scienze Naturali della Valle d'Aosta, http://www.museoscienze.it/) to respond to a specific task: manage, display and analyze photos obtained from photo-trapping (http://en.wikipedia.org/wiki/Camera_trap) surveys of wildlife. This doesn't means that the plugin can't be used for other purposes as it is pretty flexible moreover the result of imported tagged and geo-tagged photos do integrate nicely with other QGIS tools.

**Requirements**

The tool is normal python plugin that can be installed trough the Quantum GIS plugin installer tool. The Geo-Tagging and Tagging capabilities rely on an external software called exiftool (http://www.sno.phy.queensu.ca/~phil/exiftool/), freely available for all platforms. On Ubuntu linux "exiftool" is available by installing the package libimage-exiftool-perl.