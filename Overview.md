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
