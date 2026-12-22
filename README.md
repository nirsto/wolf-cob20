# ebusd configuration for the Wolf COB-20 (condensing oil boiler)

**English** · [Deutsch](README.de.md)

Read-only: the files contain no write commands. As of 21 December 2026, **work in progress**, no winter operation evaluated yet. Use at your own risk.

The message names and comments inside the CSV files are partly in German.

## System

| Component | Details |
|---|---|
| Boiler | Wolf COB-20, condensing oil boiler, two-stage |
| Control unit | Wolf BM |
| Mixer module | Wolf MM (mixer circuit 1) |
| Solar module | Wolf SM |
| Collectors | 5 × Wolf TopSon F3-1 |
| Adapter | eBUS Adapter Shield v5 (ESP32-C3), over Wi-Fi |
| Software | eBUSd app 26.1.11 in Home Assistant, values via MQTT |

## Files (`config/`)

| File | Content |
|---|---|
| `08..hc.csv` | Boiler: temperatures, pump, HG parameters, operating hours and burner starts |
| `50..mc.csv` | Solar: yield, status, storage status, solar pump, pump hours |
| `51..mm.csv` | Mixer 1: setpoint and actual value (listen only) |
| `broadcast.csv` | Broadcast telegrams including burner status and the room setpoint shift of the BM |

## Setup (eBUSd app)

Put the four CSV files into the app's config folder and add these under the additional ebusd options (one flag per entry):

```
--mqttjson
--receivetimeout=100000
--latency=10000
--configpath=/config
```

## Room setpoint shift (listen only)

The BM sends the setting of its right-hand knob every 10 minutes (PBSB `5023`, register 65017, tenths of a degree). `broadcast.csv` has one line per step from -4 to +4 (`bm/Versch_m40` to `bm/Versch_p40`) with the field `wert`. One line per value because the check byte is part of the ID, and because eBUSd published only the second of two register values sent in quick succession. Only +1.5 has been observed on this system; the range is an assumption. `bm/Registerwert` shows the other registers the BM sends.

## Known gaps

- Return temperature is missing. The BM also shows 0, and the matching byte in the burner status stayed empty with the flame on; presumably there is no sensor.
- `BrennerStatus.power` is labelled "Stellgrad" (modulation level) in the CSV, but is presumably the fan.
- HG11, HG12, HG75 and HG9x only returned placeholders or implausible values.
- HG02–HG04 and HG73 are not included.
- The meaning of the burner status numbers (`state`) is unclear.

## Origin and changes

`08..hc.csv`, `50..mc.csv` and `broadcast.csv` are based on the Wolf files (`de/wolf`) from [eBUS/ebus.github.io](https://github.com/eBUS/ebus.github.io).

| File | Changes |
|---|---|
| `08..hc.csv` | write lines removed; circuit `hc` and target address `08` set; first byte (check byte) added to the IDs; poll priorities set; lines without a matching ID removed; `Hg90Stufe2` added; `Hg74` removed (no answer from this boiler, read timeouts) |
| `50..mc.csv` | switched to listening or reading only, circuit `sm`; `Operation` removed; `Hg90Solar` added |
| `broadcast.csv` | `BrennerStatus` (0503) and the BM register lines added |
| `51..mm.csv` | new |

The IDs for `Hg90Stufe2`, `Hg90Solar`, `SpeicherStatus` and `StatusSolarpumpe` were determined using the metadata of the Wolf software. That metadata is not included here.

## Credits

- [zivillian/ism7mqtt](https://github.com/zivillian/ism7mqtt): register number and name of the setpoint shift
- [john30](https://github.com/john30): [ebusd](https://github.com/john30/ebusd), [ebusd-configuration](https://github.com/john30/ebusd-configuration) and the [eBUS adapter](https://adapter.ebusd.eu/)
- [eBUS/ebus.github.io](https://github.com/eBUS/ebus.github.io) and everyone who contributed to the Wolf files there: the basis of this configuration
- [realResi/ebusd-wolf-cgg2](https://github.com/realResi/ebusd-wolf-cgg2): first attempt; the current version contains none of its files

## License

GPL-3.0, like the source project [ebusd-configuration](https://github.com/john30/ebusd-configuration).
