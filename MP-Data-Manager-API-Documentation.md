# API Documentation

This document lays out all API endpoints offered by **MP Data Manager**.

## Endpoints

### /data_manager/api/
This endpoint is intended for future development to migrate historic API endpoints into Django's REST Framework. 

As of the time of this writing, no work on this has begun, and so this endpoint serves no purpose, but to hint at all of the great features embedded into Django Rest Framework: [Open the Endpoint](https://portal.midatlanticocean.org/data_manager/api/)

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
