# Technical guide: emonHP software

The emonHP bundle comes pre-provisioned with remote support included: we aim to make it as easy to use as possible. At the same time, the system is open source, and we'd like to support users who wish to get involved at a more technical level. This guide covers rebuilding from a standard emonSD image, changing the emonHub configuration, and setting meter addresses.

```{note}
This guide is for the emonHP with external USB M-Bus and RS485 readers. It applies to the current kit, built on the [emonHP mini interface board](hardware.md) since February 2025, and to earlier kits built on the emonPi2, which uses the same Raspberry Pi pins. You need SSH access (please contact us quoting your order ID for credentials) and should be comfortable editing configuration files on a Raspberry Pi.
```

## How the emonHP image differs from emonSD

The emonHP runs a standard emonSD image with a few changes.

| | emonHP image | Standard emonSD download |
|---|---|---|
| emonHub configuration | `emonhp.default.emonhub.conf`: M-Bus heat meter, Modbus electricity meter, DHW input, emoncms.org posting | The emonPi3 default (`emonpi3.default.emonhub.conf`) |
| Factory default emonHub config (restored by `factoryreset`) | The emonHP config | The emonPi3 config |
| Boot configuration (`config.txt`) | emonHP board (same as emonPi2): one-wire on GPIO17 | emonPi3 hardware: GPIO17 held low, one-wire on GPIO27 and GPIO22 |
| M-Bus tools | `libmbus` built and installed (`mbus-serial-scan` and friends), and `~/emonhp-utils` | Not included (the usefulscripts M-Bus tools below are in both) |
| Set up when we provision a kit | emoncms.org API key, meter addresses, local Emoncms login, remote support access | Nothing: you register your own local account |
| emonPi LCD | `emonhp` branch: adds an "emonHP Data" page showing live heat pump power readings, OLED boot splash screen, faster display updates | Standard `stable` branch |
| Unchanged | emonSD version file and updates, hostname, SSH disabled until enabled, WiFi access point | |

```{note}
Work is underway on the `unify-lcd` branch of emonPiLCD to auto-detect the heat pump node and switch LCD pages dynamically, which would remove the need for a separate `emonhp` branch.
```

```{note}
Most emonHP images use the standard emonSD version file notation (e.g. `emonSD-10Mar26`). Some earlier images used `emonHP-20Nov23`, which was not on the safe-update list. We have now added it. If you still see the "emonHP image cannot be updated" error, please let us know.
```

Remote support access and our provisioning are only on kits we set up. On a self-built image we can still help on the forum, but we can't log in to check or fix it remotely.

## Before you start: save your settings

If you are reflashing an emonHP we supplied, save its emonHub configuration first. It holds your emoncms.org API key and meter addresses:

```
sudo cp /etc/emonhub/emonhub.conf ~/emonhub.conf.emonhp-backup
```

Copy it off the Pi (for example with `scp`), or copy the text from **Setup > EmonHub > Edit config** in the local Emoncms. To keep local data as well, make a backup with the {doc}`backup module </emoncms/import>`.

## Converting a standard emonSD image

### 1. Flash the image

Download the latest image from the {doc}`emonSD download page </emonsd/download>` and flash it as described there. Enable SSH by creating an empty file named `ssh` on the boot partition, or with a long press of the LCD button. Log in as `pi` (default password `emonsd`) and change the password with `passwd`.

### 2. Set the boot configuration for the emonHP board

Current emonSD images are set up for emonPi3, which holds GPIO17 low and uses GPIO27 and GPIO22 for one-wire. On the emonHP, GPIO22 is the DHW status input and one-wire temperature sensors are on GPIO17 (see the [GPIO table](hardware.md#raspberry-pi-gpio)). The emonHP board uses the same pins as the emonPi2, so change `config.txt` to the emonPi2 settings:

```
sudo sed -i -e '/^# emonSD: emonPi3 only/d' -e '/^gpio=17=op,dl/d' -e '/^dtoverlay=w1-gpio/d' /boot/firmware/config.txt
echo "dtoverlay=w1-gpio,gpiopin=17" | sudo tee -a /boot/firmware/config.txt
sudo reboot
```

Check the end of the file afterwards with `tail /boot/firmware/config.txt`: the new line should be in the `[all]` section.

### 3. Install the emonHP emonHub configuration

Copy in the emonHP default and save it as the factory default, so `factoryreset` restores it rather than the emonPi3 config:

```
sudo cp /opt/openenergymonitor/emonhub/conf/emonhp.default.emonhub.conf /etc/emonhub/emonhub.conf
sudo sed -i "s/loglevel = DEBUG/loglevel = WARNING/" /etc/emonhub/emonhub.conf
sudo cp /etc/emonhub/emonhub.conf /etc/emonhub/emonhub.conf.factory
sudo chmod 666 /etc/emonhub/emonhub.conf
sudo systemctl restart emonhub
```

Then, in the local Emoncms (**Setup > EmonHub > Edit config**), or from your backup:

- set `apikey` in `[[emoncmsorg]]` to the **write API key** of your emoncms.org account (on its **My Account** page), or set `senddata = 0` if you only want to log locally
- set the meter addresses to match your meters (see [emonHub configuration](#emonhub-configuration))

Check **Setup > EmonHub > View log** for errors, and **Inputs** for data arriving.

### 4. Set up Emoncms and the My Heatpump app

On first visit to the local Emoncms, register an account: the first account becomes the administrator. Inputs appear under these nodes:

| Node | Inputs | Source |
|---|---|---|
| `heatpump` | `electric_Power`, `electric_Energy` | SDM120 electricity meter |
| `heatpump` | `heatmeter_Power`, `heatmeter_Energy`, `heatmeter_FlowT`, `heatmeter_ReturnT`, `heatmeter_FlowRate` (some meters send more) | M-Bus heat meter |
| `gpio` | `pin15` | DHW status input |
| `sensors` | one per sensor | One-wire temperature sensors, e.g. hot water cylinder |

Set up the input processing and feeds with the emonHP device templates. Do this on each account that should log the data: emoncms.org, the local Emoncms, or both. On the **Inputs** page, click the cog icon on the node header, choose the template under **OpenEnergyMonitor > emonHP**, then click **Save & Initialize** (see {doc}`Devices </emoncms/devices>`):

| Node | Template | Feeds created |
|---|---|---|
| `heatpump` | **1x electric, 1x heat**, or **2x electric, 1x heat** if you have a [second electricity meter](#adding-a-second-electricity-meter) | `heatpump_elec`, `heatpump_elec_kwh`, `heatpump_heat`, `heatpump_heat_kwh`, `heatpump_flowT`, `heatpump_returnT`, `heatpump_flowrate` |
| `gpio` | **DHW Diverter digital** | `heatpump_dhw` |

These are the default My Heatpump feed names, so the app finds them. The templates also convert the heat meter flow rate from m³/h to the l/min the app expects. If you set up the feeds by hand instead, add a ×16.67 scale before logging `heatmeter_FlowRate`. The 2x electric template adds the two meters together into `heatpump_elec` and `heatpump_elec_kwh`.

The one-wire sensors have no template: log any you want to a feed by hand. The full list of feed names is on the {doc}`Apps page </emoncms/apps>`. Then add the **My Heatpump** app.

### 5. Optional: M-Bus tools from libmbus

The emonHP image includes `libmbus`, whose `mbus-serial-scan` and `mbus-serial-request-data` tools are handy for finding and reading M-Bus meters. To add them to a standard image:

```
sudo apt-get install -y build-essential autoconf automake libtool libltdl-dev
git clone https://github.com/rscada/libmbus.git ~/libmbus
cd ~/libmbus && ./build.sh && sudo make install && sudo ldconfig
```

The Python tools in usefulscripts (below) do most of the same jobs without this.

## emonHub configuration

The emonHP configuration is in the emonHub repository at [conf/emonhp.default.emonhub.conf](https://github.com/openenergymonitor/emonhub/blob/master/conf/emonhp.default.emonhub.conf). Its interfacers:

| Interfacer | Reads | Notes |
|---|---|---|
| `[[emoncmsorg]]` | | Posts all inputs to emoncms.org every 30 s. Needs your write API key. |
| `[[SDM120]]` | SDM120 electricity meter(s) over Modbus RS485, 9600 baud | `device = /dev/ttyACM*` matches the USB RS485 reader. One `[[[[[name]]]]]` block per meter, each with its own `address`. |
| `[[MBUS]]` | Heat meter(s) over M-Bus, 2400 baud | Finds the USB M-Bus reader by USB ID (`device_vid = 1659`, `device_pid = 9123`). One block per meter with its `address` and `type`. |
| `[[digital]]` | DHW status input | `pins = 15` (physical pin 15, GPIO22), inverted so 1 means hot water. |
| `[[SPI]]` | RFM69 radio on the emonHP board | For wireless sensors such as an emonTH room sensor. `selPin = 16` and `resetPin = 24` are its physical pins (the same as the emonPi2). |
| `[[MQTT]]` | | Passes inputs to the local Emoncms. |
| `[[DS18B20]]` | One-wire temperature sensors on GPIO17 | Node `sensors`. |

Read intervals are 10 s. Meter types, registers and other options are covered in the {doc}`emonHub interfacers guide </emonhub/emonhub-interfacers>`.

### Adding a second electricity meter

Each meter needs its own Modbus ID (see [Meter tools](#meter-tools)). Add a second block under `[[[[meters]]]]` in `[[SDM120]]`:

```
            [[[[meters]]]]
                [[[[[electric]]]]]
                    address = 1
                    registers = 12, 72
                    names = Power, Energy
                    precision = 1, 3
                [[[[[electric2]]]]]
                    address = 2
                    registers = 12, 72
                    names = Power, Energy
                    precision = 1, 3
```

The inputs are `electric2_Power` and `electric2_Energy`. To include both meters in `heatpump_elec`, use the **2x electric, 1x heat** device template (see [step 4](#4-set-up-emoncms-and-the-my-heatpump-app)), or log them separately and combine them with the post-processing module. Several SDM120 meters need emonHub 2.3.4 or later.

### Adding a second heat meter

Wire it to the same M-Bus reader, give it a different M-Bus address and add a block under `[[MBUS]]`:

```
            [[[[meters]]]]
                [[[[[heatmeter]]]]]
                    address = 1
                    type = standard
                [[[[[heatmeter2]]]]]
                    address = 2
                    type = standard
```

### Pinning the reader by its serial number

The default configuration finds the readers by `ttyACM*` or by USB ID. This usually works, but the port names can change between reboots, and any other USB serial device can be picked up by mistake. We recommend pinning each interfacer to its reader's `/dev/serial/by-id/` path, which includes the adapter's serial number and stays the same across reboots and USB ports. If you replace a reader, update the path to the new one's serial number.

List the connected adapters:

```
ls /dev/serial/by-id/
```

For example:

```
usb-1a86_USB_Single_Serial_56D1092300-if00
usb-Prolific_Technology_Inc._USB-Serial_Controller_DNDIb147612-if00-port0
```

The `1a86_USB_Single_Serial` entry is the RS485 (Modbus) reader and the `Prolific` entry is the M-Bus reader. If you have more than one of a type, unplug one and list them again to see which is which.

In **Setup > EmonHub > Edit config**, set `device` in each interfacer's `[[[init_settings]]]` to the full path, and comment out the line it replaces:

```
    [[SDM120]]
        Type = EmonHubMinimalModbusInterfacer
        [[[init_settings]]]
            device = /dev/serial/by-id/usb-1a86_USB_Single_Serial_56D1092300-if00
            #device = /dev/ttyACM*
            baud = 9600
```

```
    [[MBUS]]
        Type = EmonHubMBUSInterfacer
        [[[init_settings]]]
            device = /dev/serial/by-id/usb-Prolific_Technology_Inc._USB-Serial_Controller_DNDIb147612-if00-port0
            #device_vid = 1659
            #device_pid = 9123
            baud = 2400
```

Save, then check **Setup > EmonHub > View log** for errors. Each reader needs its own interfacer, for example a second `[[SDM120_2]]` interfacer for a second RS485 reader.

## Meter tools

The [usefulscripts](https://github.com/emoncms/usefulscripts) repository, already installed on emonSD at `/opt/emoncms/modules/usefulscripts`, has scripts for checking meters and setting their addresses.

```{important}
Stop emonHub before running these, as only one program can use a reader at a time: `sudo systemctl stop emonhub`. Start it again afterwards with `sudo systemctl start emonhub`.
```

On the emonHP the M-Bus reader is normally `/dev/ttyUSB0` and the RS485 reader `/dev/ttyACM0`. List them with `ls /dev/serial/by-id/`.

### M-Bus (heat meters): `usefulscripts/mbus`

Run them from that folder. Most read the serial port, baud rate and address from `config.ini` if present (copy `example.config.ini`), or ask for them.

```
cd /opt/emoncms/modules/usefulscripts/mbus
python3 mbus_scan.py
```

| Script | Use |
|---|---|
| `mbus_scan.py` | Checks every primary address (0 to 253) and lists the ones that answer. Takes about 4 minutes. |
| `mbus_check_address.py` | Checks whether a meter answers at one address. |
| `mbus_set_address.py` | Changes a meter's primary address (asks for the current one, default 254, the broadcast address, which works with only one meter connected). |
| `mbus_set_baud.py` | Changes a meter's baud rate (e.g. from 4800 to the 2400 emonHub expects). |
| `mbus_request_data_5b.py`, `mbus_request_data_7b.py` | Request a data frame and print the decoded records, useful for seeing what a meter reports. Some meters (e.g. Sontex 789) switch between data modes with these: see [Extra config for Sontex 789 & Supercal5](https://docs.openenergymonitor.org/emonhub/emonhub-interfacers.html#extra-config-for-sontex-789-supercal5). |
| `mbus_set_page.py` | Selects the data page on meters that have several. |
| `mbus_app_reset.py` | Sends an application reset. |
| `set_emonhub_mbus_device.sh` | Pins the `[[MBUS]]` interfacer to the reader's by-id path, if only one adapter of that type is connected (see [above](#pinning-the-reader-by-its-serial-number)). |

With libmbus installed, `mbus-serial-scan -b 2400 /dev/ttyUSB0` does the same as `mbus_scan.py`.

Many meters can also show or set their M-Bus address from their own display menu: see the meter's manual.

### Modbus (electricity meters): `usefulscripts/modbus`

```
cd /opt/emoncms/modules/usefulscripts/modbus
python3 scan.py
python3 sdm120_set_address.py
```

| Script | Use |
|---|---|
| `scan.py` | Looks for SDM120 meters at IDs 1 to 100 on `/dev/ttyACM0` at 9600 baud and prints each one's voltage. Edit `PORT` at the top if your reader is elsewhere. |
| `sdm120_set_address.py` | Changes an SDM120's Modbus ID: asks for the port, current ID and new ID, checks the meter answers, asks for confirmation, then checks it answers at the new ID. If it doesn't, power-cycle the meter and scan again. |
| `set_emonhub_modbus_device.sh` | Pins the Modbus interfacer(s) to the reader's by-id path, if only one adapter of that type is connected (see [above](#pinning-the-reader-by-its-serial-number)). |

New SDM120 meters all ship with ID 1, so when you add a meter, connect it on its own first, change its ID, then connect it to the bus with the others. The ID can also be set with the SDM120's front button: see its user manual.
