# Troubleshooting

```{note}
If data has stopped, please contact us before rebooting the emonHP. We can usually see what happened remotely, and a reboot can hide the cause.
```

## No data at all

If nothing is updating on emoncms.org, the emonHP is probably offline.

- Check the power supply and that the LCD is on.
- Check the network: the LCD shows the Ethernet and WiFi status (press the button to step through the pages). If you have a new router or changed the WiFi password, reconnect it: see [WiFi](setup.md#wifi).
- If WiFi is unreliable, use Ethernet or a powerline Ethernet extender.

## Heat data missing, electricity data fine

The M-Bus link to the heat meter is the likely cause.

- Check the heat meter has power (Axioma and Supercal5 meters need a 230 V supply) and its display is on.
- Check the M-Bus wires are secure at the meter and the reader.
- Route the M-Bus cable away from mains cables.
- Try a different USB cable between the M-Bus reader and the emonHP: we've seen a faulty cable make the reader keep reconnecting.

## Heat reads zero or low while the heat pump is running

- **Air in the system** stops ultrasonic heat meters measuring flow, so heat drops to zero, often towards the end of a hot water cycle when the flow is hottest. See {doc}`Removing air from heating systems </heatpumps/removing_air>`.
- **Dirt** in the meter can cause erratic or low readings. Clean the meter; if that doesn't help, contact us.
- Check the meter is on the primary pipework before any diverter valve or buffer, with the flow arrow the right way: see [Heat meter](install.md#heat-meter).

## An electricity meter isn't being read

- Check the meter has power and its display is on.
- Check the RS485 wiring (GND, A+, B-) and that the USB to RS485 reader is plugged in.
- Each meter on the bus needs its own Modbus ID, and the IDs must match the emonHP configuration (we supply them as 1, 2, 3...). New SDM120s all ship as ID 1, so a second meter bought separately clashes with the first. To check or change an SDM120's ID, use the front button to step to the ID screen and hold it until the digits flash, then step the value; see the SDM120 user manual for saving the setting.
- A meter reading 0 W while the heat pump runs may be on the wrong circuit, or the circuit may be wired through the wrong terminals (mains in on 1 and 3, load on 2 and 4).

## Hot water shows as running when it isn't

The DHW status input is sensitive, and a small leakage or induced voltage on the diverter valve's switched live (for example with several valves on one circuit) can trigger it. An RC snubber across the input usually fixes it, or the input can be driven through a 230 V relay or contactor; contact us and we can supply one.

To tidy up past data, correct the feed in the emoncms graph editor, then reload the My Heatpump app data and the HeatpumpMonitor.org system data.

## Spikes or impossible values

Contact us with the system's username and we'll remove them. If you can log in to the account, the {doc}`post-processing module </emoncms/postprocess>` can also clean a feed.

## The COP differs from the heat pump's own figure

The emonHP uses MID-certified meters. Manufacturer figures aren't certified and often rely on clip-on temperature sensors and estimated flow rates, so they can read high or low.

## Still stuck?

Contact support@openenergymonitor.zendesk.com, call or WhatsApp 01286 800870, or ask on the [community forum](https://community.openenergymonitor.org).
