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

### Events

Inspired by caseyyee [Aframe UI Widgets](https://github.com/caseyyee/aframe-ui-widgets) we allow the user to listen to events on the elements and then complete actions. 

The issue with events is that the user would need to find each element and add an event listener or every event listener for every action they want to complete. With the nav, element comes go. They appear on one panel and disappear on the other.

What we wanted:
* A way to setup the events. Then never think about them again.
* To not have to nest event listeners inside event listeners etc...
* Have a clean look and feel.

How they turned out:

```javascript
document.addEventListener("DOMContentLoaded", () => {
    let scene = document.querySelector('a-scene');
    scene.addEventListener('onready', function(e) {
        switch(e.detail.name) {
            case 'default':
            e.target.addEventListener('onenter', function(e) {
                    console.log('onenter', e);
                    // Do Stuff Here
            });
            e.target.addEventListener('onactivate', function(e) {
                    console.log('onactivate', e);
                    // Do Stuff Here
            });
            e.target.addEventListener('onrelease', function(e) {
                    console.log('onrelease', e);
                    // Do Stuff Here
            });
            e.target.addEventListener('onleave', function(e) {
                    console.log('onleave', e);
                    // Do Stuff Here
            });
            break;
        });
});
```

There is some needed nesting of event listeners but overall its clean and easy to use. This can be added in any HTML script or javascript file.

Here is the break down:

We need to wait until the DOM is loaded to fetch the scene.
Once we have the scene we add a __onready__ event listener.

The onready event fires by all panels and buttons individually after initializing. This is when event listeners should be added.

Here are the event details returned (e.detail):
```javascript
{
  id: The component's element's id attribute
  name: The name of the component (this is a data attribute also accessible from data.name),
  data: The data attributes of the component,
  target: Element of the component
}
```

While the ids are specific, the names can be shared among the nav-panels and nav-buttons.

Both panels and button return the following event.

|Events     |Description   |
|-----------|--------------|
|onenter    | When the element starts being hovered. raycaster-intersected event.
|onactivate | When the element is clicked. mousedown event. 
|onrelease  | When the element is released. mouseup event.
|onleave    | When the element goes from being hovered to not being hovered. raycaster-intersected-cleared event.

All events happen once. Meaning onenter will only trigger when a cursor enters the element. __Not__ constantly when hovering over the element. (Some bugs might make them happen a few more times. Mostly just onenter and onleave)

The Event details (e.detail) on these event object have an extra attribute:
```javascript
{
  id: The component's element's id attribute
  name: The name of the component (this is a data attribute also accessible from data.name),
  data: The data attributes of the component,
  target: Element of the component,
  event: The event that was triggered the component.
}
```
 

# Basic Tutorial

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

4) Setup Events - To be completed

Last to traverse links some event listeners will need to be added.

__TODO move to nav-link component__

```javascript
document.addEventListener("DOMContentLoaded", () => {
    let scene = document.querySelector('a-scene');
    scene.addEventListener('onready', function(e) {
        switch(e.detail.name) {
            case 'link': {
                e.target.addEventListener('onenter', function(e) {
                    console.log('onenter', e);
                });
                e.target.addEventListener('onactivate', function(e) {
                    let panel = e.detail.target.parentEl.components['nav-panel'];
                    let comp = e.detail.target.components;
                    let link = e.detail.data.link;

                    if (link !== "" && panel !== undefined) {
                        panel.goToPanel(link, {
                            panelName: e.detail.data.linkName
                        });
                    } else {
                        console.log('Link click failed', e);
                    }
                });
            }
        }
    });
});
```
This binds a traversing of panels functionality found in the helloworld demo to the name __link__.

Just name any button link and it will take you where the button's link attribute is assigned.
```html
<a-entity nav-button="label:Home; shape:circle; radius:0.2; name:link; link:home;"></a-entity>
```




