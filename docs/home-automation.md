---
title: Home Automation
description: Open source software for Home Assistant, MQTT and Docker self-hosting.
tags:
  - notifications
  - alarms
  - homeassistant
  - home-assistant
  - home-automation
  - otel
  - syslog
  - log-aggregation
  - picoware
  - mqtt
  - anpr
  - alpr
  - cctv
  - frigate
---

# Home Automation

Open source tools for [Home Assistant](https://www.home-assistant.io/), MQTT, and self-hosted
automation. Everything here is free, source-available on GitHub, and designed to work well with
the wider Home Assistant, Python and Docker ecosystems.

<div class="grid cards" markdown>

-   :material-shield-home: **[Auto Arm](https://autoarm.rhizomatics.org.uk)**

    ---

    Automatically arm Home Assistant alarm panels using calendars, presence, mobile actions, sun
    state and conditions.

-   :material-bell-ring: **[Supernotify](https://supernotify.rhizomatics.org.uk)**

    ---

    Unified notification for Home Assistant, with chimes, voice announcements, camera snapshots,
    PTZ camera movements and more.

-   :material-docker: **[Updates2MQTT](https://updates2mqtt.rhizomatics.org.uk)**

    ---

    Use Home Assistant's Updates dialog for self-hosted Docker container updates, with one-click
    pull and restart.

-   :material-cctv: **[anpr2mqtt](https://anpr2mqtt.rhizomatics.org.uk)**

    ---

    Integrate ANPR/ALPR cameras via the file system, creating Home Assistant entities for plate
    reads, with optional UK DVLA lookup.

-   :material-text-box-multiple-outline: **[Remote Logger](https://remote-logger.rhizomatics.org.uk)**

    ---

    Structured logging from Home Assistant to an OpenTelemetry (OTLP) or Syslog collector, set up in the UI.

-   :material-access-point: **[Home Assistant REPL](https://homeassistant-repl.rhizomatics.org.uk)**

    ---

    Python REPL based developer shell for Home Assistant custom component development and data tinkering.

-   :material-washing-machine: **[Appliance AutoNotify](https://appliance-autonotify.rhizomatics.org.uk)**

    ---

    Notifications and Live Activities when household appliances start and finish, with no automations or YAML. Uses Supernotify where installed

-   :material-cctv: **[Camera AutoNotify](https://camera-autonotify.rhizomatics.org.uk)**

    ---

    Security camera notifications with no blueprint, automations or YAML: Frigate reviews with GenAI descriptions, ONVIF
    camera events, number plates with visit history, and alerts when a camera goes down. Best with Supernotify

-   :material-bluetooth-transfer: **[pico-ble-proxy](https://github.com/rhizomatics/pico-ble-proxy)**

    ---

    Tiny Bluetooth LE proxy to run on ESP32 devices attached to a small Linux device like a router and act as
    a Home Assistant remote bluetooth adaptor. Designed for monitoring boats, will work on land too.
</div>
