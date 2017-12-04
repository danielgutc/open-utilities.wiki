There are two type of data collected by the system as part of the ETL process: master data and meter data. Master data corresponds to the entities that participate in the business logic while meter data represent the events produced by such master data, mainly meters.
  
# Meter Data Collection
One of the primary functions of Open Utilities is to manage vast number of different meter readings. 
The system retrieves meter data based on predefined schedules (hour, day, month) and validates their syntactic structure and their semantics (data cleansing during ETL process). Once readings and/or events are validated, they are stored in DDS (star schema, with certain level of denormalization) already structured, normalized (using dictionaries) and waiting for VEE process. This process is called Meter Data Collection and Guiding.

TODO Add diagrams

Meter data collection is implemented by [integration collection](OU-Integration#collection) and [processing guiding](OU-processing#guiding).

## Collection from multiple sources
Meter data can be collected from disparate sources and using different protocols. Therefore, the first step during meter data synchronization is the data extraction using Web Services, hot folders, etc and placing it into staging structures.

## Syntactic Validation
Purpose of Syntactic check is to establish if the received meter data (meter readings or events) have a valid data structure.
Syntactic validation validates that:
* Record and fields are consistent with format specification.
* Mandatory fields are populated.
* Check sum provided equals to calculated, if exists.

TODO Complete with more details

## Semantic Validation
Purpose of Semantic validation is to establish if the received meter data (meter readings or events) have a valid data content and can be guided to specific master data. Semantic validation includes:
* Reading or events reference a meter (usually using the serial) that is registered.
* The reading or event is supported by the meter, always considering the master data.
* Reading or event is placed in the right timezone.

As result of the semantic validation, the readings or events are normalized, guided and stored in database. These readings can be later processed (analyzed, transformed, used as input for DUs calculation, etc) by processing jobs.

TODO Complete with more details

# Master Data collection

TODO
