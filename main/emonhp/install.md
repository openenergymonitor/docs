# Installation

```{warning}
Installing and wiring the meters and sensors should be performed by a competent person in accordance with local electrical codes and regulations: this work takes place on or adjacent to mains voltage, and even the low-voltage M-Bus and Modbus data terminals sit alongside mains terminals on the meters themselves. Isolate the supply before starting any installation or maintenance work. Improper installation may result in serious injury, electric shock, fire or damage to property. OpenEnergyMonitor is not responsible for damage or injury from incorrect installation or unauthorised modifications.
```

The kit arrives configured: each meter's M-Bus or Modbus ID is already set to match the emonHP. Install the parts as below; no software set-up is needed.

See the [installation video](https://www.youtube.com/watch?v=r7DJMJGQJUc) for a visual overview of the hardware installation.

## Heat meter

### Location

- Fit the meter body on the **primary pipework**, before any diverter valve, volumiser or buffer, so it measures all of the heat pump's output.
- Check the sticker on the meter for which pipe it goes on (usually the flow), and fit it with the **flow arrow** pointing the right way.
- Fit the temperature sensor pocket (sensor tee) on the **other pipe**. Keep the meter and sensor away from other heat sources.
- Larger Axioma meters (DN25 and above) have no temperature sensor in the body. They have two sensors in pockets: the **red** one on the primary **flow** and the **blue** one on the primary **return**. They can go close to the meter body, before or after it.
- Avoid turbulence directly before or after the meter. Follow the meter manufacturer's guidance on position (see figure below). In general:
  - fit it on a straight run, not directly after a valve (except a fully open ball valve), a pump or a double bend
  - never fit it on the inlet side of a pump
  - avoid high points where air collects
- If the meter is fitted in a horizontal pipe, turn the meter body to about 45° rather than having it straight up or down.

```{image} img/heat-meter-position.jpg
:width: 600px
```

*Figure: the meter manufacturer's flow sensor position guidance — positions A and B are recommended.*

### System condition

- The system needs at least 1.0 bar pressure.
- **Purge all the air** from the system. Air makes the meter read wrongly, typically showing zero flow and no heat, most often near the end of a hot water cycle. See {doc}`Removing air from heating systems </heatpumps/removing_air>`.
- Heat meters are sensitive to dirt. Flush the system properly before fitting the meter.

### Power

Axioma and Sontex Supercal5 meters need a 230 V supply, for example from a 3 A fused spur or from the heat pump controller.

### M-Bus connection

Connect the heat meter to the emonHP using the M-Bus to USB reader:

```{image} img/mbus-reader-wiring.jpg
:width: 600px
```

- M-Bus is a two-wire bus and polarity doesn't matter. Wire the meter's M-Bus pair to M+ and M-.
- A second heat meter can share the reader (star or bus wiring). Each meter needs a unique M-Bus ID, which we set if it is bought as part of the bundle.
- The M-Bus cable can be extended: ordinary 2-core flex is fine for short runs; for long runs use unshielded twisted pair, at least 0.5 mm². Keep it at least 5 cm away from mains cables.

## Electricity meters

```{image} img/electricity-meter-wiring.jpg
:width: 450px
```

- **Meter 1** goes on the circuit feeding the **outdoor unit**.
- **Meter 2** (optional) goes on the circuit feeding the **indoor control unit and pump(s)**, for example on NIBE and Samsung systems, or where secondary pumps are fitted.
- **Meter 3** (optional) can monitor a **booster heater**.

On the SDM120, mains in is L on terminal 1 and N on terminal 3; the load is on L terminal 2 and N terminal 4.

The Modbus (RS485) connections go to the USB to RS485 reader: terminal 8 to GND, terminal 10 to A+ and terminal 9 to B-. With more than one meter, wire them in star or bus. Each meter needs a unique Modbus ID, which we set if it is bought as part of the bundle. New SDM120s are all ID 1, so a meter bought separately needs its ID changing: see [Troubleshooting](troubleshooting.md#an-electricity-meter-isnt-being-read).

- Tighten the power terminals to 1.5 Nm and the Modbus terminals to 0.4 Nm. With the supply isolated, tug each wire to check it is clamped.
- Plug the RS485 reader into the emonHP using the supplied USB extension cable.
- The Modbus cable can be extended: 3-core flex is fine for short runs; for long runs use shielded cable such as shielded Cat5, at least 0.2 mm². Keep it at least 5 cm away from mains cables.

## DHW status sensor

The DHW status sensor tells the emonHP when the diverter valve is set to hot water, so the dashboard can split hot water from space heating.

```{image} img/electrical-connections.jpg
:width: 700px
```

*Figure: complete electrical connections, with two electricity meters and the DHW status sensor.*

- Plug the 3-pin green terminal block into the **DHW** input on the emonHP.
- Connect the sensor's 230 V wires to the **neutral** and the **switched live** that drives the diverter valve to hot water (usually the black or brown wire). It is usually easiest to make these connections at the same terminals on the heat pump controller.
- For Viessmann Vitocal 150A/100A heat pumps, see the [Viessmann DHW status wiring guide (PDF)](https://files.openenergymonitor.org/vi-dhw-status.pdf).

The sensor can be added after installation: once it's connected, tell us and we'll update the configuration remotely.

## emonHP datalogger

The emonHP must have a reliable internet connection. We recommend wired Ethernet.

1. Plug the heat meter and electricity meter readers into any of the four USB ports.
2. Connect the Ethernet cable (recommended). If you can't run a cable, a [powerline Ethernet extender](https://shop.openenergymonitor.com/powerline-ethernet-extender) is the next best option; WiFi is possible (see [WiFi](setup.md#wifi)).
3. Plug in and switch on the 5 V USB-C power supply.

The LCD shows the network status; press the top button to step through the pages. Within a few minutes, data should appear in the emoncms.org account (see [Viewing your data](setup.md#viewing-your-data)). If it doesn't, see [Troubleshooting](troubleshooting.md).
