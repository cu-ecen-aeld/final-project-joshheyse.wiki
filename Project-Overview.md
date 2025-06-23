# Overview

This goal of this project is to build a small emeded device that can read CAN (Controller Area Network) bus signal and push them to a cloud service.

```mermaid

block-beta
columns 1
  ECU
  space
  block:DEVICE
  columns 1
    C["CAN"]
    B["Beagle Bone Black"]
    N["Network"]
  end
  space
  CLOUD
  ECU -- "CAN BUS" --> DEVICE
  DEVICE -- "MQTT" --> CLOUD
  style B fill:#969,stroke:#333,stroke-width:4px

```

# Target Build System

Yocto

# Hardware Platform

- [Beagle Bone Black](https://www.beagleboard.org/boards/beaglebone-black)
- [Waveshare SN65HVD230 CAN Board](https://www.amazon.com/dp/B0B5DTN62K?ref=ppx_yo2ov_dt_b_fed_asin_title)

I have sourced the hardware myself

# Open Source Projects Used

- Yocto
- [Socketcan](https://www.beyondlogic.org/example-c-socketcan-code/)
- [MQTT](https://github.com/eclipse-paho/paho.mqtt.c)

# Previously Discussed Content

- Yocto
- MQTT
- C++ Service started using systemd

# New Content

- C++ application which consumes CAN BUS data and sends out to MQTT Service

# Shared Material

Besides the Yocto boilerplate, I am unware of any other shared content from the course

# Source Code Organization

Yocto Repository will be hosted at https://github.com/joshheyse/aeld_yocto

Application code will be hosted in in a repository at https://github.com/joshheyse/aeld_app

# Schedule Page

[Project Schedule](https://github.com/cu-ecen-aeld/final-project-joshheyse/wiki/Final-Project-Assignment-Schedule)

[Project Status](https://github.com/users/joshheyse/projects/1/views/1)

# Sprint 1 Update

Purchased and setup Beagle Bone Black and Yocto. After serveral attemps finally got an image flashed on the to the beagle bone blakc with can drivers and mqtt library deps for application development.

# Sprint 2 Update

Wrote C++ application that listens to messages over CAN bus and publishes them to mqtt. Configured mosquitto mqtt broker and grafana dashboard to view messages.

# Sprint 3 Update

Packaged bbc-can application using yocto receipe and test end-to-end application using canplayer across 2 beaglebone-black devices.

# Idenfified Blockers

Running a live test will require the race car to be running, which it isn't right now. Hopefully we will have the new motor installed by the time the application is finished.

# References

- https://www.beyondlogic.org/adding-can-to-the-beaglebone-black/
- https://www.beagleboard.org/boards/beaglebone-black
- https://www.beagleboard.org/projects/yocto-on-beaglebone-black
- https://forum.beagleboard.org/t/how-to-enable-beaglebone-black-canbus-interface-with-yocto/39897
- https://www.beyondlogic.org/example-c-socketcan-code/
- https://wiki.autosportlabs.com/BMW_E46_CAN
- https://aimsportsystems.com.au/download/ecu/stock/bmw/BMW_Mini_100_eng.pdf
- https://www.beagleboard.org/projects/beaglebone-black-communication-and-modularity
