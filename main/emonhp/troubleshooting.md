# Troubleshooting

## No data at all

If nothing is updating on emoncms.org, the emonHP is probably offline.

- Check the power supply and that the LCD is on.
- Check the network: the LCD shows the Ethernet and WiFi status (press the button to step through the pages). If you have a new router or changed the WiFi password, reconnect it: see [WiFi](setup.md#wifi).
- If WiFi is unreliable, use Ethernet or a powerline Ethernet extender.

## Heat data missing, electricity data fine

The M-Bus link to the heat meter is the likely cause.

- Check the heat meter has power (Axioma and Supercal5 meters need a 230 V supply) and its display is on.
- Check the M-Bus wires are secure at the meter and the reader.
- If more than one heat meter shares the M-Bus reader, each meter needs its own M-Bus ID, and the IDs must match the emonHP configuration (we set them if the meters were bought as part of the bundle).
- Keep the M-Bus cable at least 5 cm away from mains cables. For long runs it should be unshielded twisted pair, at least 0.5 mm²; ordinary 2-core flex is fine for short runs. See [M-Bus connection](install.md#m-bus-connection).

## Heat reads zero or low while the heat pump is running

- **Air in the system** stops ultrasonic heat meters measuring flow, so heat drops to zero, often towards the end of a hot water cycle when the flow is hottest. See {doc}`Removing air from heating systems </heatpumps/removing_air>`.
- **Dirt** in the meter can cause erratic or low readings. Clean the meter; if that doesn't help, contact us.
- Check the meter is on the primary pipework before any diverter valve or buffer, with the flow arrow the right way: see [Heat meter](install.md#heat-meter).
- Check the temperature sensors are on the right pipes: the sensor pocket goes on the opposite pipe to the meter body, and on larger Axioma meters (DN25 and above) the red sensor goes on the primary flow and the blue on the primary return. A swapped or misplaced sensor gives wrong heat readings.

## An electricity meter isn't being read

- Check the meter has power and its display is on.
- Check the RS485 wiring (GND, A+, B-) and that the USB to RS485 reader is plugged in. Keep the Modbus cable at least 5 cm away from mains cables; for long runs use shielded cable such as shielded Cat5, at least 0.2 mm² (3-core flex is fine for short runs).
- Check the terminals are tight: power terminals to 1.5 Nm and Modbus terminals to 0.4 Nm. With the supply isolated, tug each wire to check it is clamped.
- Each meter on the bus needs its own Modbus ID, and the IDs must match the emonHP configuration (we supply them as 1, 2, 3...). New SDM120s all ship as ID 1, so a second meter bought separately clashes with the first. To check or change an SDM120's ID, use the front button to step to the ID screen and hold it until the digits flash, then step the value; see the SDM120 user manual for saving the setting.
- Check each meter is on the right circuit: meter 1 on the circuit feeding the outdoor unit, meter 2 (optional) on the indoor control unit and pump(s), and meter 3 (optional) on a booster heater. See [Electricity meters](install.md#electricity-meters).
- A meter reading 0 W while the heat pump runs may be on the wrong circuit, or the circuit may be wired through the wrong terminals (mains in on 1 and 3, load on 2 and 4).

## Still stuck?

Contact support@openenergymonitor.zendesk.com, call or WhatsApp 01286 800870, or ask on the [community forum](https://community.openenergymonitor.org).
