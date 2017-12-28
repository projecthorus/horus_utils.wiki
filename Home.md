# Project Horus Ground Station & Chase Car Utilities
This repository contains various libraries & utilities used for:

* Handling of Telemetry from the Project Horus LoRa ['Mission Control'](https://github.com/projecthorus/FlexTrack-Horus) high-altitude balloon payload.
* Uploading of chase-car positions & payload telemetry to the [Habitat Tracker](https://tracker.habhub.org/)
* Routing of payload telemetry data from various data sources into the [OziPlotter offline mapping & prediction system.](https://github.com/projecthorus/oziplotter)

In essence, these utilities provide the 'glue' that connects the telemetry sources (LoRa receivers, fldigi, radiosonde receivers) with the mapping applications (OziPlotter, Habitat).

The main use-cases for these utilities are:
* Management of telemetry on a High Altitude Balloon Chase-Car PC
* Headless reception of Mission Control Payload telemetry using a Raspberry Pi.

The pages to the right provide information on how these utilities are intended to be configured & used.
