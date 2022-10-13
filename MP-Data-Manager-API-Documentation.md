# API Documentation

This document lays out all API endpoints offered by **MP Data Manager**.

## Endpoints

### /data_manager/api/
This endpoint is intended for future development to migrate historic API endpoints into Django's REST Framework. 

As of the time of this writing, little work on this has been done, and so this endpoint serves little purpose, but to hint at all of the great features embedded into Django Rest Framework: [Open the Endpoint](https://portal.midatlanticocean.org/data_manager/api/)

#### /data_manager/api/layers/
A simple ViewSet for Layers

* Arguements (query string): format ['json', 'api']
* Allow: GET, HEAD, OPTIONS
* Return: JSON
* Examples: 
   * HTML: [Mid Atlantic Portal](https://portal.midatlanticocean.org/data_manager/api/layers/)
   * JSON: [Mid Atlantic Portal](https://portal.midatlanticocean.org/data_manager/api/layers/?format=json)

### [DEPRECATED] /data_manager/layer/[LAYER_ID]
Updates the details of a particular layer via POST.

#### Arguments (PATH)
|Argument |Format |Example |
--- | --- | ---|
|layer_id|string `[A-Za-z0-9_-]+`| 3971|

#### Output
JSON Response:
| Argument | Type | Example |
--- | --- | --- |
| status_code | int | 200 |
| success | boolean | True |
| message | string | 'Edited Successfully' |
| layer | JSON object | {...} |
| themes | array | [ {...},{...},...] |

#### Examples
TBH: This doesn't seem to be used anymore.

### [DEPRECATED] data_manager/layer
Create a new layer via POST
#### Arguments
|Argument |Format |Example |
--- | --- | ---|
|url|string| [https://coast.noaa.gov/arcgis/rest/services/MarineCadastre/2015VesselTransitCounts_AllVessels/MapServer/](https://coast.noaa.gov/arcgis/rest/services/MarineCadastre/2015VesselTransitCounts_AllVessels/MapServer/)|
|name|string| New Layer|
|layer_type| string | 'ArcREST' |
|themes|array|[0,4,27]|

For 'layer_type' values, please review your local settings for "LAYER_TYPE_CHOICES"
#### Output
JSON Response:
| Argument | Type | Example |
--- | --- | --- |
| status_code | int | 200 |
| success | boolean | True |
| message | string | 'Saved Successfully' |
| layer | JSON object | {...} |
| themes | array | [ {...},{...},...] |

### /data_manager/get_json
Get JSON of all Layers, Themes, and current state via GET
#### Arguments
|Argument |Format |Example |
--- | --- | ---|
| None | N/A | N/A|
#### Output
JSON Response:
| Argument | Type | Example |
--- | --- | --- |
| state | JSON Object | {} |
| layers | Array of Objects | [{...},{...},...]|
| themes | Array of Objects | [{...},{...},...]|
| success | boolean | true |

Example: [https://portal.midatlanticocean.org/data_manager/get_json](https://portal.midatlanticocean.org/data_manager/get_json)

### /data_manager/get_themes
Get JSON of all Themes via GET

`Purpose: reduce delay compared to get_json by substantially reducing content size`
#### Arguments
|Argument |Format |Example |
--- | --- | ---|
| None | N/A | N/A|
#### Output
JSON Response:
| Argument | Type | Example |
--- | --- | --- |
| themes | Array of Objects | [{id:1, name: "administrative", display_name: "Administrative", is_visible: true},{...},...]|

Example: [https://portal.midatlanticocean.org/data_manager/get_themes](https://portal.midatlanticocean.org/data_manager/get_themes)

### /data_manager/get_layer_search_data
Get JSON Object of all layers ordered by name to support typeahead search field via get.
#### Arguments
|Argument |Format |Example |
--- | --- | ---|
| None | N/A | N/A|
#### Output
JSON Response:
| Argument | Type | Example |
--- | --- | --- |
| [layer_name] | JSON Object | {layer:{id:...,name:...,has_sublayers:...,sublayers:[...]},theme:{id:...,name:...,description:...}}|

Example: [https://portal.midatlanticocean.org/data_manager/get_layer_search_data](https://portal.midatlanticocean.org/data_manager/get_layer_search_data)

###  /data_manager/get_layers_for_theme/[THEME_ID]
Provided a Theme ID, retrieve a JSON representation of the Theme's layers via GET

#### Arguments
|Argument |Format |Example |
--- | --- | ---|
|themeID|string | 1|

#### Output
JSON Response:
| Argument | Type | Example |
--- | --- | --- |
| layers | Array of Objects | [{id:...,name:...,type:...,has_sublayers:...,sublayers:[{...}....]},...] |

Example: [https://portal.midatlanticocean.org/data_manager/get_layers_for_theme/1](https://portal.midatlanticocean.org/data_manager/get_layers_for_theme/1)

### /data_manager/get_layer_details/[layerID]
Request a JSON object describing a single layer in detail via GET

#### Arguments
|Argument |Format |Example |
--- | --- | ---|
|layerID|string | 4046|

#### Output
JSON Response:
| Argument | Type | Example | Notes|
--- | --- | --- | --- |
|id|int|4046| The primary key for the layer|
|name|string|"116th Districts"|The name of the layer|
|order|int|10|The relative order the layer should appear under the theme|
|arcgis_layers|int/string/null|"0,12,24"|If layer is ArcREST or ArcFeatureServer, the ID(s) of the layer(s) to pull. If null, 0 is assumed. If multiple, comma separated.|
|query_by_point|boolean|false|Whether to buffer feature requests to get 'close' results.|
|proxy_url|boolean|false|If true, request should go to built-in proxy endpoint to avoid CORS issues.|
|disable_arcgis_attributes|boolean|false|If true, clicking on ArcREST and ArcFeatureServer layers will not query for info|
|wms_slug|string/null|"temp"|A slugified name for the layer|
|wms_version|string/null|1.3.0|The version of OGC WMS protocol to use|
|wms_format|string|"image/png"|What data type to expect in return for layer requests|
|wms_srs|string/null|"EPSG:3857"|The projection in which to return data|
|wms_styles|string/null|"boxfill/rainbow"|The name of any WMS-provided styles to apply to results|
|wms_timing|string/null|"2006-06-17T12:00:00.000Z"|The slice of time for which you want to see data|
|wms_time_item|sting/null|"EVENT_TIME"|Time Attribute Field, if different from "TIME". Proxy only.|
|wms_additional|string/null|"&styles=boxfill/rainbow&colorscalerange=3,30&ABOVEMAXCOLOR=transparent&BELOWMINCOLOR=transparent&elevation=-0.9875&autoscalerange=false"|Additional custom query string arguments to be passed to configure requests|
|wms_info|boolean|false|enable Feature Info requests on click|
|wms_info_format|string/null|"test/xml"|Available supported feature info formats|
|[Deprecated] utfurl|string/null|null|Endpoint for UTF Grid if supported|
|sublayers|array of JSON Objects|[{id:4668,is_sublayer:true,name:"Indigenous Languages"...},...]|Detailed list of sublayers if layer is a parent layer|
|companion_layers|array of JSON Objects|[{id:4888,name:"Unsurveyed area (avian, annual)"...},...]|Detailed list of any associated companion layers|
|has_companion|boolean|false|Presence/absence indicator for companion layers|
|queryable|boolean|false|Select when layers are queryable - e.g. MDAT and CAS|
|legend|string|"http://portal.midatlanticocean.org/static/legends/BroadCoralTiles500m.png"|Location of a static legend image to override any automatic legends|
|legend_title|string|'Atlantic Mackerel 2007-2020'|Optional override for Legend Title|
|legend_subtitle|string|'mg Carbon/m<sup>2</sup>/day'|Optional additional subtitle to place before legend|
|show_legend|boolean|true|Set to false to prevent displaying any legends for the layer|
|description|string|"The purpose of a core abundance area map is to represent the smallest area containing 50% of the predicted abundance of each species. Summing all the cells..."|A description of the layer, it's content, and/or it's methods|
|overview|string|"Coastal waterfowl species include Black scoter, Common eider, Common loon..."|Information about the data displayed in the layer|
|data_source|string|"Marine Life Data and Analysis Team V2"|A text description of where the data came from|
|data_notes|string|'overview notes revised to v2: 20180816 using http://seamap.env.duke.edu/models/mdat/Avian/MDAT_v2_Avian_Summary_of_Changes.pdf'|Notes about the data|
|kml|string (url)|'http://ocs-gis.ncd.noaa.gov/maritime_boundaries/USMaritimeLimitsNBoundariesKML.kmz'|Link to data if available as KML|
|data_download|string (url)|"https://seamap.env.duke.edu/models/mdat/#more-information"|Link to download the data, or where the data can be found to download|
|learn_more|string (url)|'http://seamap.env.duke.edu/models/mdat/'|Link to where a user can learn more about a layer|
|Metadata|string (url)|"http://seamap.env.duke.edu/models/mdat/Avian/MDAT_Avian_Summary_Products_Metadata.pdf"|Link to any metadata that may be available for the layer|
|source|string (url)|"https://seamap.env.duke.edu/models/mdat/"|Link to where the data can be found/explored|
|tiles|string|"coastal-waterfowl-core-abundance-area-mid-atlantic-scale-v2-staging-11041104"|Sluggified layer identifier to display API info for how to include layer in OpenLayers apps|
|label_field|string|"Name"|Which field should be used for labels and feature identification in reports|






