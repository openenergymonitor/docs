# System Overview

The OpenEnergyMonitor system has the capability to monitor electrical energy use / generation, temperature and humidity. It can also integrate with M-Bus and Modbus heat meters and other electricity meters for heat pump monitoring.

The units below can be configured to work for a variety of applications. The system is fully open-source, both hardware and software. 

## Current system 

![image](image/system-overview-flow.jpeg)

<a class="btn" href="https://shop.openenergymonitor.com">Buy in Shop</a>

### Introducing the emonPi3

A 6 channel electricity monitor with an integrated Raspberry Pi. Supports single or three-phase monitoring and wired temperature sensing. Can be used as a base-station for further sensor nodes. Full local or remote data logging and visualisation capability via EmonCMS. 

![emonpi3.png](img/emonpi3.png)

**Expand your system with:**

```{image} img/emontx5-min.png
:width: 50px
:align: left
```

**emonTx6:** A 6 channel electricity monitoring node. Transmits data via 433.92MHz radio to an emonPi3. Great for expanding an emonPi3 monitoring setup where more CT inputs are required either in the same location or in a different part of the building.<br><br>

```{image} img/emonth-min.png
:width: 50px
:align: left
```
**emonTH3:** A battery powered, wireless, room based temperature, humidity & Co2 (optional) monitoring node. Transmits data via 433.92MHz radio to an emonPi3.<br><br>

```{image} img/heatmeter-min.png
:width: 50px
:align: left
```
**emonHP: Heat Pump Monitoring** Use M-Bus and Modbus readers to read data from heat meters and other electricity meters with the emonHP. See [Level 3 Heat Pump Monitor Bundle](https://shop.openenergymonitor.com/level-3-heat-pump-monitoring-bundle-emonhp/).<br><br>

---

**Software:**

```{image} img/emoncms-min.png
:width: 50px
:align: left
```
**EmonCMS:** An open-source web application, for processing, logging and visualising energy, temperature and other data. Runs locally on the emonPi3, also available remotely via [emoncms.org](https://emoncms.org/).<br><br>

```{image} img/heatpumpmonitor.png
:width: 50px
:align: left
```
**[HeatPumpMonitor.org:](https://heatpumpmonitor.org/)** An open-source initiative to share and compare heat pump performance data from individual systems, contributed by users from around the world.<br><br> 


---

**Sensors:**


```{image} img/ctsensor.png
:width: 50px
:align: left
```
**CT sensor:** Current transformer. Used for measuring AC current. We use a non-invasive clip-on sensor for ease of installation and safety.
<br><br>

```{image} img/emonVs-min.png
:width: 50px
:align: left
```
**emonVs:**<br>Combined precision voltage sensor and power supply, sends voltage data and power to the emonPi3 and emonTx6 via RJ45.<br><br>

---

<p><b>Timeline</b></p>

OpenEnergyMonitor has developed and evolved different hardware solutions over time:

```{image} img/timeline_2026.jpeg
:width: 500px
:align: center
```

## RF Compatibility Overview

OpenEnergyMonitor devices communicate over sub-GHz ISM radio bands using two core compatibility layers: **radio packet format** (firmware protocol) and **exact center frequency** (especially within the 433 MHz band). Transmitter and receiver devices must match on **both**, as well as Network Group (default `210`) to exchange data.

### Hardware Compatibility Table

| Hardware Device | RF Transceiver | Default Format | Other Supported Formats | Default Frequency | Frequency Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **emonTH3** | RFM69CW | LowPowerLabs (LPL) | None (LPL only) | **433.92 MHz** | Supports `433.00 MHz` legacy compatibility mode via serial command `x1` |
| **emonPi3 / emonTx6** | RFM69CW | LowPowerLabs (LPL) | None (LPL only) | **433.92 MHz** | Supports `433.00 MHz` legacy compatibility mode via serial command `x1` |
| **emonPi2 / emonTx5** | RFM69CW | LowPowerLabs (LPL) | JeeLib Native (via custom firmware) | **433.00 MHz** | Firmware update available to shift to **433.92 MHz** to match emonPi3/Tx6 |
| **emonTx4** | RFM69CW | LowPowerLabs (LPL) | JeeLib Native, JeeLib Classic | **433.00 MHz** | Firmware update available for **433.92 MHz**; hardware bands: 433 / 868 / 915 MHz |
| **emonTH2** | RFM69CW | JeeLib Classic | LowPowerLabs (LPL), JeeLib Native | **433.00 MHz** | LPL firmware available for both `433.00 MHz` and `433.92 MHz` |
| **emonBase V2 (RFM69SPI)** | RFM69CW (SPI) | LowPowerLabs (LPL) | JeeLib Classic (not supported) | **433.00 MHz** / **433.92 MHz** | Uses `freqBand = 49` (433.92 MHz) or `43` (433.00 MHz) in emonHub SPI interfacer |
| **emonBase (RFM69Pi)** | RFM69CW | JeeLib Classic | LowPowerLabs (LPL), JeeLib Native | **433.00 MHz** | Reflashable via emonCMS Admin UI; requires updated LPL firmware for 433.92 MHz |
| **emonPi (Original)** | RFM69CW | JeeLib Classic (Discrete) | LowPowerLabs (LPL), JeeLib Native (CM firmware) | **433.00 MHz** | Continuous Monitoring (`emonPi_CM`) firmware drops JeeLib Classic support |
| **emonTx V3.2 / V3.4** | RFM69CW | JeeLib Classic | LowPowerLabs (LPL), JeeLib Native | **433.00 MHz** | Hardware variants also exist for 868 MHz and 915 MHz |
| **emonTx V2 / Shield / GLCD** | RFM12B or RFM69CW | JeeLib Classic | JeeLib Native (RFM69CW only) | **433.00 MHz** | **RFM12B** chips are locked to JeeLib Classic and cannot run LPL or Native |

---

### Key Compatibility Rules

* **Packet Formats Are Not Interoperable:**
  * **LowPowerLabs (LPL):** Current standard used across modern AVR-DB hardware (emonTx4, emonTx5, emonTx6, emonPi2, emonPi3). Supports AES encryption and packet acknowledgment/retry.
  * **JeeLib Native (`rfm69n`):** Transitional format introduced for continuous monitoring (`emonLibCM`) on RFM69CW modules.
  * **JeeLib Classic:** Legacy format originally written for older RFM12B transceivers. Cannot communicate with default emonPi2/3 or emonTx4/5/6 setups without reflashing one side or running a dual-receiver setup.
* **433.00 MHz vs. 433.92 MHz Split:**
  * Legacy JeeLib firmware transmitted at **433.00 MHz** (slightly below the legal 433.05–434.79 MHz ISM band edge).
  * Newer hardware (**emonPi3** and **emonTx6**) defaults to **433.92 MHz**. Older LPL units (emonTx4, emonTx5, emonPi2, emonTH2) ship at 433.00 MHz and will not communicate with an emonPi3/Tx6 out of the box unless you either update their firmware to 433.92 MHz or toggle compatibility mode (`x1`) on the emonPi3/Tx6.
* **Regional Hardware Bands (433 / 868 / 915 MHz):** While the radio transceiver chip can be configured via software, the antenna matching network on the PCB is tuned for a specific frequency band. Operating an 868 MHz or 915 MHz board on 433 MHz results in severe range loss.
