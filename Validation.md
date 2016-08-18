#General
The API works with reasonable default values to facilitate its usage. Default values are depicted below for each property. If a default value is given, the property must not be sent by the payload (JSON).

# Endpoint
`api/validation/request?language={language}`

#Objects Request

## Patient
**Properties**:
* birthDate: ISO-DateTime
* sex: string -> one of {"male", "female"}

## Treatment
**Properties**:
* canton: string -> one of {"AG", "AI", ..., "ZH", "D", "F", "I", "LI"}, default `cantonUndefined`
* law: string -> one of {"KVG", "IVG", "VVG", "UVG", "MVG"}, default `KVG`
* type: string -> one of {"ambulatory", "semiAmbulatory", "stationary"}, default `ambulatory`
* settlement: string -> one of {"electronic", "paper"}, default `electronic`
* ean: string
    * Note: this EAN must correspond to at least on EAN of the `locations` property of the object `ValidationRequest`

## Physician
**Properties**
* ean: string
    * Note: this EAN must correspond to at least on EAN of the `dignities` property of the object `ValidationRequest`
* role: string -> one of {"employee", "selfEmployed"}, default `selfEmployed`
* billling: string -> one of {"none", "MT", "TT","both"}, default `both`
    * *both*: can bill technical and medical treatments, otherwise only one of MT/TT or none

## InputDignity
Defines the dignities per EAN (i.e. physician)

**Properties**
* ean: string
* code: string -> dignity-code according to *catalog*

## Location
Defines the location/section per treatment EAN (i.e. Praxis-OP etc.)

**Properties**
* ean: string
* code: string -> *section* according to *catalog*

## Service
Defines the performed service

**Properties**
* code: string -> service-code according to tarmed-catalog
* referenceCode: string -> referenceCode of this service, if any. Default "" (empty string)
* quantity: double -> default `1.0`
* sessionNumber: int -> default `1`
* date: ISO-DateTime -> default `now()`
* side: string -> one of {"none", "left", "right"}, default `none`
* ignoreValidation: boolean -> default `false`
    * If a special agreement with an insurance allows to bill otherwise forbidden services, the validation can be ignored

## ValidationRequest
The object to be sent as JSON

**Properties**
* patient: Patient
* treatment: Treatment
* physician: Physician
* dignities: InputDignity[]
* locations: Location[]
* services: Service[]
* externalFactorMT: double -> default `1.0`
* externalFactorTT: double -> default `1.0`

### Example minimal request
``` 
{"patient": {
	"sex":"female",
	"birthDate":"2010-09-01"
	},
 "treatment": {
 	"ean": "EAN2345678968592",
 	"canton": "ZH"
 },
 "physician": {
 	"ean": "EAN1234567890123"
 },
 "dignities": [
 	{"ean": "EAN1234567890123", "code":"0800"}
 ],
 "locations": [
 	{"ean": "EAN2345678968592", "code":"0045"}
 ],
 "services": [
 	{"code": "08.1510"}
 ]
}
```
#Objects Response

## Error
**Properties**
* code: string
* message: string

## ServiceDetail
Details regarding the validated service (more information [here](http://www.sumex1.net/en/validators/tarmed/api_cpp/v100/IValidate/index.html)).

**Properties**
* anaesthesiaMinutes: double
* chargeMT: double
* chargeTT: double
* code: string
* mechanicCode: string
* description: string
* referenceCode: string
* internalFactorMT: double
* internalFactorTT: double
* taxPointAssistant: double
* taxPointMT: double
* taxPointTT: double
* unitFactorMT: double
* unitFactorTT: double
* numberAssistants: double

## Amount
**Properties**
* mt: double
* tt: double
* total: double


## ValidationResponse
**Properties**
* status: string -> one of {"success", "failure"}
* errors: Error[]
* serviceDetails: ServiceDetails[]
* amount: Amount

### Example response
```
{"status":"success","errors":[],"serviceDetails":[{"anaesthesiaMinutes":0.0,"chargeTT":130.21,"chargeMT":105.22,"code":"08.1510","mechanicCode":"1","description":"Adaptation de lentille de contact, cas simple, un oeil","referenceCode":"","internalFactorMT":1.0,"internalFactorTT":0.0,"taxPointAssistant":0.0,"taxPointTT":130.21,"taxPointMT":105.22,"unitFactorMT":1.0,"unitFactorTT":1.0,"numberAssistants":null}],"amount":{"tt":130.21,"mt":105.22,"total":235.43}}
```
