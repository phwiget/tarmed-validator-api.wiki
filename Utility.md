# Anaesthesia

## Endpoint
`api/utility/anaesthesia?language={language}&code={code}&birthDate={birthDate}`

## Parameters:
* language: string
* code: string -> valid Tariff code
* birthDate: DateTime -> birthdate of patient
* riskClass: string (optional) -> one of {"unknown", "0", "1", "2", "3", "4"}
* date: DateTime (optional)

# Expand

## Endpoint
`api/expand/anaesthesia?language={language}&code={code}&amount={amount}`

## Parameters:
* language: string
* code: string -> valid Tariff code
* amount: double
* settlement: string (optional) ->  one of {"ambulatory", "semiAmbulatory", "stationary"}, default `ambulatory`
* date: DateTime (optional)