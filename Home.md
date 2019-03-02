### Table of Contents
* [Open Utilities Overview](#open-utilities-overview)
* [Utility Core Concepts](#utility-core-concepts)
* [System Overview](#system-overview)
   * [Functionality](#functionality)
   * [Design](#design)
   * [Deployment](#deployment)
* [Other Resources](#other-resources)

# Open Utilities Overview

Open Utilities is a complete Data Analytic tool for Utilities companies, with grid/data management and derived data calculation capabilities. It provides BI features such reporting, (R)OLAP and data mining capabilities together OLTP (billing determinants calculation, master data management, manual readings collection) functionality. It can be considered a Data Warehouse where data can be manipulated and doesn't have to be aligned with the source systems.

Potential customers of this tool are generation, transmission and distribution companies in the Utilities sector or big customers such fabrics, willing to analyze their consumption for optimization purposes and to plan production changes from electricity consumption point of view.

Open Utilities is build using Big Data, cloud and scalable technologies: DC/OS Mesos, Docker, Spark, SCDF, Kafka, Cassandra and Hazelcast.

## Utility Core Concepts
TODO Introduction

### Introduction to Utilities Ecosystem

TODO Add diagram (meter-to-cash).

### Domain
There are 3 main elements that conforms Open Utilities domain:
* Usage Point represents an installation of one (or several complementary) meters that measures energy, gas or any other utility. Usage points are residential households, installation points in factories, control meters in Transformer Stations, etc. It contains information about the operational status, customer, tariff plan and any other information required to generate Derived Usages or for Data Analytics.
* Meter represents a physical meter. Its contains the specification, configuration, status, type of utilities that can measure, etc.
* Data channel hold time series data read by the meters or produced as result of analysis and data transformation. They are divided in 3 main groups:
   * Events channel, to store meter events triggered for outages, opening the case, etc.
   * Readings channel, to store billing, daily, instantaneous or profile readings. Readings measured by physical meters are placed in these channels after being validated during the collection process.
   * Derived channel, to store data inferred from readings such deltas between readings (consumption, billing determinants), relation between measured readings (cosFi, technical losses calculation) and any other result of operating with readings.

![](https://github.com/danielgutc/open-utilities/raw/develop/images/ou_basic_domain.png)

The domain is explained in more details at [[Domain]].

### Meter data
Readings represent time series data measured by devices such sensors or electric, water or gas meters. There are different types of data, including but not limited to: 
* Profile interval and register cumulative readings. This type of readings are always incremental and are kept in physical registers in the remote devices.
* Profile non-cumulative readings. They can represent, for instance, consumption for the time interval related to its previous reading or power load.
* Events obtained from metering network element's including results of command executions and outage/restoration events.

Open Utilities collects meter data from AMR/AMM systems via specific integration adapters. Although each adapter has unique characteristics, design approach for each adapter is the same.

# System Overview
## Functionality 
Open Utilities solution features can be divided in several areas:
* Readings/events collection, transformation and validation from Metering Systems (AMR/AMM) and other external systems.
* Master data collection and maintenance. Master data represents all elements that compose an utilities grid, from generation to suppliers elements, considering meters and usage points the main domain entities.
* Descriptive, predictive and prescriptive data analytics, that is used to to study customers behavior and to allow estimations of consumption, load curves, generation forecasts.
* Calculation of derived data such users consumption (deltas between cumulative readings), losses, virtual consumption for group of usage points, etc. 

Detailed functionality description is placed at [[System Functionality]].

TODO Add more details or place them in System Functionality?

## Design

Open Utilities architecture is build on top of cloud enabled technologies:
* Spring Cloud Data Flow is used for integration with external systems.
* Spring boot allows fast development of backend microservices and cloud patterns related infrastructure (services discovery, load balancing, circuit breakers, etc).
* Spark is used as data processing and analytics tool.
* Kafka is used for data streaming and reactive infrastructure.
* Cassandra enables fast, stable and reliable persistence for time series data.
* PostgreSQL is used for relational data.

System design is covered at [[System Design]] section.

## Deployment
Deployment instructions is covered at [[Deployment Instructions]] section.

# Other Resources
Other resources:
* [[Glossary]]
* [[Roadmap]]