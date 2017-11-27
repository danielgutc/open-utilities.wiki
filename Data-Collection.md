One of the primary functions of Open Utilities is to manage vast number of different meter readings. 
The system retrieves meter data based on predefined schedules (hour, day, month) and validates their syntactic structure and their semantics (ETL process). Once readings and/or events are validated using the metadata (master data) are stored and in the relational database in their raw form, where they await for VEE process. This process is called Meter Data collection.

TODO Add diagrams

Data collection is implemented by [processing guiding](OU-processing#guiding).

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

