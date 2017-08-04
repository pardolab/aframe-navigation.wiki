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

After many discussions, we decided to go with AJAX requests to fetch the html.

The idea is to separate all the navigation pages instead of having it in one file. We want it to feel like clicking on a hyperlink.

With this, we are capable of having a structure of views you can define. Here is an example a view structure.

    views
      layouts
        helloworld.html
        mylayout.html
      panels
        home.html
        settings.html
        profile.html
        contact.html

This view structure has no naming scheme, so these both files and folders can be named anything.

There needs to reference these HTML files onto the scene. For this there is the __nav-map.json__.

### nav-map.json

