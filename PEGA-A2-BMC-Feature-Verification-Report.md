# PEGA BMC Feature Verification Report

## Scope

- Target BMC: `10.89.88.25`
- Access: authenticated HTTPS Redfish, read-only `GET` requests
- Checklist: `PEGA_BMC_Feature.xlsx`
- Test reference: `Oak Stream Diamond Rapids BMC Manageablity Test Guide v0.3.pptx`

No configuration was changed. No reset, power operation, firmware update, log clear, crashdump collection, or write request was issued.

## Test Conditions And Limitations

| Item | Observed value | Impact on result |
|---|---|---|
| Redfish version | `1.20.2` | Standard Redfish resources are available for inspection. |
| BMC model and FW | OpenBmc, `0.18.01` | BMC management service is reachable and authenticated. |
| BMC health | `OK` | Confirms management-plane health only, not host feature completeness. |
| Host state | `Off` | CPU, DIMM, PCIe, host-sensor, power, and utilization data can be empty without proving a feature failure. |
| Chassis state | `StandbyOffline` | Confirms host-dependent telemetry was unavailable at capture time. |
| BMC time | Redfish and response headers showed April 2025 | Time appears stale. SEL timestamps are not reliable for temporal correlation until NTP/time is corrected. |

## Result Summary

| # | Feature | Result | Confidence | Main reason |
|---|---|---|---|---|
| 1 | VR Manager telemetry | Fail / missing implementation | High | VR sensor endpoint is absent; six discovered VR inventory versions return `Read_Fail`. |
| 2 | Platform FW version tracking | Partial | High | Inventory framework works, but BIOS/CPLD are `NA` and all VR versions fail. |
| 3 | SEL support | Pass - basic retrieval | High | EventLog and entries are readable; 1,883 entries returned. |
| 4 | Full HW inventory | Blocked by host state | High | CPU, DIMM, and PCIe APIs exist but are empty while host is Off. |
| 5 | CUPS telemetry | Fail / missing implementation | High | Expected utilization sensor is absent; no CUPS/utilization metric is advertised. |
| 6 | All Sensors | Partial | High | Limited board/HPM voltage and temperature sensors are present. |
| 7 | SOL support | Fail - disabled | High | OEM SOL is explicitly disabled. |
| 8 | ACD | Not supported - known limitation | Medium | API collection exists but proves no autonomous collection; project knowledge says ACD is unavailable. |
| 9 | Crashdump | Interface available; functional test not run | High | Service and action exist, but no collection has been triggered and entries are zero. |
| 10 | Platform health/status | Partial | High | BMC/chassis/FRU/power resources work; host data is unavailable while Off. |

## Detailed Evidence

### 1. VR Manager Telemetry

**Checklist expectation:** retrieve VR telemetry with an OEM endpoint such as `GET /redfish/v1/Chassis/HPM/Sensors/current_PVCCINF_P0`.

**Evidence**

- The spreadsheet example returned HTTP `404`.
- This platform does not use the spreadsheet's `HPM` chassis ID. Valid chassis IDs include `Vortex_HPM` and `AST2700_DCSCM_Baseboard`.
- The equivalent adjusted path, `GET /redfish/v1/Chassis/Vortex_HPM/Sensors/current_PVCCINF_P0`, also returned HTTP `404`.
- FirmwareInventory contains `HPMVR0` through `HPMVR5`; each object reports `Version: Read_Fail`.

**Conclusion:** VR Manager telemetry is unavailable through the expected Redfish interface. This is not only a chassis-ID mismatch.

**Exit criteria:** provide a live VR current/voltage Redfish endpoint, return valid VR versions, and compare values against a board-side reference with host power on.

### 2. Platform Firmware Version Tracking

**Checklist expectation:** obtain BMC, BIOS, FRU, SDR, CPLD, and VR firmware versions through `GET /redfish/v1/UpdateService/FirmwareInventory`.

`FirmwareInventory` returned HTTP `200` and contains 23 components.

| Component | Reported version | Assessment |
|---|---|---|
| BMC active image | `0.18.01` | Readable |
| SCM CPLD | `0.256` | Readable |
| HPM0 CPLD | `0.4.0` | Readable |
| BIOS active image | `NA` | Not populated |
| Active CPLD image | `NA` | Not populated |
| HPMVR0-HPMVR5 | `Read_Fail` | Read failure |

Chassis OEM FRU information is readable for the fan board, interposer, M.2 carrier, and HPM board.

**Conclusion:** the inventory mechanism works, but required version coverage is incomplete. A pass requires real BIOS, CPLD, and VR values rather than `NA` or `Read_Fail`.

### 3. SEL Support

**Checklist expectation:** retrieve events through `GET /redfish/v1/Systems/system/LogServices/EventLog/Entries`.

- EventLog and its Entries resource returned HTTP `200`.
- The Entries collection contained `1,883` records.
- The service reports `OverWritePolicy: WrapsWhenFull`.
- A clear action exists but was not invoked.

**Conclusion:** readback of existing SEL data passes.

**Remaining coverage:** no controlled BIOS, power, thermal, or fault event was generated. Event generation, decoding, and timestamp accuracy remain unverified; correct BMC time first.

### 4. Full Hardware Inventory

**Checklist expectation:** CPU QDF/PPIN, DIMM topology, storage, PCIe/CXL, USB, and FRU data.

| Resource | HTTP | Members | Interpretation |
|---|---:|---:|---|
| `/Systems/system/Processors` | 200 | 0 | API exists; no CPUs enumerated while Off. |
| `/Systems/system/Memory` | 200 | 0 | API exists; no DIMMs enumerated while Off. |
| `/Systems/system/PCIeDevices` | 200 | 0 | API exists; no PCIe/CXL devices while Off. |
| `/Systems/system/Storage` | 200 | 1 | One storage resource is visible. |
| `/Systems/system/USBControllers` | Linked | Not queried | Requires powered-on validation. |
| Chassis OEM FRU | 200 | Multiple | Basic board FRU retrieval works. |

**Conclusion:** endpoint structure is present, but complete host inventory cannot be judged in host-Off state.

**Exit criteria:** power on host and compare CPU QDF/PPIN, DIMM socket/channel map, capacity/speed/serial/part number, PCIe/CXL slot map, storage firmware, USB, and FRU data against BIOS/OS/physical configuration.

### 5. CUPS Telemetry

**Checklist expectation:** CPU, memory, I/O utilization, and composite CUPS index; example endpoint is `.../Sensors/Host_Cpu_Utilization`.

- `TelemetryService` is `Enabled` and exposes 126 metric definitions.
- The `AVC_Baseboard` example chassis path does not exist on this target.
- The corresponding valid-baseboard query, `GET /redfish/v1/Chassis/AST2700_DCSCM_Baseboard/Sensors/Host_Cpu_Utilization`, returned HTTP `404`.
- No baseboard or HPM sensor member is named CUPS or utilization.
- Advertised metrics include CPU package power/temperature plus DIMM energy/power/temperature, but not CPU utilization, memory-bus utilization, I/O utilization, or CUPS index.
- MetricReports exists but has zero members.

**Conclusion:** generic telemetry is available but CUPS is not implemented or advertised. This fails the checklist requirement.

### 6. All Sensors

**Checklist expectation:** power, fan, memory, CPU, voltage, current, temperature, intrusion, platform security, drive, and thermal data.

- Baseboard Sensors returned HTTP `200` and lists one BMC RTC battery-voltage sensor.
- Vortex HPM Sensors returned HTTP `200` and lists 11 members: four HPM temperature sensors, CPU auxiliary/power-rail voltage sensors, and HPM RTC battery voltage.
- Chassis physical intrusion status reports normal.
- The legacy `/Thermal` path is absent, but `ThermalSubsystem` is exposed; this image uses a newer Redfish schema model.
- Baseboard `/Power` is accessible but consumption fields are null and power-control items are Disabled while host is Off.

**Conclusion:** board/HPM temperature and voltage access passes. Full checklist coverage is not yet shown for CPU, DIMM, fan, current, drive, and host thermal data.

### 7. SOL Support

**Checklist expectation:** serial-over-LAN, normally validated using `ipmitool sol activate`.

- System and BMC Manager advertise SerialConsole support over SSH and IPMI.
- `/redfish/v1/Managers/bmc/NetworkProtocol` explicitly shows OEM SOL `ProtocolEnabled: false`.
- IPMI is configured enabled on port `623`.

**Conclusion:** SOL is disabled and fails this feature.

**Transport note:** RMCP+/IPMI uses UDP port `623`. A TCP/623 connection test cannot prove that UDP/IPMI is blocked. The explicit OEM SOL disabled value is the decisive evidence.

**Exit criteria:** enable SOL through approved configuration, then perform a complete `ipmitool -I lanplus ... sol activate` session and verify BIOS/OS serial data plus clean exit.

### 8. Autonomous Crashdump (ACD)

**Checklist expectation:** autonomous crashdump collection and OOB download, including PMT crashlogs on GNR and later.

- `/redfish/v1/Systems/system/Oem/Insyde/ACDLog` exists and reports `ServiceEnabled: true`.
- The collection contains zero members.
- Existing project information identifies ACD as not available on this target.

**Conclusion:** the object is an API exposure only. It does not demonstrate autonomous data collection. Record ACD as unsupported until a controlled fatal-event test automatically creates a usable ACD record with required content.

### 9. Crashdump

- Crashdump LogService returned HTTP `200`.
- It exposes `LogService.CollectDiagnosticData` and `LogService.ClearLog` actions.
- Maximum retention is three records; current entries are zero.
- No action was run to avoid generating data, consuming storage, or affecting the platform.

**Conclusion:** API presence passes; functional Crashdump collection, download, retention, and PMT content remain unverified.

### 10. Platform Health And Status

- BMC Manager state is `Enabled`; Health is `OK`; BMC PowerState is `On`.
- System PowerState is `Off`, status state is `Disabled`, and health is `OK`.
- Baseboard and HPM chassis report `PowerState: Off` and `StandbyOffline`.
- Power and FRU resources are readable; live power-consumption values are null while host is Off.

**Conclusion:** management-plane health, chassis state, FRU retrieval, and power-state visibility work. Host health and live power telemetry require host power on.

## Recommended Validation Sequence

1. Correct BMC clock/NTP and preserve the existing SEL before powered-on tests.
2. Power on host and confirm BIOS and OS boot using an approved console path.
3. Recheck complete hardware inventory against BIOS/OS/physical configuration.
4. Validate live CPU/DIMM/fan/drive sensors, ThermalSubsystem, and power readings under idle and workload conditions.
5. Implement and validate CUPS metrics, then compare them with independent host-side utilization measurement.
6. Fix VR version retrieval and add VR current/voltage telemetry; compare live readings with a board-side source.
7. Enable and validate SOL over RMCP+ UDP/623.
8. Under approved test conditions, validate Crashdump and ACD generation, download, content, and retention.
9. Generate controlled power, boot, thermal, and error events to prove SEL generation and decoding.

## Sign-Off Position

The image provides Redfish access, basic SEL retrieval, board FRUs, partial firmware inventory, partial sensors, and platform status. It does not meet the full checklist: VR telemetry and CUPS are absent, SOL is explicitly disabled, ACD is a known unsupported capability, firmware-version coverage is incomplete, and host-dependent verification is blocked until the platform is powered on. Crashdump API existence is not a functional pass.