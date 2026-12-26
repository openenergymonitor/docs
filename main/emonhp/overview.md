<a class="btn" href="https://shop.openenergymonitor.com/level-3-heat-pump-monitoring-bundle-emonhp/">Buy in Shop</a>

# emonHP Overview

Pre-provisioned fully inclusive bundle for Level 3 Heat Pump Monitoring. High accuracy (1-2% MID approved) independent monitoring of all air-to-water ASHPs or water-to-water GSHPs.

```{note}
The bundle is pre-provisioned: to make installation easier we set up the datalogger, meter IDs and the emoncms.org account before it is shipped, so once it is wired in and online, data starts arriving without any further configuration. For technical detail on this setup process please see the [technical guide](technical.md).
```

```{image} img/emonhp-installed.jpg
:width: 700px
```

*An installed emonHP: the heat meter on the primary flow with its temperature sensor in a tee on the return (marked R), and the emonHP, DHW status sensor and electricity meters (in the consumer unit) on the board to the right.*

## What's in the kit

- **emonHP datalogger**: a Raspberry Pi 4 with the open-source [emonHP mini interface board](hardware.md). It is web-connected (Ethernet or WiFi), with an LCD and push button for status and setup, four USB ports and a DHW status input.
- **Heat meter** with M-Bus output, plus an **M-Bus to USB reader**.
- **Electricity meter(s)**: SDM120 Modbus MID meters (or a three-phase meter), plus a **USB to RS485 Modbus reader**.
- **DHW status sensor**: detects when the diverter valve is set to hot water, so space heating and hot water can be shown separately. Included as standard on current kits.
- **5 V USB-C power supply** and cables.
- 10 years of emoncms.org data logging.

Options include sensor tees and couplers for the heat meter, a DIN enclosure for the electricity meters, an indoor wireless temperature sensor, a hot water cylinder temperature sensor and a powerline Ethernet extender. See [Choosing meters and options](choosing.md).

## How it works

```{image} img/emonhp-system.jpg
:width: 450px
:align: right
```

The emonHP reads the heat meter over M-Bus and the electricity meters over Modbus every 10 seconds, and sends the readings to your emoncms.org account. From there you can see them in the **My Heatpump** dashboard available on both **emoncms.org** and **HeatpumpMonitor.org**. Data is private by default, to share publicly on the HeatpumpMonitor leaderboard fill in the context form and confirm that you wish to share the data publicly.

## See how your heat pump is performing

The My Heatpump dashboard shows system temperatures, heat output, electricity use and COP, from live readings down to individual heating cycles, and across years. Open it by scanning the QR code on the emonHP, or from **Apps > My Heatpump** on emoncms.org.

```{image} img/myheatpump-year.jpg
:width: 800px
```

*A year of daily heat output and electricity use, with COP and outside temperature. Filter by running, space heating, hot water or cooling, and see the total heat, electricity and SPF since the monitor was installed.*

```{image} img/myheatpump-detail.jpg
:width: 800px
```

*Two days in detail: flow, return, target, room and outside temperatures with heat and electric power. Hot water cycles are shaded (from the DHW status sensor), and the COP is split into space heating and water heating for the period shown.*

This level of detail makes it easy to spot issues such as weather compensation settings set too high, cycling on room thermostat rather than more efficient modulation amongst other settings that can be improved, and to see the effect of any change you make.

## Share and compare on HeatpumpMonitor.org

```{tip}
[HeatpumpMonitor.org](https://heatpumpmonitor.org) is our open community site for sharing real-world heat pump performance. Adding your emonHP system takes a few minutes and uses the same login as emoncms.org: see [HeatpumpMonitor.org](setup.md#heatpumpmonitororg).
```

Over 600 monitored systems share their data on HeatpumpMonitor.org. You can compare your system with others of the same make and model, size or installer, and filter by heat pump type, metering and data coverage. The standard full year leaderboard only includes systems with MID heat and electricity meters to provide more consistent comparison.

```{image} img/heatpumpmonitor-list.jpg
:width: 800px
```

*The HeatpumpMonitor.org list of systems, ranked by seasonal performance (SPF) over the last 365 days, with space heating (CH) and hot water (DHW) shown separately.*

Listing your system helps others see what good heat pump installations achieve, and gives installers independent evidence of their work. See {doc}`HeatpumpMonitor.org results </heatpumpmonitor/introduction>` for what the data has shown so far.

## Documents

- [emonHP setup and user guide (PDF)](https://files.openenergymonitor.org/emonhp.pdf): the printed installation guide supplied with the kit. These pages cover the same steps and more.
- [Removing air from heating systems (PDF)](https://files.openenergymonitor.org/removing-air.pdf), also available as a {doc}`docs page </heatpumps/removing_air>`.
- [Viessmann DHW status wiring (PDF)](https://files.openenergymonitor.org/vi-dhw-status.pdf)

## Open source

The emonHP is built on open-source hardware and software: the [emonHP mini interface board](https://github.com/openenergymonitor/emonhp_v1), [emonHub](https://github.com/openenergymonitor/emonhub), [Emoncms](https://github.com/emoncms/emoncms), the [My Heatpump app](https://github.com/emoncms/app) and [HeatpumpMonitor.org](https://github.com/openenergymonitor/heatpumpmonitor.org).

If you would rather build your own set-up from parts, see {doc}`Heat pump monitoring </applications/heatpump>`.
