# PEGA BMC 功能驗證報告

## 驗證範圍

- 目標 BMC：`10.89.88.25`
- 存取方式：以已驗證帳號透過 HTTPS Redfish 執行唯讀 `GET` 查詢
- 功能清單來源：`PEGA_BMC_Feature.xlsx`
- 測試方法參考：`Oak Stream Diamond Rapids BMC Manageablity Test Guide v0.3.pptx`

本次未變更任何設定，未執行 reset、電源控制、韌體更新、清除 event log、收集 crashdump 或其他寫入操作。

## 測試條件與限制

| 項目 | 觀察值 | 對結果的影響 |
|---|---|---|
| Redfish 版本 | `1.20.2` | 可用標準 Redfish resource 做功能檢查。 |
| BMC 型號與 FW | OpenBmc，`0.18.01` | BMC 管理服務可連線且 Redfish 驗證成功。 |
| BMC Health | `OK` | 僅代表 BMC management plane 正常，不能代表 host 功能完整。 |
| Host 狀態 | `Off` | CPU、DIMM、PCIe、host sensor、power、utilization 的 collection 為空，不可直接判定功能失敗。 |
| Chassis 狀態 | `StandbyOffline` | 確認取樣當下 host 相關 telemetry 不可用。 |
| BMC 時間 | Redfish 與 response header 顯示 2025 年 4 月 | BMC 時間可能不正確；修正 NTP/time 前，不應以 SEL timestamp 進行時間關聯分析。 |

## 結果摘要

| # | 功能 | 結果 | 信心程度 | 主要依據 |
|---|---|---|---|---|
| 1 | VR Manager telemetry | 未通過 / 缺項 | 高 | VR sensor endpoint 不存在，六個 VR inventory 均為 `Read_Fail`。 |
| 2 | Platform FW version tracking | 部分通過 | 高 | Inventory framework 可用，但 BIOS/CPLD 為 `NA`，所有 VR 版本讀取失敗。 |
| 3 | SEL support | 通過 - 基本讀取 | 高 | EventLog 與 entries 可讀，共 1,883 筆。 |
| 4 | Full HW inventory | 受 host 狀態阻擋 | 高 | CPU、DIMM、PCIe API 存在，但 host Off 時 collection 為空。 |
| 5 | CUPS telemetry | 未通過 / 缺項 | 高 | 預期的 utilization sensor 不存在，也沒有 CUPS/utilization metric。 |
| 6 | All Sensors | 部分通過 | 高 | 可讀取有限的 board/HPM voltage 與 temperature sensor。 |
| 7 | SOL support | 未通過 - 已停用 | 高 | OEM SOL 明確顯示 disabled。 |
| 8 | ACD | 未支援 - 已知限制 | 中 | ACD API collection 存在，但沒有 autonomous collection 證據；既有資訊指出 ACD 不可用。 |
| 9 | Crashdump | 介面存在，未做功能測試 | 高 | LogService 與 action 存在，但沒有執行 collect，entries 為 0。 |
| 10 | Platform health/status | 部分通過 | 高 | BMC/chassis/FRU/power resource 可讀；host Off 時沒有 host data。 |

## 詳細證據

### 1. VR Manager Telemetry

**清單期待：** 透過 OEM Redfish endpoint 取得 VR telemetry，例如 `GET /redfish/v1/Chassis/HPM/Sensors/current_PVCCINF_P0`。

**觀察結果：**

- 試算表範例 path 回傳 HTTP `404`。
- 此平台未使用試算表中的 `HPM` chassis ID；有效 chassis ID 包含 `Vortex_HPM` 與 `AST2700_DCSCM_Baseboard`。
- 以實際 HPM chassis 測試 `GET /redfish/v1/Chassis/Vortex_HPM/Sensors/current_PVCCINF_P0`，仍回傳 HTTP `404`。
- FirmwareInventory 內可看到 `HPMVR0` 至 `HPMVR5`，表示 BMC 辨識到六個 VR 元件；但每個物件均回報 `Version: Read_Fail`。

**結論：** VR Manager telemetry 未透過預期 Redfish interface 提供。這不僅是 chassis ID 不同，而是功能實作缺項。

**通過條件：** 提供可讀取即時 VR current/voltage 的 Redfish endpoint、回傳正確 VR version，並在 host 上電時與板端量測值比對。

### 2. Platform Firmware Version Tracking

**清單期待：** 透過 `GET /redfish/v1/UpdateService/FirmwareInventory` 取得 BMC、BIOS、FRU、SDR、CPLD、VR firmware version。

`FirmwareInventory` 回傳 HTTP `200`，共列出 23 個 component。

| Component | 回報版本 | 判定 |
|---|---|---|
| BMC active image | `0.18.01` | 可讀取 |
| SCM CPLD | `0.256` | 可讀取 |
| HPM0 CPLD | `0.4.0` | 可讀取 |
| BIOS active image | `NA` | 未填入版本 |
| Active CPLD image | `NA` | 未填入版本 |
| HPMVR0-HPMVR5 | `Read_Fail` | 讀取失敗 |

Chassis OEM FRU information 可讀取，包含 fan board、interposer、M.2 carrier 與 HPM board 的資料。

**結論：** FirmwareInventory 機制可用，但版本覆蓋率不完整。BIOS、CPLD、VR 必須回傳實際版本，不能是 `NA` 或 `Read_Fail`，才可判定通過。

### 3. SEL Support

**清單期待：** 透過 `GET /redfish/v1/Systems/system/LogServices/EventLog/Entries` 讀取系統事件。

- EventLog 與 Entries resource 均回傳 HTTP `200`。
- Entries collection 有 `1,883` 筆 record。
- Service 回報 `OverWritePolicy: WrapsWhenFull`。
- 可看到 clear action，但本次未執行。

**結論：** 已通過既有 SEL 的基本 readback。

**尚未驗證：** 未產生受控 BIOS、power、thermal 或 fault event，因此 event generation、decoding 與 timestamp accuracy 尚未完成。應先修正 BMC time。

### 4. Full Hardware Inventory

**清單期待：** CPU QDF/PPIN、DIMM topology、storage、PCIe/CXL、USB 與 FRU 資料。

| Resource | HTTP | Members | 解讀 |
|---|---:|---:|---|
| `/Systems/system/Processors` | 200 | 0 | API 存在；host Off 時未列出 CPU。 |
| `/Systems/system/Memory` | 200 | 0 | API 存在；host Off 時未列出 DIMM。 |
| `/Systems/system/PCIeDevices` | 200 | 0 | API 存在；host Off 時未列出 PCIe/CXL device。 |
| `/Systems/system/Storage` | 200 | 1 | 可看到一個 storage resource。 |
| `/Systems/system/USBControllers` | Linked | 未查詢 | 需 host 上電後驗證。 |
| Chassis OEM FRU | 200 | Multiple | 基本 board FRU readback 可用。 |

**結論：** Endpoint 架構已存在，但 host Off 時無法判斷完整 host inventory 是否正常，不能標示為通過或失敗。

**通過條件：** 開啟 host 後，比對 CPU QDF/PPIN、DIMM socket/channel mapping、capacity/speed/serial/part number、PCIe/CXL slot mapping、storage firmware、USB 與 FRU 資料是否與 BIOS、OS 及實體配置一致。

### 5. CUPS Telemetry

**清單期待：** CPU、memory、I/O utilization 與 composite CUPS index；範例 endpoint 為 `.../Sensors/Host_Cpu_Utilization`。

- `TelemetryService` 為 `Enabled`，並提供 126 個 metric definitions。
- 試算表的 `AVC_Baseboard` chassis path 在此平台不存在。
- 使用實際 baseboard path 執行 `GET /redfish/v1/Chassis/AST2700_DCSCM_Baseboard/Sensors/Host_Cpu_Utilization`，回傳 HTTP `404`。
- Baseboard 與 HPM sensor member 中都沒有名稱包含 CUPS 或 utilization 的 sensor。
- Metric definitions 包含 CPU package power/temperature、DIMM energy/power/temperature，但不包含 CPU utilization、memory-bus utilization、I/O utilization 或 CUPS index。
- MetricReports resource 存在，但 members 為 0。

**結論：** Generic telemetry 可用，但 CUPS 未實作或未對外宣告，因此不符合清單需求。

### 6. All Sensors

**清單期待：** power、fan、memory、CPU、voltage、current、temperature、intrusion、platform security、drive 與 thermal data。

- Baseboard Sensors 回傳 HTTP `200`，但只有 BMC RTC battery-voltage sensor。
- Vortex HPM Sensors 回傳 HTTP `200`，共有 11 個 member：四個 HPM temperature sensor、CPU auxiliary/power-rail voltage sensor 與 HPM RTC battery voltage sensor。
- Chassis physical intrusion status 顯示 normal。
- Legacy `/Thermal` path 不存在，但可看到 `ThermalSubsystem` link；此 image 使用較新的 Redfish schema model。
- Baseboard `/Power` 可讀，但 host Off 時 consumption fields 為 null，power-control item 為 Disabled。

**結論：** Board/HPM temperature 與 voltage access 通過；CPU、DIMM、fan、current、drive 與 host thermal 的完整覆蓋尚未證明。

### 7. SOL Support

**清單期待：** 提供 serial-over-LAN，通常以 `ipmitool sol activate` 驗證。

- System 與 BMC Manager 都宣告支援 SSH、IPMI SerialConsole。
- `/redfish/v1/Managers/bmc/NetworkProtocol` 明確回報 OEM SOL `ProtocolEnabled: false`。
- IPMI 設定為 enabled，使用 port `623`。

**結論：** SOL 已停用，未通過此功能。

**傳輸層說明：** RMCP+/IPMI 使用 UDP port `623`。TCP/623 連線測試失敗，不能用來證明 UDP/IPMI 被阻擋；OEM SOL disabled 才是此功能未通過的決定性證據。

**通過條件：** 依核准設定啟用 SOL，之後完成 `ipmitool -I lanplus ... sol activate` session，確認可看到 BIOS/OS serial output 並可正常結束 session。

### 8. Autonomous Crashdump (ACD)

**清單期待：** 自動收集 crashdump 並可 OOB download；GNR 之後應包含 PMT crashlog。

- `/redfish/v1/Systems/system/Oem/Insyde/ACDLog` resource 存在，且顯示 `ServiceEnabled: true`。
- Collection members 為 0。
- 既有 project 資訊指出本 target 的 ACD 不可用。

**結論：** 目前看到的是 API exposure，不是 autonomous collection 功能的證據。除非 controlled fatal-event test 能自動產生可使用的 ACD record 與必要內容，否則 ACD 應維持記錄為未支援。

### 9. Crashdump

- Crashdump LogService 回傳 HTTP `200`。
- 可看到 `LogService.CollectDiagnosticData` 與 `LogService.ClearLog` action。
- 最大保留數量為三筆，目前 entries 為 0。
- 為避免產生資料、使用儲存空間或影響平台，本次未執行 action。

**結論：** API 存在可視為通過，但未驗證實際 Crashdump collect、download、retention 與 PMT content。

### 10. Platform Health And Status

- BMC Manager 狀態為 `Enabled`、Health 為 `OK`、BMC PowerState 為 `On`。
- System PowerState 為 `Off`、status state 為 `Disabled`、Health 為 `OK`。
- Baseboard 與 HPM chassis 均為 `PowerState: Off`、`StandbyOffline`。
- Power 與 FRU resource 可讀；host Off 時 live power-consumption 為 null。

**結論：** Management plane health、chassis state、FRU readback 與 power-state visibility 正常；host health 與 live power telemetry 需在 host 上電後驗證。

## 建議驗證順序

1. 修正 BMC clock/NTP，並在上電測試前保存現有 SEL。
2. 開啟 host，透過核准 console path 確認 BIOS 與 OS boot。
3. 重新檢查完整 hardware inventory，並與 BIOS、OS、實體配置比對。
4. 在 idle 與 workload 下確認即時 CPU/DIMM/fan/drive sensor、ThermalSubsystem 與 power reading。
5. 實作 CUPS metric 後再驗證，並與獨立 host-side utilization measurement 比對。
6. 修復 VR version readback 並新增 VR current/voltage telemetry，再與板端讀值比對。
7. 啟用 SOL，使用 RMCP+ UDP/623 完成 end-to-end console test。
8. 在已核准的測試條件下，驗證 Crashdump 與 ACD generation、download、content、retention。
9. 產生受控 power、boot、thermal、error event，驗證 SEL generation 與 decoding。

## Sign-Off 結論

此 BMC image 提供 Redfish access、基本 SEL readback、board FRU、部分 firmware inventory、部分 sensor 與 platform status。現階段不符合完整 feature checklist：VR telemetry 與 CUPS 缺項、SOL 明確停用、ACD 為已知未支援功能、firmware-version coverage 不完整，且 host-dependent feature 必須等待平台上電後才能驗證。僅有 Crashdump API 存在，不可視為 Crashdump 功能已通過。