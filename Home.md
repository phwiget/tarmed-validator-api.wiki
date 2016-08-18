# Tarmed-Validator API
## Introduction
The Tarmed-Validator API is a RESTful webservice that wraps the popular [TarmedValidator](http://www.sumex1.net/en/validators/tarmed/index.html) of SUVA (Sumex). As the TarmedValidator is only available for Windows, the web-API makes it accessible independent of the OS.

## Usage
The API can be used by sending standard HTTP-request according to the documentation below. The endpoint is [https://www.asd.ch](https://www.asd.ch)

## Authentication
The API is non-public and therefore secured. Credentials can be obtained by MedElexis AG.

## Methods
Methods are split into two dimensions:
* Catalog: a catalog of all kind of items (dignities, chapters, locations etc.)
* Validation: main method to validate a given combination of inputs.

Each dimension may be accessed on the navigation menu on the right.

