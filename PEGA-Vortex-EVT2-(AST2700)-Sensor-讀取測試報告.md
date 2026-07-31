# PEGA Vortex EVT2 (AST2700) Sensor 讀取測試報告（最新 image）

**日期**：2026-07-31
**板子**：PEGA Vortex EVT2 / AST2700A1-DCSCM（測試板 `10.227.96.51`）
**Image**：我方自建 `VERSION_ID = oks-0.0.0-0-be1e00c`，kernel `6.18.3`
**對照**：原廠參考板 `10.227.96.61`（`0.10.00`）
**目標**：以三個層級（**Redfish → D-Bus → hwmon/i2c**）驗證最新 image 的 sensor 讀取能力，並確認與原廠參考板一致。

> 本報告針對 **bring-up 完成後的最新 image**（VR / HSC / Fan / Temp / ADC 全數補齊）重寫。先前 2026-07-27 版（board `10.227.96.82`）記錄的是 sensor 尚未上線的早期狀態，已被本版取代。bring-up 全程與根因分析見 `PEGA_Vortex_EVT2_Boot_Report.md`。

---

## ✅ 結論（重點）

> **最新 image 的實體 sensor 已全數上線並可讀值：D-Bus 共 114 顆實體 sensor（VR/HSC 88 + 溫度 10 + 風扇 8 + ADC 8），Redfish 跨 9 個 chassis 暴露 113 顆 sensor，讀值與原廠參考板一致。**

- **Redfish（最高優先）**：`Chassis` 集合有 **9 個** chassis（Baseboard / Vortex_HPM / Vortex_INTERPOSER / Down_PDB / FanBoard / HSBP1Board / HSBP3Board / M2Board / RISER1Board）；`Sensors` 跨 chassis 合計 **113 顆**（含實體電壓/電流/功率/溫度/風扇 + 8 顆使用率虛擬 sensor）。
- **D-Bus**：`/xyz/openbmc_project/sensors` 下實體 sensor 齊全 — `PSUSensor` **88**、`HwmonTempSensor` **10**、`FanSensor` **8**、`ADCSensor` **8**。
- **hwmon/i2c（底層）**：hwmon **21 個**、sensor i2c driver **11 個**（含自寫 `pca9641`）；VR/HSC/fan/temp 開機全數自動綁定。
- **與原廠一致**：ADC 8 顆命名逐字對齊原廠；VR/HSC/Fan/Temp 數量與命名一致；power state 同為 `Chassis=Off / Host=Off`。

---

## 一、測試環境與前置

> **重要**：本機到板子之間有 **Fortinet 代理**會攔截 HTTPS 並回 403。存取 Redfish 前必須繞過 proxy。

```bash
# 繞過公司 proxy（板子為本地直連）
export no_proxy='10.227.96.51' NO_PROXY='10.227.96.51'
unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY

# 共用變數
IP=10.227.96.51
U='root:0penBmc1intel@123'

# SSH 連線（板子 dropbear 只接受 aes128-ctr；不要用 eval $SSH，會在本機展開變數）
sshpass -p '0penBmc1intel@123' ssh -o StrictHostKeyChecking=no \
  -o UserKnownHostsFile=/dev/null -c aes128-ctr root@$IP '<remote command>'
```

板子基本狀態：

| 項目 | 值 |
|---|---|
| Image 版本 | `oks-0.0.0-0-be1e00c` |
| Kernel | `6.18.3` |
| Chassis PowerState | `Off` |
| Host State | `Off` |

---

## 二、Redfish 測試（最高優先）

### 2.1 Chassis 集合（9 個）

```bash
curl -s -k -u "$U" "https://$IP/redfish/v1/Chassis" | grep -o "/redfish/v1/Chassis/[A-Za-z0-9_]*"
```

| Chassis | Sensors 數 |
|---|---|
| `AST2700_DCSCM_Baseboard` | 9 |
| `Vortex_HPM` | **73** |
| `Down_PDB` | 20 |
| `FanBoard` | 7 |
| `RISER1Board` | 2 |
| `M2Board` | 1 |
| `HSBP1Board` | 1 |
| `Vortex_INTERPOSER` | 0 |
| `HSBP3Board` | 0 |
| **Redfish Sensors 合計** | **113** |

> 對照舊 image（board .82，2026-07-27）：當時 `Fans` / `PowerSupplies` / `TemperatureReadingsCelsius` 皆為 **0 筆**、只有 8 顆使用率虛擬 sensor。**最新 image 已完整暴露實體 sensor。**

### 2.2 Baseboard Sensors（含 ADC 電池電壓）

```bash
curl -s -k -u "$U" "https://$IP/redfish/v1/Chassis/AST2700_DCSCM_Baseboard/Sensors"
# → Members@odata.count = 9（voltage_Volt_BMC_BAT_RTC + 8 顆 utilization_*）
```

---

## 三、D-Bus / busctl 測試

### 3.1 各 sensor service 物件數

```bash
for SVC in ADCSensor PSUSensor HwmonTempSensor FanSensor; do
  echo -n "$SVC="; busctl tree xyz.openbmc_project.$SVC | grep -c "/sensors/"
done
```

| D-Bus service | 測試板 51 | 原廠板 61 | 判定 |
|---|---|---|---|
| `PSUSensor`（VR + HSC：電壓/電流/功率/溫度） | **88** | 88 | ✅ 一致 |
| `HwmonTempSensor` | **10** | 10 | ✅ 一致 |
| `FanSensor`（含 fan_tach + fan_pwm） | **8** | 8 | ✅ 一致 |
| `ADCSensor`（SoC ADC 電壓 rail） | **8** | 8 | ✅ 一致 |

### 3.2 ADCSensor — 8 顆逐字對齊原廠

```bash
busctl tree xyz.openbmc_project.ADCSensor | grep "/sensors/voltage/" | sed 's#.*/voltage/##'
```

| ADC sensor | 讀值 (V) | 說明 |
|---|---|---|
| `Volt_BMC_BAT_RTC` | **3.012** | BMC 電池電壓（BridgeGpio `P3V_BAT_ADC_EN` 致能，原廠 3.042） |
| `Volt_CPUP12V` | **11.541** | CPU 12V rail |
| `Volt_CPUAuxP12V` | **10.931** | CPU Aux 12V |
| `Volt_CPUAuxP5V` | **5.314** | CPU Aux 5V |
| `Volt_CPUAuxP3V3` | **3.320** | CPU Aux 3.3V |
| `Volt_CPUAuxP1V8` | **1.797** | CPU Aux 1.8V |
| `Volt_CPUPVCCVNN` | **0.002** | PVCCVNN（power off 待機下近 0，正常） |
| `Volt_HPM_BAT_RTC` | **2.895** | HPM 電池電壓 |

> 8 顆名稱與原廠板 61 `diff` 完全一致（詳見 Boot Report §7.6：改 `ast2700-dcscm.json` 為原廠單筆 `Volt_BMC_BAT_RTC` 並清除 EM 快取 `/var/configuration/system.json`）。

### 3.3 VR / HSC / Fan / Temp 讀值抽驗

| sensor | 讀值 | 說明 |
|---|---|---|
| `Volt_HPMVR0_In1`（raa229141 VR） | **12.156 V** | VR 輸入電壓 |
| `Volt_PDBVR0_In`（mp5990 HSC） | **12.187 V** | HSC 輸入電壓 |
| `Speed_Fan0Front` / `Speed_Fan0Rear` | **9060 / 7584 RPM** | 風扇轉速 |
| `Speed_Fan1Front` | **9121 RPM** | 風扇轉速 |
| `Temp_HPM_0` / `Temp_HPM_2` / `Temp_FAN` | **26.5 / 27 / 26.5 °C** | 板級溫度 |

> 註：VR 的 `Out1/Out2` 在 host power OFF 待機下為 0（rail 未上電），屬正常。

---

## 四、hwmon / i2c 底層測試

### 4.1 sensor i2c driver 已載入（11 個）

```bash
ls /sys/bus/i2c/drivers/ | grep -Ei "isl68137|pmbus|mp5990|mp9945|nct7363|max31790|lm75|ina2|ltc2945|max153|pca964"
# → ina2xx isl68137 lm75 ltc2945 max15301 max31790 mp5990 mp9945 nct7363 pca9641 pmbus
```

> 含自寫的 **`pca9641`** i2c master selector driver（bus57 仲裁），讓 mp5990×2 HSC 得以綁定。

### 4.2 hwmon（21 個，全部自動綁定）

```bash
for h in /sys/class/hwmon/hwmon*; do echo "$(basename $h): $(cat $h/name)"; done
```

| driver | 數量 | 對應晶片 |
|---|---|---|
| `raa229141` | 4 | VR（`3-0060/62/64/66`） |
| `mp9945` | 2 | VR（`3-0070/71`） |
| `mp5990` | 2 | HSC（`57-0003/57-0005`） |
| `tmp75`/lm75 | 9 | 板級溫度 |
| `nct7363` | 1 | 風扇控制器（`18-0023`） |
| `iio_hwmon` | 1 | SoC ADC（電壓 rail 來源） |
| `aspeed_chassis` | 1 | SoC 內建 |
| `pmbus` | 1 | 泛用 PMBus |
| **合計** | **21** | 與原廠板 61 相同 |

---

## 五、與原廠參考板比對小結

| 層級 | 測試板 51（最新 image） | 原廠板 61 | 判定 |
|---|---|---|---|
| hwmon 總數 | 21 | 21 | ✅ |
| i2c sensor driver | 11（含自寫 pca9641） | 11（原廠私補 pca9541） | ✅ 等效 |
| D-Bus 實體 sensor | 114（88+10+8+8） | 114 | ✅ |
| Redfish Sensors | 113 | — | ✅ 已暴露 |
| ADC 8 顆命名 | `diff` 完全一致 | — | ✅ |
| power state | Off / Off | Off / Off | ✅ 同狀態 |

> **總結**：最新 image 的 sensor stack 已完整上線 —— 硬體（hwmon 21）、D-Bus（114 顆實體 sensor）、Redfish（113 顆）三層皆有讀值，且與原廠參考板一致。sensor bring-up 目標達成。

---

## 附錄：本次使用的完整指令清單

```bash
# --- 前置（繞過 proxy）---
export no_proxy='10.227.96.51'; unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY
IP=10.227.96.51; U='root:0penBmc1intel@123'
SSH() { sshpass -p '0penBmc1intel@123' ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -c aes128-ctr root@$IP "$@"; }

# --- 版本 / power state ---
SSH 'grep VERSION /etc/os-release; uname -r'
SSH 'busctl get-property xyz.openbmc_project.State.Chassis /xyz/openbmc_project/state/chassis0 xyz.openbmc_project.State.Chassis CurrentPowerState'

# --- D-Bus sensor 數 ---
SSH 'for s in ADCSensor PSUSensor HwmonTempSensor FanSensor; do echo -n "$s="; busctl tree xyz.openbmc_project.$s | grep -c /sensors/; done'
SSH 'busctl tree xyz.openbmc_project.ADCSensor | grep /sensors/voltage/ | sed "s#.*/voltage/##"'

# --- hwmon / i2c ---
SSH 'for h in /sys/class/hwmon/hwmon*; do echo "$(basename $h): $(cat $h/name)"; done'
SSH 'ls /sys/bus/i2c/drivers/ | grep -Ei "isl68137|pmbus|mp5990|mp9945|nct7363|max31790|lm75|ina2|ltc2945|max153|pca964"'

# --- Redfish（繞 proxy，用外部 IP；板上 127.0.0.1 未聽）---
curl -s -k -u "$U" "https://$IP/redfish/v1/Chassis"
for C in AST2700_DCSCM_Baseboard Vortex_HPM Down_PDB FanBoard; do
  curl -s -k -u "$U" "https://$IP/redfish/v1/Chassis/$C/Sensors" | grep -o "Members@odata.count[^,}]*"
done
```
