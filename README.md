# 4-Layer ESP32-C3 IoT Sensor Board

A compact 4-layer board built around the ESP32-C3-WROOM-02 module. It combines USB-C power and programming, Li-Po charging with load sharing, a 3.3 V LDO, and an on-board sensor set: a BME280 for temperature, humidity, and pressure, a TEMT6000 ambient light sensor, and a CMC-5042PF-AC microphone with a MAX4466 preamp. It also includes a full-size SD slot, 4 MB SPI flash, and an OLED connector.

Designed in KiCad 10.0.5.

![3D PCB render](IMAGES/3D_PCB.png)

## Highlights

- ESP32-C3 with CP2102N USB-UART and automatic reset/boot control
- USB-C input with PolyFuse protection and USBLC6-2SC6 ESD suppression
- MCP73871 Li-Po charger with power-path load sharing
- LM1117-3.3 LDO regulating the 5 V rail to 3.3 V
- Microphone chain: CMC-5042PF-AC → MAX4466 preamp → ESP32 ADC
- BME280 and OLED on I²C, TEMT6000 on an analog input
- Full-size SD card in SPI mode, plus W25Q32 4 MB NOR flash
- Test points and a GPIO breakout header

## Specifications

| Parameter | Value |
|---|---|
| MCU | ESP32-C3-WROOM-02 |
| Input | 5 V USB-C |
| Battery | Single-cell Li-Po, JST B2B-PH connector |
| Regulator | LM1117MPX-3.3 |
| Layers | 4 |
| Track widths | 0.2 to 0.6 mm, set per net class |
| Clearance | 0.15 mm on signals, 0.2 mm on power and GND |
| Minimum drill | 0.3 mm |
| Design tool | KiCad 10.0.5 |

## Layer stackup

| Layer | Name | Role |
|---|---|---|
| 1 | F.Cu | Top signal layer and components |
| 2 | In1.Cu | Power plane, split into 3V3, 5V_USB, and VBUS |
| 3 | In2.Cu | Solid GND reference plane |
| 4 | B.Cu | Bottom signal layer |

The solid ground plane gives every signal layer a continuous return path. The split power plane keeps 3.3 V, 5 V, and VBUS separate, so they can't short together.

## Schematic

The design is split into hierarchical sheets.

### Root: power

![Root sheet](IMAGES/ROOT.png)

USB-C input with PolyFuse, the MCP73871 Li-Po charger with load sharing, the LM1117-3.3 regulator, charge status LEDs, the power indicator, and the battery connector.

### ESP32-C3

![ESP32-C3 sheet](IMAGES/ESP32_CONNECTORS.png)

The ESP32-C3-WROOM-02 module, CP2102N USB-UART bridge, USB ESD protection, full-size SD card slot, SPI flash, and test points.

### Sensors

![Sensors sheet](IMAGES/SENSORS.png)

- **BME280:** I²C with 4.7 kΩ pull-ups on SDA and SCL
- **TEMT6000:** phototransistor with a 10 kΩ load to 3.3 V
- **Microphone preamp:** the MAX4466 gain is 1 + R31/R30 = 1 + 100 kΩ / 10 kΩ ≈ 11 (about 21 dB). IN+ is biased to about 1.65 V by R27 and R29, with C16 filtering the bias node.

### User interface

![User interface sheet](IMAGES/USERINTERFACE.png)

OLED connector on I²C, BOOT and RESET buttons, the Q2/Q3 auto-program transistors, and a GPIO breakout header (GPIO8, GPIO18, GPIO19).

## PCB layout

![PCB layout](IMAGES/PCB_2.png)

- Power is routed on In1.Cu, with each rail kept on its own copper region.
- GND vias connect directly to the solid plane on In2.Cu.
- Net classes separate sensor data, control, USB data, SPI, I²C, GPIO, VBUS, 5 V, 3.3 V, and GND, each with its own width and clearance.

## Design notes

- **Ground:** A solid GND plane on In2.Cu, with GND vias tied directly to it.
- **Preamp feedback:** C19 sits in series with R30, so the feedback network blocks DC. The 11× gain applies above roughly 16 Hz, and the output sits near mid-supply at DC.
- **Charging:** The MCP73871 powers the board from USB while charging the battery at the same time. When USB is removed, the load switches to the battery.

## Status

- [x] Schematic complete
- [x] Layout complete
- [x] DRC clean
- [x] DFM clean
- [ ] Assembly and bring-up

## Known issues / next revision

- Confirm the intended DC behavior of the preamp feedback. C19 in series with R30 makes the gain frequency-dependent.

## Repository structure

```
├── 4_LAYER_IOT_ESP.kicad_pro      KiCad project
├── 4_LAYER_IOT_ESP.kicad_sch      root sheet
├── esp32-c3-02.kicad_sch          ESP32-C3 sheet
├── Sensors.kicad_sch              sensors sheet
├── user_interface.kicad_sch       user interface sheet
├── 4_LAYER_IOT_ESP.kicad_pcb      board layout
├── ESP32_PROJECT_GERBER.zip       fabrication files
├── BOM.csv                        bill of materials
├── IMAGES/                        renders and schematic screenshots
└── PRODUCTS/                      product photos
```

## Building

Open `4_LAYER_IOT_ESP.kicad_pro` in KiCad 10. Library paths are relative to the project folder. If a symbol or footprint is reported missing, check Preferences → Manage Symbol Libraries and Manage Footprint Libraries.

## Credits

Started from the Tech Explorations KiCad ESP32-C3 tutorial. The power section, sensor conditioning, and 4-layer layout were extended from there.
