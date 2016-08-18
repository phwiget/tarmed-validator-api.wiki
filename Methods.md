# Methods
* All request must be sent as JSON, so make sure to set the content-header right: `Content-type=application/json`.
* The language can be set by the optional query-parameter `language`. The default is German. Options:
    * de
    * fr
    * it
* Example: `curl -X GET http://localhost/api/catalog/chapters?language=fr -H "Content-Type:application/json`

## Catalog
* Endpoint: `api/catalog/{category}?language={language}`
* Categories:
    * anaesthesia-risks
    * anaesthesia-types
    * chapters
    * dignities
    * mechanic-codes
    * obligation-codes
    * sections
    * service-blocks
    * service-groups
    * service-types
    * time-spans
    * units
* Example: `curl -X GET http://localhost/api/catalog/anaesthesia-types?language=fr -H "Content-Type:application/json`
* More information can be retrieved [here](http://www.sumex1.net/en/validators/tarmed/api_cpp/v100/ICatalog/index.html).

