# EC Sense USB I²C daughterboard — Rev B, 16-port layout

The 58 × 52 mm board uses **two copper layers** and sixteen vertical Molex PicoBlade 53398-0471 headers on the front. The GCT USB4120-03-C Type-C receptacle, CP2112 USB bridge, and USB ESD protector mount on the back. The receptacle remains centered near the bottom edge. Allow space below the board for the cable plug, the 6.5 mm receptacle body, and cable bend radius. Four M2.5 holes support the board during mating. The nominal stack is 1.0 mm FR-4 with 35 µm copper on each side.

The back uses a **GND-connected 45° copper mesh** behind the sensor banks. The mesh uses 0.40 mm copper lines and 0.65 mm gaps. A solid grounded zone surrounds the rear USB assembly, with an opposite-side ground pour under the short USB signals. Ground stitching vias tie the layers together. The filled rear mesh has no isolated copper islands. Through-hole pads use 0.25 mm thermal spokes and 0.20 mm relief gaps where they connect to a pour. Surface-mount pads connect directly.

## Electrical design

- The Silicon Labs CP2112-F03-GM is a USB device and runs the shared upstream I²C bus at 15 kHz after host initialization. The factory I²C clock is 100 kHz.
- Two TCA9548APWR devices serve eight ports each. U1 has A2:A0 = 000 and responds to 0x70. U2 has A2:A0 = 001 and responds to 0x71. Each has a reset pull-up and local 100 nF bypass capacitor. Each downstream port has its own SDA/SCL traces and 3.0 kΩ pull-ups. The upstream bus has one 4.7 kΩ pull-up on each line.
- The vertical USB port has independent 5.1 kΩ CC1/CC2 resistors and USBLC6-2SC6 USB ESD protection. The CP2112 remains powered directly from VBUS. The TPS22918 ramps the switched sensor rail and shuts it off when USB is suspended. The AP2112K supplies 3.3 V to both multiplexers and all I²C pull-ups. J1–J16 power the sensors from the switched 5 V rail.
- Sixteen IAQ modules at 6.2 mA peak each draw 99.2 mA. Adding the CP2112's 16 mA maximum and allowing for the regulator, multiplexers, and I²C pull-ups gives approximately 120 mA before turn-on inrush. The assembled device uses the **200 mA bus-powered USB descriptor**. Verify the peak current on the assembled board with the actual sensor modules.

## Orange Pi Zero 3W v1.2 power check

Use a regulated **5 V / 3 A supply** on the Orange Pi's left USB-C input. Connect daughterboard J17 to the Orange Pi's **right USB-C/DP 1.4 data/host port**, the middle connector in the manual's top view, with a data-capable USB-C cable. The supplied A733 user manual identifies the ports in section 1.6 and uses the host interface with USB peripherals in section 3.12. The v1.2 schematic, sheet 11, shows the data connector's VBUS fed from the board's 5 V rail through the U3 power switch under `TYPEC_EN` control. The manual gives the 3 A input-supply recommendation and leaves the host port's exact current limit unspecified. The daughterboard requests **200 mA at USB 2.0 configuration**. A standard USB 2.0 high-power host port supports up to 500 mA after configuration.

The supplied TB600B/C-IAQ datasheet specifies **3.3–5.5 V DC**, recommends **5 V**, and lists **6.2 mA peak at 5 V** for the I²C version. Sixteen modules total **99.2 mA peak**. The daughterboard estimate is **about 120 mA** including the CP2112 and logic, leaving about **80 mA** below the requested 200 mA for transients and margin. This budget applies to the documented IAQ variants. Check the exact part's current data when mixing sensor models.

J17 VBUS already feeds the bridge and the sensor load switch. The VBUS and switched-sensor trunks use 0.20 mm traces. The TPS22918 is a 2 A load switch, and its 4.7 nF CT capacitor gives a typical 12.05 ms 10–90% ramp at 5 V under TI's stated test conditions. The existing rail and traces have margin for the calculated IAQ load. Sensor input capacitance and assembled-board inrush require a bench measurement.

## Commission USB power once per board

1. Leave **JP1 open** and keep the sensor cables disconnected. The CP2112 should enumerate while the sensor rail stays off. Connect J17 to the Orange Pi's **right USB-C/DP host port** with a data-capable cable. Power the Orange Pi through its left 5 V input.
2. Set only the CP2112 **Max Power** descriptor to **200 mA** with Silicon Labs' CP2112 configuration utility or an AN495-compliant programmer. The raw value is **0x64** in 2 mA units. Preserve the bus-powered setting and the existing USB IDs. This field is one-time programmable, so confirm the setting before committing it. The bridge's VPP capacitor is fitted for this operation.
3. Power-cycle USB, then verify `lsusb -v -d 10c4:ea90` reports `MaxPower 200mA`. With power disconnected, bridge JP1. Reconnect and check that the switched sensor rail is near 5 V and the logic rail is near 3.3 V. Inspect both USB-C plug orientations. With all sensors fitted, check the sustained VBUS current and capture the startup peak with a meter or scope setup that preserves USB-C data and captures the inrush transient. Confirm that VBUS stays stable and the device stays within 200 mA.

## Connector and channel map

| Carrier pin | Silkscreen | Function | EC Sense cable wire |
|---|:---:|---|---|
| 1 | + | Switched +5 V | Red |
| 2 | - | GND | Black |
| 3 | D | SDA, 3.3 V logic | Yellow |
| 4 | C | SCL, 3.3 V logic | Green |

Use a known PicoBlade mating plug for the carrier side of the harness. The EC Sense sensor-side plug series is unpublished. Check mating and continuity with the EC Sense harness before applying power. The UART sensor variant uses the same wires for different signals. Use TB600B/C **I²C** modules.

| Port | Mux | Channel | One-bit mask |
|---|---|---:|---|
| EC01 / J1 | 0x70 | 0 | 0x01 |
| EC02 / J2 | 0x70 | 1 | 0x02 |
| EC03 / J3 | 0x70 | 2 | 0x04 |
| EC04 / J4 | 0x70 | 3 | 0x08 |
| EC05 / J5 | 0x70 | 4 | 0x10 |
| EC06 / J6 | 0x70 | 5 | 0x20 |
| EC07 / J7 | 0x70 | 6 | 0x40 |
| EC08 / J8 | 0x70 | 7 | 0x80 |
| EC09 / J9 | 0x71 | 0 | 0x01 |
| EC10 / J10 | 0x71 | 1 | 0x02 |
| EC11 / J11 | 0x71 | 2 | 0x04 |
| EC12 / J12 | 0x71 | 3 | 0x08 |
| EC13 / J13 | 0x71 | 4 | 0x10 |
| EC14 / J14 | 0x71 | 5 | 0x20 |
| EC15 / J15 | 0x71 | 6 | 0x40 |
| EC16 / J16 | 0x71 | 7 | 0x80 |

## Orange Pi acquisition

Load the Linux `hid_cp2112` and `i2c-dev` drivers when available. Use `i2cdetect -l` to find the CP2112 adapter. Set 15 kHz through HID feature report `0x06` **after each enumeration or device reset and before polling any sensor**. The first four payload bytes hold the clock in Hz, big-endian. Keep the rest of the report unchanged. Example with Python HIDAPI and one attached CP2112:

```python
import hid

dev = hid.device()
dev.open(0x10C4, 0xEA90)
try:
    report = bytearray(dev.get_feature_report(0x06, 14))
    if len(report) != 14 or report[0] != 0x06:
        raise RuntimeError("Unexpected CP2112 SMBus configuration report")
    report[1:5] = (15_000).to_bytes(4, "big")
    if dev.send_feature_report(bytes(report)) != len(report):
        raise RuntimeError("Could not set the CP2112 I2C frequency")
    if bytes(dev.get_feature_report(0x06, 14)[1:5]) != report[1:5]:
        raise RuntimeError("CP2112 clock readback differs")
finally:
    dev.close()
```

EC Sense modules always answer at 7-bit address 0x7E. Disable both multiplexers before enabling one channel on either bank. Serialize both mux writes and the sensor transfer under the same application lock. With `BUS` set to the CP2112 adapter number, this reads the serial number at EC09 and deselects it:

```sh
i2ctransfer -y "$BUS" w1@0x70 0x00
i2ctransfer -y "$BUS" w1@0x71 0x00
i2ctransfer -y "$BUS" w1@0x71 0x01
i2ctransfer -a -y "$BUS" w1@0x7e 0xd4 r6
i2ctransfer -y "$BUS" w1@0x71 0x00
```

The `-a` flag permits the sensor's reserved-range address. Confirm distinct serial numbers and checksums on all sixteen ports. Follow EC Sense's minimum 1 s between accesses to a given sensor. Disable USB runtime suspend during logging or allow the sensors to warm up after it. Bench validation includes cable fit and polarity, actual clock speed, USB enumeration, peak current and inrush, and all-channel acquisition.

## Verification

- KiCad 10.0.8 reported zero ERC violations, zero DRC violations, zero unconnected items, and zero schematic-to-PCB differences under the existing project rules. The verification also checked 273 numbered pin connections, including both mux address straps and all 16 connectors.
- The CP2112 operates at USB Full Speed (12 Mb/s). The paired data traces from the ESD protector to the bridge match at 2.285 mm each, with no layer transitions. The two-layer geometry field solve estimated approximately 198 Ω differential for this short section against a 90 Ω target. Check enumeration and sustained transfers on the Orange Pi in both plug orientations on the assembled board.

## References

- [EC Sense TB600B/C IAQ datasheet](https://ecsense.com/wp-content/uploads/2024/03/TB600BC-IAQ_Datasheet_V3.0_20250904.pdf) and [I²C protocol](https://img03.71360.com/w3/3xovx1/20250811/df9477b4c8132ce76ebc64849824c63d.pdf)
- [CP2112 datasheet](https://www.silabs.com/documents/public/data-sheets/cp2112-datasheet.pdf) and [HID report specification](https://www.silabs.com/documents/public/application-notes/an495-cp2112-interface-specification.pdf)
- [TCA9548A datasheet](https://www.ti.com/lit/ds/symlink/tca9548a.pdf) and [TPS22918 datasheet](https://www.ti.com/lit/ds/symlink/tps22918.pdf)
- [Molex 53398-0471](https://www.molex.com/en-us/products/part-detail/53398-0471) and [GCT USB4120-03-C](https://gct.co/connector/usb4120)
- [Orange Pi Zero 3W A733 user manual](https://cdn.promelec.ru/upload/items/2026/10/22/OrangePi_Zero3W_A733_User%20Manual_v1.0.pdf#page=12) and [Orange Pi Zero 3W v1.2 schematic, sheet 11](https://evo.net.ua/content/files/opi-zero-3w-v1_2-schematic-diagram-79095802.pdf#page=11)
- [USB-IF USB Type-C system overview, default USB power](https://www.usb.org/sites/default/files/D1T1-2%20-%20USB%20Type-C%20System%20Overview.pdf#page=17)
