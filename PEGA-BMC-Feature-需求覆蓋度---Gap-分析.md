# PEGA BMC Feature 需求覆蓋度 / Gap 分析

**日期**：2026-08-05
**需求來源**：`PEGA_BMC_Feature.xlsx`（9 個 feature case）
**受測板**：PEGA Vortex EVT2 / AST2700A1-DCSCM（測試板 `10.227.96.51`，自建 image `oks-0.0.0-0-be1e00c`）
**比對方式**：以板子實際 Redfish 端點逐 case 核對（power state = `Chassis Off / Host Off`）
**相關報告**：sensor 詳表見 `PEGA_Vortex_EVT2_Sensor_Test_Report_v2.md`；bring-up 根因見 `PEGA_Vortex_EVT2_Boot_Report.md`

---

## ✅ 結論（重點）

> **9 個需求 case 中：2 項完成、1 項大致完成、5 項部分完成、1 項大缺口。**
> 尚未完成的核心是 **Case 4 完整 HW Inventory**、**Case 1 VR provisioning OEM 端點**、**Case 2 FW 版本填值**、**Case 5/8 實際數據**。
> **跨項關鍵阻礙：Case 4、5、8（含 Case 2 的 BIOS 版本）都需要 host 真正開機進 OS 才收得到資料；而 .51 的 host 目前上不了電（`PWRGD_S0_PWROK_CPU0` 拉不起來）。先解 host 開機，這幾項才驗得起來。**

---

## 一、需求 vs 現況 — 差異總表

| # | 需求 Feature | 狀態 | 現況佐證 | 還差什麼 |
|---|---|---|---|---|
| 1 | **VR Manager**（VR 遙測 + OEM provision 端點） | ⚠️ 部分 | VR sensor 遙測可讀（HPMVR0–5 Vout/Iout/Pout/Temp） | 缺 **OEM Redfish 端點來 provision/設定 VR**（`Managers/bmc` 的 `Oem` 為空） |
| 2 | **平台 FW 版本追蹤**（BMC/BIOS/FRU/SDR/CPLD/VR） | ⚠️ 部分 | FirmwareInventory 有 BIOS、CPLD(HPM0/SCM)、AFM、ROT、BMC(recovery) | `bios_active` 版本 = `NA`（值未填）；**缺 VR FW 版本、SDR、FRU 版本**；未見 `bmc_active`（只有 recovery） |
| 3 | **SEL** | ✅ 完成 | EventLog **2395 筆**，可 GET | — |
| 4 | **完整 HW Inventory**（CPU/DIMM/Storage/PCIe/USB/FRU/PSU） | ❌ 大缺口 | `Memory`/`Processors`/`Storage`/`PCIeDevices` **皆 0 筆** | 全部未填；USB、各裝置 FRU、PSU inventory 皆無 → 需 **host 上電 + SMBIOS/PECI collector** |
| 5 | **CUPS 遙測**（cpu/mem/io 使用率） | ⚠️ 部分 | 8 顆 `utilization_*` 虛擬 sensor 介面在 | `Reading = null`（無數據）→ 需 host 跑起來 + bmc_collector 對接 |
| 6 | **All Sensors**（電壓/電流/溫度/風扇/PSU…） | ✅ 完成 | 已暴露 **105 顆**實體 sensor（見 v2 報告 §三） | — |
| 7 | **SOL** | ✅ 大致完成 | obmc-console SOL（ttyS2/ttyS7）在跑、SessionService 存在 | 建議實測 `ipmitool sol activate` 收尾驗證 |
| 8 | **Autonomous Crashdump (ACD)** | ⚠️ 部分 | Crashdump LogService 端點在 | Entries **0 筆**；需 host + 觸發驗證，GNR 的 PMT crashlog 未驗 |
| 9 | **Platform Health & Status** | ⚠️ 部分 | `Systems/system`、Chassis 狀態、Sensors 都有 | 傳統 `Chassis/Thermal`、`Chassis/Power` 端點回 **not found**（新版改用 Sensors/ThermalSubsystem）；`ipmitool fru` 需另驗 |

---

## 二、逐 case 詳細

### Case 1 — VR Manager（⚠️ 部分）
- **已完成**：VR sensor 遙測經 Redfish/D-Bus 暴露 —— `HPMVR0~5` 的 Vout/Iout/Pout/Temp（raa229141 ×4、mp9945 ×2）。
- **缺**：需求要「OEM redfish endpoints that can provision VR configuration」；目前 `GET /redfish/v1/Managers/bmc` 的 `Oem` 為空，**沒有 VR provision/config 的 OEM 端點**。

### Case 2 — 平台 FW 版本追蹤（⚠️ 部分）
- **已完成**：`GET /redfish/v1/UpdateService/FirmwareInventory` 成員：
  `bios_active`、`bios_recovery`、`bmc_recovery`、`HPM0_cpld`、`SCM_cpld`、`afm_active`、`afm_recovery`、`scm_rot_fw_active`、`rot_fw_recovery`、`MM_Firmware`、`MM_Driver_Runtime_Firmware`、`MM_Code_Injection_Runtime_Firmware`、`a9d2ff7a`。
- **缺**：
  - `bios_active` 的 `Version = "NA"`（值沒填齊）。
  - **無 VR FW 版本、無 SDR 版本、無 FRU 版本**。
  - 未見 `bmc_active`（只有 `bmc_recovery`）。

### Case 3 — SEL（✅ 完成）
- `GET /redfish/v1/Systems/system/LogServices/EventLog/Entries` → `Members@odata.count = 2395`，可讀取。

### Case 4 — 完整 HW Inventory（❌ 大缺口）
- `Memory` = 0、`Processors` = 0、`Storage` = 0、`PCIeDevices` = 0（皆空集合）。
- 需求要求 CPU（QDF/stepping/PPIN）、DIMM 配置、Storage、PCIe/CXL、USB、各裝置 FRU、PSU 全套 —— **目前全無**。
- 需 **host 上電進 OS + SMBIOS / PECI / PIROM collector** 才能填。

### Case 5 — CUPS 遙測（⚠️ 部分）
- 8 顆 `utilization_*` 虛擬 sensor 介面存在（如 `utilization_CupsIndex`），但 `Reading = null`。
- 需 host 執行 + `bmc_collector` 對接才有數據。

### Case 6 — All Sensors（✅ 完成）
- 已暴露 **105 顆**實體 sensor（電壓/電流/功率/溫度/風扇/PSU），逐顆清單見 v2 報告 §三。

### Case 7 — SOL（✅ 大致完成）
- obmc-console SOL（`ttyS2`/`ttyS7`）服務執行中、`SessionService` 存在。
- 建議以 `ipmitool sol activate` 實測收尾。

### Case 8 — Autonomous Crashdump（⚠️ 部分）
- `GET /redfish/v1/Systems/system/LogServices/Crashdump/Entries` 端點在，但 `Members@odata.count = 0`。
- 需 host + 觸發 crashdump 驗證；GNR 之後要含 PMT crashlog，未驗。

### Case 9 — Platform Health & Status（⚠️ 部分）
- `GET /redfish/v1/Systems/system` 正常（Boot、Bios、狀態、Reset action 皆在）。
- 但 `GET /redfish/v1/Chassis/AST2700_DCSCM_Baseboard/Thermal` 與 `.../Power` **回 not found**（新版 Redfish 改用 `Sensors`/`ThermalSubsystem`/`PowerSubsystem`；需求列的那兩個舊端點目前不通）。
- `ipmitool fru`（Chassis Status / FRU Inventory）需另行實測。

---

## 三、待辦優先序

1. **（阻礙源）先解 .51 host 開機** —— `PWRGD_S0_PWROK_CPU0` 拉不起來、poweron 後無 POST。Case 4/5/8 及 Case 2 的 BIOS 版本都卡在這。
2. **Case 4 HW Inventory** —— 補 SMBIOS/PECI/PIROM collector（CPU/DIMM/Storage/PCIe/USB/FRU/PSU）。
3. **Case 1 VR provisioning** —— 補 VR config 的 OEM Redfish 端點。
4. **Case 2 FW 版本** —— 填 `bios_active` 版本、補 VR/SDR/FRU 版本、確認 `bmc_active`。
5. **Case 5 / 8 數據驗證** —— host 起來後驗 CUPS 讀值與 crashdump 觸發。
6. **Case 7 / 9 收尾** —— `ipmitool sol activate`、`ipmitool fru`、Thermal/Power 端點策略確認。

---

## 附錄：比對用指令

```bash
# 前置（繞過 proxy）
export no_proxy='10.227.96.51'; unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY
IP=10.227.96.51; U='root:0penBmc1intel@123'

# Case 2 FW inventory
curl -s -k -u "$U" "https://$IP/redfish/v1/UpdateService/FirmwareInventory"
curl -s -k -u "$U" "https://$IP/redfish/v1/UpdateService/FirmwareInventory/bios_active" | grep -i version

# Case 3 SEL
curl -s -k -u "$U" "https://$IP/redfish/v1/Systems/system/LogServices/EventLog/Entries" | grep -o "Members@odata.count[^,}]*"

# Case 4 HW inventory
for c in Memory Processors Storage PCIeDevices; do
  echo "$c:"; curl -s -k -u "$U" "https://$IP/redfish/v1/Systems/system/$c" | grep -o "Members@odata.count[^,}]*"
done

# Case 5 CUPS
curl -s -k -u "$U" "https://$IP/redfish/v1/Chassis/AST2700_DCSCM_Baseboard/Sensors/utilization_CupsIndex"

# Case 8 Crashdump
curl -s -k -u "$U" "https://$IP/redfish/v1/Systems/system/LogServices/Crashdump/Entries"

# Case 9 Health
curl -s -k -u "$U" "https://$IP/redfish/v1/Systems/system"
curl -s -k -u "$U" "https://$IP/redfish/v1/Chassis/AST2700_DCSCM_Baseboard/Thermal"
curl -s -k -u "$U" "https://$IP/redfish/v1/Chassis/AST2700_DCSCM_Baseboard/Power"
```
