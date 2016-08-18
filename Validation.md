# General
* All payloads must be sent as JSON, so make sure to set the content-header correct: `Content-type=application/json`.
* The language can be set by the optional query-parameter `language`. The default is German. Options:
    * de
    * fr
    * it
* Example: `curl -X POST http://localhost/api/catalog/chapters?language=fr -H "Content-Type:application/json"`
