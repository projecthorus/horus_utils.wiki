# Project Horus Ground Station & Chase Car Utilities
This repository contains various libraries & utilities used for:

* Routing of payload telemetry data from various data sources into the [OziPlotter offline mapping & prediction system.](https://github.com/projecthorus/oziplotter)
* Uploading of chase-car positions & payload telemetry to the [Habitat Tracker](https://tracker.habhub.org/)
* Handling of telemetry data from the Project Horus LoRa ['Mission Control'](https://github.com/projecthorus/FlexTrack-Horus) high-altitude balloon payload.

In the context of this repository, the term 'telemetry' generally refers to position (latitude/longitude/altitude) data from a high-altitude balloon payload, but can also include command & control messages, for example those send to/from the mission control payload.

In essence, these utilities provide the 'glue' that connects the telemetry sources (LoRa receivers, fldigi, radiosonde receivers) with the mapping applications (OziPlotter, Habitat).

The main use-cases for these utilities are:
* Management of telemetry on a High Altitude Balloon Chase-Car PC
* Headless reception of Mission Control Payload telemetry using a Raspberry Pi.

## Data Flow Overview
![Data Flows between Horus Utilities](https://github.com/projecthorus/horus_utils/raw/master/doc/data_flows.png)

The above figure shows the interactions between the various Horus Utilities. Dashed arrows represent 'broadcast' messages, available to any application on the local network, and continuous lines represent 'targeted' inter-process messages.

At a high level, data flow is from a 'Data (telemetry) Source' (i.e. [dl-fldigi](https://ukhas.org.uk/projects:dl-fldigi), [radiosonde_auto_rx](https://github.com/projecthorus/radiosonde_auto_rx), or LoRaUDPServer), through a 'Data Processing' application, and finally to data selection & mapping ([OziPlotter](https://github.com/projecthorus/oziplotter)).

Telemetry from multiple data sources can be fed into OziMux (OziPlotter Multiplexer), and a data source selected by the operator for mapping. There are also a number of 'sidecar' applications which allow display and use of the telemetry data in various ways.

The next few sections will discuss the various data sources, data processing, and sidecar applications.

## Data Sources
Data Source applications collect payload telemetry data, usually via a radio receiver, and pass it on to a processing application.

### dl-fldigi

### radiosonde_auto_rx

### LoRaUDPServer


## Data Processing

### FldigiBridge

### HorusGroundStation


## Data Selection - OziMux

## Mapping - OziPlotter
