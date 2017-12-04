### Table of Contents
* [High Level System Architecture](#high-level-system-architecture)
* [System Architecture Implementation](#system-architecture-implementation)
   * [OU Web Interface](#ou-web-interface)
   * [OU Backend Services](#ou-backend-services)
   * [OU Processing (Spark)](#ou-processing-spark)
   * [OU Integration (SCDF)](#ou-integration-scdf)
* [Detailed Components Diagram](#detailed-components-diagram)
* [Data Flow](#data-flow)

# High Level System Architecture
![](https://s3.eu-central-1.amazonaws.com/open-utilities/wiki-images/architecture.png)
*Represents all jobs related to analysis such load curve analysis.

# System Architecture Implementation

Open Utilities is implemented using well known big data technologies and ready to be implemented in the cloud, either private, public or hybrid.

![](https://s3.eu-central-1.amazonaws.com/open-utilities/wiki-images/architecture_implementation_2.png)
The solution is divided in 5 components:
* OU Web Interface, allows aggregated data maintenance, analytic tools, dashboards, etc.
* OU Backend, exposes services used by the frontend and acts as gateway to Spark and SCDF services. It follows microservices architecture.
* Spark for fast data processing and BI (both traditional and Big Data approaches).
* Spring Cloud Data Flow, used for integration streaming services (data loading).
* Hazelcast, to cache master complex data where required for fast processing.

Scalability and data consistency is achieved via 2 main design patterns: event sourcing and idempotent operations.

Data is stored using 3  solutions:
* Kafka, as staging step during fast data acquisition and as infrastructure for reactive/streaming architecture support.
* PostgreSQL, to store relational master data (usage points, meters, channels, etc) in a NDS fashion. Data is immutable and changes in this data is always inserted using date ranges.
* Cassandra, to store time series readings data in a DDS fashion. Data is immutable and versioned.

## OU Web Interface
TODO
Detailed component description is provided at [[OU Web Interface]].

## OU Backend Services
TODO Complete the section

Communication between (micro)services is done using REST and HTTP/2 and gRPC will be considered if the network latency is too high. This decision is made based on the low amount of data expected to be sent between services (due data coupling strategy).

Detailed component description is provided at [[OU Backend Services]].

## OU Processing (Spark)
TODO Complete the section

Choosing Spark as processing backend allows implementing not only traditional BI but also adopt Big Data BI.

Processing jobs access all readings and master data directly from databases in order to reduce the payloads size between the backend services and jobs. 

Detailed component description is provided at [[OU Processing]].

## OU Integration (SCDF)
TODO
Detailed component description is provided at [[OU Integration]].

# Detailed Components Diagram

Next diagram displays services and their dependencies. Kafka has not been included in the diagram in order to simplify it.
![](https://s3.eu-central-1.amazonaws.com/open-utilities/wiki-images/components_diagram.jpg)

# Data Flow

Next diagram depicts full data flow through the system, from the third party components that collect the data until it is available in the UI dashboards.
![](https://s3.eu-central-1.amazonaws.com/open-utilities/wiki-images/data_workflow.png)

1. Unstructured and semi-structured data is collected from disparate sources and normalized into semi-structured format. Data is available via WS, local files, ftp, etc and can be pulled from sources or pushed by them.
2. Semi-structured data is placed in Kafka queues (staging).
3. Spark Processing services collect the data using stream services. As result, data is verified, validated, analyzed and assigned to specific master data in a structured way. Spark services can also use Kafka to create reactive pipelines.
4. Some Spark jobs may require master data to fulfill their functionality.
5. Spark jobs may need historical meter data to fulfill their functionality. The result of processing is written in Cassandra in DDS.
6. Master data is managed via backend microservices (Reference Data Centralization pattern). It is stored in a NDS.
7. Meter data is accessed via backend microservices.
8. Data is exposed to the UI, that also provides CRUD features and data collection management. From architecture point of view, the UI also acts as API Gatway for all UI device types.
9. Backend microservices can use Kafka for reactive programming and event oriented architecture. They also can push structured meter data provided from UI.