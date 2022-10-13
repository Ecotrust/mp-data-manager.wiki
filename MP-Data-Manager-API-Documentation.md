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

#### Arguments
|Argument |Format |View |Example |
--- | --- | --- | ---|
|layer_id|string `[A-Za-z0-9_-]+`|update_layer| 3971|

#### Output
JSON Request Status:
| Argument | Type | Example |
--- | --- | --- |
| status_code | int | 200 |
| success | boolean | True |
| message | string | 'Edited Successfully' |
| layer | JSON object | {...} |
| themes | array | [ {...},{...},...] |

#### Examples
TBH: This might not be used anymore.
