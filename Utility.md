# Anaesthesia

Checks for tariffs regarding anaesthesia.

## Endpoint
`api/utility/anaesthesia?language={language}&code={code}&birthDate={birthDate}`

## Parameters:
* language: string
* code: string -> valid Tariff code
* birthDate: DateTime -> birthdate of patient
* riskClass: string (optional) -> one of {"unknown", "0", "1", "2", "3", "4"}
* date: DateTime (optional)

# Expand

Checks for additional tariffs to be reimbursed.

## Endpoint
`api/utility/expand?language={language}&code={code}&amount={amount}`

## Parameters:
* language: string
* code: string -> valid Tariff code
* amount: double
* settlement: string (optional) ->  one of {"electronic", "paper"}, default `electronic`
* date: DateTime (optional)

# Emergency admission

Checks for emergency tariffs

## Endpoint
`api/utility/emergency-admission?language={language}&minutesMT={minutesMT}&minutesTT={minutesTT}`

## Parameters:
* language: string
* minutesMT: double -> minutes spent on MT
* minutesTT: double -> minutes spent on TT
* treatmentType: string (optional) ->  one of {"ambulatory", "semiAmbulatory", "stationary"}, default `ambulatory`
* admissionType: string (optional) ->  one of {"recognized", "unrecognized"}, default `recognized`

# Emergency inconvenience

Checks for emergency tariffs

## Endpoint
`api/utility/emergency-inconvenience?language={language}&code={code}`

## Parameters:
* language: string
* code: string -> valid Tariff code
* emergencyType: string (optional) ->  one of {"automatic", "birth", "phone", "visit"}, default `automatic`
* isHoliday: boolean (optional)
* date: DateTime (optional)

# Non medical care

Checks for tariffs with respect to non medical care

## Endpoint
`api/utility/non-medical-care?language={language}&minutes={minutes}`

## Parameters:
* language: string
* minutes: double
* treatmentType: string (optional) ->  one of {"ambulatory", "semiAmbulatory", "stationary"}, default `ambulatory`
* isOffice: boolean (optional) -> office (PRaxis) yes or no
* date: DateTime (optional)
