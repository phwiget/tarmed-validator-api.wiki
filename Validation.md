#General
The API works with reasonable default values to facilitate its usage. Default values are depicted below for each property.

# Endpoint
`api/validation/request?language={language}`

#Objects

## Patient
* birthDate: ISO-DateTime
* sex: string -> {"male", "female"}

## Treatment
* canton: string -> {"AG", "AI", ..., "ZH", "D", "F", "I", "LI"}, default `cantonUndefined`
* law: string -> {"KVG", "IVG", "VVG", "UVG", "MVG"}, default `KVG`
* type: string -> {"ambulatory", "semiAmbulatory", "stationary"}, default `ambulatory`
* settlement: string -> {"electronic", "paper"}, default `electronic`
* ean: string
    * Note: this EAN must correspond to at least on EAN of the `locations` property of the object `ValidationRequest`

## Physician
* ean: string
    * Note: this EAN must correspond to at least on EAN of the `dignities` property of the object `ValidationRequest`
