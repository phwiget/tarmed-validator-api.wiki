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
`api/expand?language={language}&code={code}&amount={amount}`

## Parameters:
* language: string
* code: string -> valid Tariff code
* amount: double
* settlement: string (optional) ->  one of {"electronic", "paper"}, default `electronic`
* date: DateTime (optional)

# Emergency admission

Checks for emergency tariffs

## Endpoint
`api/expand/emergency-admission?language={language}&minutesMT={minutesMT}&minutesTT={minutesTT}`

## Parameters:
* language: string
* minutesMT: double -> minutes spent on MT
* minutesTT: double -> minutes spent on TT
* emergencyType: string (optional) ->  one of {"ambulatory", "semiAmbulatory", "stationary"}, default `ambulatory`
* admissionType: string (optional) ->  one of {"recognized", "unrecognized"}, default `recognized`