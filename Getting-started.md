# Getting Started

## Installing the Plugin

If you would like to build the plugin yourself, see [[Building]].

Otherwise, a precompiled installer can be obtained here:  [[http://demo.pelicanmapping.com/rmweb/GodziWebControl.msi]].

## Creating your first 3D globe powered webpage

**NOTE:** The _examples_ folder contains several examples demonstrating key features.  Much of the following code it taken from the included examples.

### Step 1: initializing the map control

The following code snippet demonstrates the necessary steps to initialize the map control on a page:

    <html>
    <head>
    
    <style type="text/css">
    #map_div     
    { 
      width:100%;
      height:100%;
    }
    </style>
    
    <script src="../api/jquery-1.5.2.min.js" type="text/javascript"></script>
    <script src="../api/jquery.json-2.2.min.js" type="text/javascript"></script>
    <script src="../api/PluginManagement.js" type="text/javascript"></script>
    <script src="../api/BrowserDetect.js" type = "text/javascript"></script>
    <script src="../api/Common.js" type="text/javascript"> </script>
    <script src="../api/Color.js" type="text/javascript"> </script>
    <script src="../api/Location.js" type="text/javascript"></script>
    <script src="../api/Orientation.js" type="text/javascript"></script>
    <script src="../api/Scale.js" type="text/javascript"></script>
    <script src="../api/Map.js" type="text/javascript"> </script>
    
    <script type="text/javascript">
    function initialize()
    {
      map = new Map('mapcontrol');
    }
    </script>
    
    </head>
    
    <body onload="initialize()">
    
    <div id="map_div">
      <script type="text/javascript">
        Map.embed("map_div", "mapcontrol", "application/godzi", "CLSID:5F41CFDD-D29D-4CA8-B37D-6F64F28E12EA");
      </script>
    </div>
    
    </body>
    </html>

At this point you should have an empty (solid black) map control.  We haven't loaded a map yet, so nothing should be displayed.  In the example above we used styles to set the control div's width and height to 100%.  This can be styled however is needed for your page.  Also, the map control's background color can be changed with the following javascript call:

    map.setBackColor(new Color(0.0, 0.1, 0.4, 1.0));

### Step 2: loading a map 

The plugin is built on the osgEarth toolkit, so osgEarth's .earth file format is used for creating your base map.  For a primer on creating .earth files see: [Creating Maps](http://osgearth.org/wiki/CreatingMaps) on the osgEarth website.

Loading a map is simple, and is accomplished with the following line of javascript code:

    map.setMapFile("http://live.pelicanmapping.com/readymap/maps/public/Landsat.earth");

### Step 3: displaying the sky

Adding the sky to your scene is optional, but the effect is nice.  To add the sky, simply add the following javascript line to your initialization function after you have loaded a map:

    map.showSky();

To set the date and time represented by the sky and it's light, use the following javascript call:

    map.setSkyDateTime(year, month, day, time);

where _year_, _month_, and _date_ are integers, and _time_ is a floating point number representing a UTC time.