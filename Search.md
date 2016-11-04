# Code

Search tariffs by code

## Endpoint
`api/search/code?language={language}&query={query}`

## Parameters:
* language: string
* query: string -> tariff-code
* mainOnly: boolean (optional) -> only show main codes

# Name

Search tariffs by long name

## Endpoint
`api/search/name?language={language}&query={query}`

## Parameters:
* language: string
* query: string -> term (e.g. `\*Geburt`)
* mainOnly: boolean (optional) -> only show main codes

# Name Short

Search tariffs by short name

## Endpoint
`api/search/name-short?language={language}&query={query}`

## Parameters:
* language: string
* query: string -> term (e.g. `\*Geburt`)
* mainOnly: boolean (optional) -> only show main codes

# Slave

Search slave tariffs

## Endpoint
`api/search/slave ?language={language}&query={query}`

## Parameters:
* language: string
* query: string -> tariff code
* mainOnly: boolean (optional) -> only show main codes

# Chapter

Search tariffs by chapter

## Endpoint
`api/search/chapter?language={language}&query={query}`

## Parameters:
* language: string
* query: string -> chapter (i.e. 01\*)
* mainOnly: boolean (optional) -> only show main codes

# Group

Search tariffs by group

## Endpoint
`api/search/group?language={language}&query={query}`

## Parameters:
* language: string
* query: string -> group name
* mainOnly: boolean (optional) -> only show main codes

# Block

Search tariffs by block

## Endpoint
`api/search/block?language={language}&query={query}`

## Parameters:
* language: string
* query: string -> block name
* mainOnly: boolean (optional) -> only show main codes

# Popular

Search tariffs by common name

## Endpoint
`api/search/popular?language={language}&query={query}`

## Parameters:
* language: string
* query: string -> name
* mainOnly: boolean (optional) -> only show main codes

# Combinations

Search tariffs that can be combined

## Endpoint
`api/search/combination?language={language}&query={query}`

## Parameters:
* language: string
* query: string -> tariff that wants some friends


# Additional services

Search tariffs that can be reimbursed additionally

## Endpoint
`api/search/additional-services?language={language}&query={query}`

## Parameters:
* language: string
* query: string -> parent tariff code
* treatmentType: string (optional) ->  one of {"ambulatory", "semiAmbulatory", "stationary"}, default `ambulatory`
* isOffice: boolean (optional) -> office (PRaxis) yes or no