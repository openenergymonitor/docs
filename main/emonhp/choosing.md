# Choosing meters and options

Choose the meters when ordering, so we can set them up before shipping. If you're unsure, send us the heat pump make and model, its rated output (kW), whether the supply is single- or three-phase, and a schematic if you have one: we can mark up where the meters go.

## How many electricity meters?

Every circuit that powers part of the heat pump system needs its own meter, so that the COP includes everything the heat pump uses.

| Set-up | Meters |
|---|---|
| Outdoor unit only, with the circulation pump inside the outdoor unit | 1 |
| Indoor control unit or circulation pump(s) on a separate circuit (e.g. NIBE, Samsung, Mitsubishi, or a secondary pump) | 2 |
| Also a separately fed booster or immersion heater that you want counted (e.g. some Daikin and Viessmann units) | 3 |
| Three-phase heat pump | 1 three-phase meter |
| Cascade (two or more outdoor units) | One per outdoor unit, plus one for shared controls or pumps: contact us |

One shared meter on a multi-unit site only gives a combined COP.

The standard meter is the SDM120 Modbus MID meter (45 A, single phase). We recommend the Modbus version of the SDM120 rather than the M-Bus version, which we have found less reliable.

## Which heat meter?

Use an inline heat meter: clamp-on (ultrasonic strap-on) meters are not accurate enough for COP measurement. Size it from the heat pump's output and flow rate, keeping the pressure drop low (our recommended meters stay below about 0.5 m head):

| Meter | Heat pump output |
|---|---|
| Axioma DN20 | up to about 10 kW |
| Axioma DN25 | up to about 17 kW |
| Axioma DN32 | above 17 kW |
| Sontex 789 DN20 (glycol) | up to about 7 kW, glycol systems |

Hydraulic separation (a buffer or low-loss header) can allow a smaller meter on the heat pump side. Check the pressure drop at your design flow rate with the [heat meter pressure drop calculator](https://openenergymonitor.org/tools/heatmeter_pressure_drop), and see the [guide to selecting a heat meter](https://github.com/openenergymonitor/HeatpumpMonitor/blob/master/selectingheatmeter.md).

If the hot water has its own outlet from the heat pump and you want it metered separately, add a second heat meter. Both can share the one M-Bus reader.

### Glycol

Glycol lowers the heat capacity of the fluid, so a standard heat meter, which assumes water, over-reads in a glycol system. If your system uses glycol, the meter must be calibrated for the exact glycol type and mix: tell us the brand and percentage before we ship (the Sontex 789 is our glycol option).

Where you're still deciding, we suggest avoiding glycol: it lowers efficiency and costs more. Antifreeze valves on the outdoor pipework, together with the heat pump's own frost protection, usually protect against freezing.

## Fittings

The heat meter has flat-faced threaded ends and its temperature sensor needs a pocket (sensor tee) on the other pipe. Options in the shop include:

- 28 mm compression or M-Press sensor tees (1/2" BSP)
- the same with a pair of 28 mm couplers for the meter body
- 35 mm M-Press sensor tee

```{image} img/heat-meter-fittings.jpg
:width: 600px
```

*An Axioma DN20 with flat-faced to 3/4" BSP adaptor, 3/4" BSP to 28 mm compression coupler, and the temperature sensor with an M10 to 1/2" BSP adaptor into a 28 mm tee. Fitting sizes depend on the meter.*

## Other options

- **DHW status sensor**: included as standard. Kits bought before July 2024 can add it with the DHW status sensor retrofit kit.
- **Indoor wireless temperature sensor** (emonTH): room temperature and humidity, shown on the dashboard. We can't read the heat pump's own room sensors.
- **Hot water cylinder temperature sensor**.
- **DIN enclosure** (2 or 4 module) for the electricity meters.
- **Powerline Ethernet extender**: a wired connection through the mains wiring where running a network cable isn't practical.

## Using meters you already have

If you already have compatible M-Bus heat or Modbus electricity meters, order the bundle with "none" for those meters. We set up as much as we can before shipping and finish the configuration remotely once the meters are connected. Send us the meter models and their M-Bus/Modbus addresses.

Supported meters and their configuration are listed in the [emonHub interfacers guide](https://docs.openenergymonitor.org/emonhub/emonhub-interfacers.html#m-bus-reader-for-heat-meters).

## When ordering

We need:

- the heat pump make and model
- the installation postcode (used for local weather data on HeatpumpMonitor.org)
- a new emoncms.org username for the system's account
- whether you are the installer or the householder. Installers can have systems set up under their own account: see [Installers](setup.md#installers).
- WiFi network name and password, if you can't use Ethernet, so we can pre-provision the WiFi.

Fitting the monitor while the heat pump is being installed is easiest. Fitting it later is possible, but at least part of the system will need draining to fit the heat meter.
