Welcome to the aframe-navigation wiki!


# What is this?

This is a system that allows people to create a navbar(nav) in A-Frame. This navbar can contain any aframe entities you would like to include.

Here are the components currently available:

|   Components  |  Descriptions |
|  -----------  |  -------------
|nav-layout     | Defines how everything will be placed in the environment.
|nav-panel      | A plane which entities can be placed on.
|nav-button     | A button with many customizable attributes.
|nav-breadcrumbs| A list of nav-buttons that describes where the user is navigating. This is to be used with nav-panel.

# How does navigation work?

After many discussions, we decided to go with AJAX requests to fetch the html. superagent.js is bundled in as a dependency.

The idea is to separate all the navigation pages instead of having it in one file. We want it to feel like clicking on a hyperlink.

With this, we are capable of having a structure of views you can define. Here is an example view structure.
```sh
views
  layouts
    helloworld.html
    mylayout.html
  panels
    home.html
    settings.html
    profile.html
    contact.html
```
This view structure has no naming scheme, so these both files and folders can be named anything.

There needs to reference these HTML files onto the scene. For this there is the __nav-map.json__.

### nav-map.json - required

nav-map.json is a file that maps name to urls. Here is an example file:

```json
{
  "baseDir": "views",
  "layoutViews": {
    "basic": "/layouts/helloworld.html"
  },
  "panelViews": {
    "home": "/panels/home.html",
    "settings": "/panels/settings.html",
    "profile": "/panels/profile.html"
  }
}
```

* __baseDir__ is the root directory for all view. It gets prepended onto the other urls.
* __layoutViews__ are the mappings between the layout names and their directories.
* __panelViews__ are the mappings between the panel names and their directories.

For now a nav-map.json is required. The name of the file can be changed.

### How to use it

1) Create the view structure with at least one layout and panel HTML file.
```sh
views
  layouts
    layout.html
  panels
    panel.html
```
2) Create a nav-map.json (or ANYNAME_HERE.json) file and add the mappings.
```json
{
  "baseDir": "views",
  "layoutViews": {
    "layout": "/layouts/layout.html"
  },
  "panelViews": {
    "panel": "/panels/panel.html",
  }
}
```
3) Create an index.html (or ANYNAME_HERE.html) file.
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <script src="https://aframe.io/releases/0.6.0/aframe.min.js"></script>
    <script src="https://rawgit.com/pardolab/aframe-navigation/master/dist/aframe-navigation.js"></script>
  </head>
  <body>
    <a-scene>
      <a-entity nav-layout="navMapUrl:nav-map.json; layoutView:layout"></a-entity>
      <a-camera>
        <a-entity cursor
            position="0 0 -1"
            geometry="primitive: ring; radiusInner: 0.02; radiusOuter: 0.03"
            material="color: black; shader: flat">
        </a-entity>
      </a-camera>
    </a-scene>
  </body>
</html>
```

__Important:__ The navMapUrl is the reference to the url where it can find nav-map.json. Not just the file name. In this case it is just the file_name. This will depend on where the file is located in the project, and how the files are being served up.

__layoutView:__ The layout view attribute should be the exact same name as specified in the nav-map.json file.
4) Setup Events

