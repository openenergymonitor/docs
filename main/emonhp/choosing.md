# Choosing meters and options

## How many electricity meters?

The number of meters you need depends on the measurement boundary you want to achieve: which parts of the heat pump system's electricity use are included in the COP. The boundaries, defined by SEPEMO (Seasonal Performance factor and Monitoring for heat pump systems), are:

- **H1**: the heat pump compressor only
- **H2**: the compressor plus the source fan(s) or brine pump(s)
- **H3**: H2 plus auxiliary energy such as backup or immersion heaters
- **H4**: H3 plus building circulation pump(s) or fans

We recommend the **H4 boundary**, which counts everything the heat pump system uses and so gives the most representative COP/SPF. It is the boundary we use for fleet performance analysis on [HeatpumpMonitor.org](https://heatpumpmonitor.org).

A single meter can cover multiple circuits within your chosen boundary, apart from immersion heater or backup heater circuits, which ideally need their own dedicated meter so that the heat they deliver can be attributed correctly:

| Meters | Set-up |
|---|---|
| 1 | Outdoor unit only, circulation pump inside the outdoor unit, immersion heater not in use |
| 2 | Indoor control unit or circulation pump(s) on a separate circuit (e.g. NIBE, Samsung, Mitsubishi, or a secondary pump) |
| 3 | Also a separately fed booster or immersion heater that you want counted (e.g. some Daikin and Viessmann units) |
| 1 three-phase meter | Three-phase heat pump |
| One per outdoor unit | Cascade (two or more outdoor units), plus one for shared controls or pumps: contact us |

One shared meter on a multi-unit site only gives a combined COP.

Some heat pumps have indoor controls with a minimal power draw, so whether they are included in the metering makes little difference to the COP. On the Vaillant aroTHERM, for example, the indoor controller draws only 1–2 W in normal running, and its biggest internal load is the 9 W 3-port valve opened during hot water cycles, about 9 Wh per day ([forum measurements](https://community.openenergymonitor.org/t/vaillant-inbuilt-monitoring-vs-mid-meters/24230/34)). Leaving these unmetered typically changes annual SPF by only about 0.02–0.03 (under 1%), well within the metering error of the MID electricity and heat meters. It matters more on models where the indoor unit also powers the primary circulation pump, or where there are multiple pumps.

The standard meter is the SDM120 Modbus MID meter (45 A, single phase). We use the Modbus version of the SDM120 rather than the M-Bus version as we found this to be more reliable.

## Which heat meter?

There is a wide range of class 2 heat meters to choose from, covering nominal flow rates from small domestic sizes up to much larger capacities, so a meter can be matched to the heat pump's design flow rate while keeping the pressure drop low.

As a simple rule of thumb, select the meter by heat pump output:

| Meter | Heat pump output |
|---|---|
| Axioma DN20 | up to about 10 kW |
| Axioma DN25 | up to about 17 kW |
| Axioma DN32 | above 17 kW |
| Sontex 789 DN20 (glycol) | up to about 7 kW, glycol systems |

For a more nuanced approach, we have developed a [heat meter pressure drop calculator](https://openenergymonitor.org/tools/heatmeter_pressure_drop) that computes the pressure drop at your design flow rate across a range of meters, so you can compare the options directly rather than relying on the table above.

Hydraulic separation (a buffer or low-loss header) can allow a smaller meter on the heat pump side.

If the hot water has its own outlet from the heat pump and you want it metered separately, a second heat meter can be added. Both can share the one M-Bus reader.

### Glycol

Glycol lowers the heat capacity of the fluid, so a standard heat meter, which assumes water, over-reads in a glycol system. If your system uses glycol, the meter must be calibrated for the exact glycol type and mix: tell us the brand and percentage before we ship (the Sontex 789 is our glycol option).

If you're still deciding, it's increasingly common not to use glycol: it lowers efficiency and costs more. Antifreeze valves on the outdoor pipework, together with the heat pump's own frost protection, usually offer sufficient protection against freezing, especially in locations that don't suffer from regular power outages and in warmer, milder parts of the UK.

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

- **DHW status sensor**: included as standard. Kits bought before July 2024 can add it with the [DHW status sensor retrofit kit](https://shop.openenergymonitor.com/dhw-status-sensor-retrofit-for-emonhp-pre-july-2024/); kits bought from July 2024 onwards can add the [standard DHW status sensor](https://shop.openenergymonitor.com/dhw-status-sensor/).
- **Indoor wireless temperature sensor** (emonTH): room temperature and humidity, shown on the dashboard. We can't read the heat pump's own room sensors.
- **Hot water cylinder temperature sensor**.
- **DIN enclosure** (2 or 4 module) for the electricity meters.
- **Powerline Ethernet extender**: a wired connection through the mains wiring where running a network cable isn't practical.

## Using meters you already have

We're happy to support meters you already have, particularly if they're already installed: order the bundle with "none" for those meters, and we'll set up as much as we can before shipping and finish the configuration remotely once the meters are connected.

Please get in touch before ordering to double-check compatibility: send us the meter models and their M-Bus/Modbus addresses. Existing meters often need extra support time on our side, and if the configuration turns out not to be straightforward we may need to charge for a [managed service](https://shop.openenergymonitor.com/managed-service-1-unit-vyzg/) to cover the additional time, beyond the setup included as standard with the bundle.

Supported meters and their configuration are listed in the [emonHub interfacers guide](https://docs.openenergymonitor.org/emonhub/emonhub-interfacers.html#m-bus-reader-for-heat-meters).

## When ordering

We need:

- the heat pump make and model
- the installation postcode (used for local weather data on HeatpumpMonitor.org)
- a new emoncms.org username for the system's account
- whether you are the installer or the householder. Installers can have systems set up under their own account: see [Installers](setup.md#installers).

Fitting the monitor while the heat pump is being installed is easiest. Fitting it later is possible, but at least part of the system will need draining to fit the heat meter.
