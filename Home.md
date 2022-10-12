# MP Data Manager: Layer/Theme Management for Madrona Planner

This component stores all of the data and relationships helping a Madrona Portal instance track, display, organize, and interact with layers from myriad external sources. It primarily focuses on 2 records:
* "Themes": These are the 'Categories' that Layers are organized under in the navigation panel in the map visualizer.
* "Layers": These are the definitions of Layers' names, endpoints, relationships to other layers and themes, as well as MANY other customizations to support customization of things like legends, cartography, and animated slider behavior.

This data is primarily accessed via an API:
* [MP Data Manager API Documentaiton](MP-Data-Manager-API-Documentation)
