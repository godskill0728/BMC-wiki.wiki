# PEGA Vortex EVT2 (AST2700) OpenBMC Bring-up 進度報告

**日期**：2026-07-22（初版）／**2026-07-29 更新**（VR sensor 自動上線）
**板子**：PEGA Vortex EVT2 / AST2700A1-DCSCM
**目標**：把自建 OpenBMC image 燒進板子並成功開機（BMC boot + 硬體 sensors bring-up）

---

## ✅ 結論（重點）

> **我們自建的 OpenBMC image 已成功開進 PEGA Vortex EVT2 板子，系統穩定運行、SSH 可連線；硬體 sensor 的 kernel driver 已補齊，並已讓 VR（raa229141 / mp9945）在開機後自動綁定並產生 D-Bus sensor。**

- 板子已從 PEGA 原廠 image 切換成 **我們自己 build 的 image**
- 開機流程全數通過：BootMCU → TF-A → OP-TEE → u-boot → **Kernel → OpenBMC rootfs**
- 開機後系統穩定，網路正常（SSH 可登入）
- **Sensor driver 補齊**：i2c sensor driver 從 1 個（僅 `lm75`）→ **9 個**，實測 VR 讀到 **12.15V**（PMBus 通訊正常）
- **（2026-07-29）VR sensor 自動上線**：6 顆 VR 開機後自動綁定（`3-0060/62/64/66` = raa229141/isl68137、`3-0070/71` = mp9945），D-Bus 上出現 `Volt_HPMVR0~5` 等電壓／電流／功率 sensor；hwmon 14→18。

---

## 一、達成證據

| 驗證項目 | 結果 | 說明 |
|---|---|---|
| **Image 版本** | `VERSION_ID = oks-0.0.0-0-be1e00c` | 從 PEGA 原廠 `0.10.00` 換成**我們的 build** |
| **開機狀態** | `up`（穩定運行，無 panic） | 完整開進 userspace |
| **rootfs 掛載** | `/dev/mtdblock4 type squashfs` ✓ | 之前 panic 的關卡已通過 |
| **Device Tree** | `model = AST2700A1-DCSCM` | 我們的 PEGA board dts 生效 |
| **網路** | SSH 可連線（10.227.96.82） | 服務正常啟動 |
| **Flash 佈局** | mtd4 rofs @ `0xe20000`、mtd5 sofs 存在 | 修正生效 |
| **Sensor driver** | 從 1 個 → **9 個**（`ina2xx isl68137 lm75 ltc2945 max15301 max31790 mp5990 nct7363 pmbus`） | kernel 補上 sensor driver |
| **Sensor 讀值** | VR（PMBus）`in1_input = 12156` → **12.15V** | 實測 i2c/PMBus 通訊正常 |

---

## 二、過程遇到的兩個關鍵問題（皆已解決）

### 問題一：u-boot 找不到 kernel（config node 名稱不符）
- **現象**：console 停在 `Could not find configuration node` / `can't get kernel image!`，無法開機。
- **根因**：板子 u-boot 寫死要載入 `conf-aspeed_ast2700a1-dcscm.dtb`（帶 vendored 前綴），但我們 build 的 fitImage 預設把前綴砍掉，名稱變 `conf-ast2700a1-dcscm.dtb`，兩邊對不上。
- **解法**：設定 `KERNEL_DTBVENDORED = "1"`，讓 config node 名稱保留前綴、與 u-boot 一致。

### 問題二：Kernel panic（rootfs 掛載失敗）
- **現象**：kernel 起來了，但卡在 `mount /dev/mtdblock4 ... Invalid argument` → **Kernel panic**。
- **根因**：我們的 dts 誤用了 **EVB 開發板**的 flash 佈局，與 PEGA 板子實際 flash 差 1MB：

  | 分割 | EVB（錯用） | PEGA（正確） |
  |---|---|---|
  | kernel | 9MB | **10MB** |
  | rofs 起點 | `0xd20000` | **`0xe20000`** |
  | sofs | 無 | **有** |

  → rofs 位置錯位 1MB，導致 squashfs 讀不到 → 掛載失敗 → panic。
- **解法**：把 dts 的 flash 佈局改成對齊 PEGA 實際佈局（6 分割）。

### 問題三：Sensor 讀不到（kernel 缺 sensor driver）
- **現象**：開機成功後，D-Bus 上只有 CPU utilization 虛擬 sensor，實體溫度／電壓／風扇／PSU 全部讀不到；hwmon 只有 `aspeed_chassis`。
- **診斷（交叉比對 PEGA 原廠板 10.89.89.24）**：
  - Device Tree **完全相同**（315 節點，diff = 0）、LTPI i2c-tunneling 兩板一致 → **排除 dts / tunneling 問題**。
  - `i2cdetect` 證實 sensor 晶片**實體存在**於板上（bus3：raa229141 VR、mp9945；bus9：pca9544 mux…）。
  - **關鍵差異**：我們 kernel 只有 8 個 i2c driver（sensor 僅 `lm75`），原廠 kernel 有 19 個。手動 `new_device` 建立 VR 裝置但**無 driver 可綁**。
- **根因**：我們自建 kernel 的 config **未啟用 PMBus / VR / 風扇等 sensor driver**。
- **解法**：在 kernel config fragment（`ast2700-dcscm.cfg`）補上對齊原廠的 sensor driver（`CONFIG_PMBUS`、`ISL68137`、`MP9945`、`MP5990`、`INA2XX`、`LTC2945`、`MAX15301`、`NCT7363`、`MAX31790`），重編 kernel 後重燒。
- **驗證**：重開機後 sensor driver 從 1 → **9 個**；手動綁 VR（`pmbus 0x60`）讀到 **12.15V**，證明 PMBus／kernel driver 正常運作。
- **備註**：子板（風扇板／PDB／PSU）的 sensor 尚未自動上線，因板上 **FRU EEPROM 為空白**，Entity-Manager 不會 probe 子板 config；需程式化 FRU 或手動配置才會自動建立。

### 問題四：VR sensor 未自動上線（2026-07-29，需 kernel + dbus-sensors 兩處修）
> 這是讓 raa229141 / mp9945 這 6 顆 VR 從「driver 有、但開機後沒 sensor」變成「開機自動綁定並產生 D-Bus sensor」的關鍵。**raa229141 需要同時修兩個地方才會出 sensor。**

#### 4-1 mp9945 driver 缺失（已解決）
- **現象**：`3-0070/71` 的 mp9945 VR 無對應 driver 可綁。
- **根因**：此 kernel 樹的 pmbus 沒有 mp9945 driver。
- **解法**：新增 patch `0601-hwmon-pmbus-add-mp9945-driver.patch`（backport mainline `mp9945.c`）。
- **驗證**：`3-0070/71` 開機自動綁定 `mp9945` driver ✓。

#### 4-2 raa229141 根因一：kernel isl68137 用錯資料格式（DIRECT → LINEAR）
- **現象**：`3-0060/62/64/66` 綁 `isl68137` 時 dmesg 報 `Failed to identify chip capabilities`（`pmbus_identify_common` 失敗）→ probe 中止，VR 不綁。硬體確認存在（`i2cdetect` 見 60/62/64/66，`i2cget` 有回應）。
- **根因**：原本把 `raa229141` map 到 `raa_dmpvr2_2rail`（**DIRECT** 格式）。但 raa229141 的 PMBus 資料是 **LINEAR** 格式，用 DIRECT 去 identify 一定失敗。mainline 是 map 到 `raa_dmpvr2_2rail_pmbus`（LINEAR）。
- **解法**：重寫 patch `0600-hwmon-isl68137-add-raa229141-device-id.patch` — 新增 `enum variants` 的 `raa_dmpvr2_2rail_pmbus` + probe case（全 PSC format = `linear`、pages = 2、掛 `raa_dmpvr2_read/write_word_data`），並把 `raa229141` 在 i2c_device_id / of_device_id 都 map 到這個新 variant。
- **驗證**：kernel 重燒後手動 `new_device raa229141` → 綁定 `isl68137` + 產生 hwmon，**不再** Failed to identify ✓。

#### 4-3 raa229141 根因二：dbus-sensors psusensor 不認 RAA229141 type
- **現象**：kernel 修好後，開機仍沒自動建立 `3-0060~66`（bus3 只有 mp9945 的 70/71）。
- **根因**：真正在開機時對 VR 下 `new_device` 的是 **psusensor**（`/usr/libexec/dbus-sensors/psusensor`），不是 entity-manager。它的 `I2CDeviceTypeMap`（`src/psu/PSUSensorMain.cpp`）有 RAA229001/004/126，但**缺 RAA229141** → 遇到 config 的 `"Type":"RAA229141"` 就靜默跳過，因此從沒被建立。（mp9945 在 map 裡所以成功。）EM config `VORTEX-HPM.json` 兩板完全相同。
- **解法**：新增 patch `0005-psusensor-add-raa229141-device-type.patch`（加一行 `{"RAA229141", I2CDeviceType{"raa229141", true}}`），並掛進 `dbus-sensors_%.bbappend` 的 `aspeed-g7` `SRC_URI`。重建 dbus-sensors 後**重燒 rofs（mtd4）**。
- **驗證（2026-07-29 重燒 + 重開機）**：
  - `3-0060/62/64/66` 開機自動綁定 `raa229141`/`isl68137`、`3-0070/71` 綁 `mp9945` ✓
  - hwmon 14 → **18**；板上 psusensor binary 已含 `RAA229141` ✓
  - D-Bus 出現 VR sensor：`Volt_HPMVR0~3`（raa229141 各 In1/Out1/Out2）+ `Volt_HPMVR4/5`（mp9945 In/Out），對應 current / power 也一併出現 ✓
- **重點結論**：**raa229141 要兩處都修才會出 sensor —（1）kernel isl68137 driver 用 LINEAR variant，（2）dbus-sensors psusensor type map 補 RAA229141**；只修一邊都不會有 sensor。

---

## 三、實際改動

### 3.1 開機 + 基本 sensor driver（2026-07-22，3 個檔案）

| # | 檔案 | 改動內容 |
|---|---|---|
| 1 | `.../recipes-kernel/linux/linux-aspeed/ast2700a1-dcscm.dts` | flash 佈局改成對齊 PEGA（kernel 10MB、rofs@0xe20000、加回 sofs，共 6 分割） |
| 2 | `build/conf/local.conf` | 新增 `KERNEL_DTBVENDORED = "1"`（修正 config node 名稱） |
| 3 | `.../recipes-kernel/linux/linux-aspeed/ast2700-dcscm.cfg` | 補上 sensor kernel driver（`CONFIG_PMBUS` / `ISL68137` / `MP9945` / `MP5990` / `INA2XX` / `LTC2945` / `MAX15301` / `NCT7363` / `MAX31790`） |

### 3.2 VR sensor 自動上線（2026-07-29，新增/修改）

| # | 檔案 | 改動內容 |
|---|---|---|
| 4 | `.../linux-aspeed/0601-hwmon-pmbus-add-mp9945-driver.patch` | **新增**：backport mainline `mp9945.c`，讓 `3-0070/71` mp9945 VR 有 driver 可綁 |
| 5 | `.../linux-aspeed/0600-hwmon-isl68137-add-raa229141-device-id.patch` | **重寫**：新增 `raa_dmpvr2_2rail_pmbus`（LINEAR）variant + probe case，並把 `raa229141` map 到它（原本錯用 DIRECT 的 `raa_dmpvr2_2rail` 導致 identify 失敗） |
| 6 | `.../recipes-phosphor/sensors/dbus-sensors/0005-psusensor-add-raa229141-device-type.patch` | **新增**：psusensor `I2CDeviceTypeMap` 補 `{"RAA229141", {"raa229141", true}}`，psusensor 才會對 VR 下 `new_device` |
| 7 | `.../recipes-phosphor/sensors/dbus-sensors_%.bbappend` | 把 `0005-...patch` 掛進 `aspeed-g7` 的 `SRC_URI:append` |

> 註：每個 kernel patch 都必須帶 `Upstream-Status:` header，否則 `do_patch` QA 會失敗。

---

## 四、燒錄方式（帶內 flashcp，免拆 SF600）

透過 SSH 直接在板子上重燒，效率高、免夾具：

1. 傳送新 image 到板子 `/tmp`
2. `flashcp -v` 燒 **kernel → mtd3**、**rofs → mtd4**（verify 100% 通過）
3. reboot → 成功開機

> u-boot / boot 區維持 PEGA 原廠版本，僅更新 kernel + rofs。

**注意事項（2026-07-29 實務）**：
- kernel driver 的修改（mp9945 / isl68137）只需重燒 **mtd3（kernel）**；dbus-sensors 的修改需重燒 **mtd4（rofs）**。
- VR-enabled kernel 的 FIT 已達 9438000 B，超過 `do_generate_static` 的分割 slot（9437184 B）而報 **「FIT too large」** — 此錯誤**可忽略**，因為 `image-kernel`（含 initramfs 的 fitImage）與 rofs squashfs 在該步之前已產出；直接個別 `flashcp` 到 mtd3（10 MB slot）/ mtd4 即可。
- 重燒後若 `reboot` 未生效（uptime 持續累加），改用 `systemctl reboot -f` 強制重開。

---

## 五、後續工作（Next Steps）

- [x] **驗證 sensors kernel driver**（溫度 / 電壓 / 風扇 / PSU）— driver 已補齊、VR 讀值實測通過
- [x] **VR sensor 自動上線** — raa229141（isl68137，LINEAR）+ mp9945 已可開機自動綁定並產生 D-Bus sensor（`Volt_HPMVR0~5`）
- [x] VR 專用格式修正 — `isl68137` 已支援 `raa229141`（改用 `raa_dmpvr2_2rail_pmbus` LINEAR variant）
- [ ] **mp5990 × 2（bus57）補齊** — 目前 bus57 未建立（疑 mux / FRU-gated 子匯流排），VR 最後一塊缺口
- [ ] 與原廠板（10.89.89.24，107 sensors）**同 power state 下逐項比對**補齊（注意：原廠板 host power OFF 時 sensor tree 會歸零，需兩板同狀態才可比對）
- [ ] 完整 image（含 u-boot）一致性驗證（出貨前）
- [ ] 改動 commit 進版控

---

## 摘要一句話

**三個開機阻斷問題（config node 名稱、flash 佈局、缺 sensor kernel driver）先前已解決；2026-07-29 進一步讓 VR sensor 自動上線 — raa229141 需同時修 kernel isl68137（DIRECT→LINEAR）與 dbus-sensors psusensor type map 兩處，加上 mp9945 driver backport，6 顆 VR 現已在開機後自動綁定並產生 D-Bus sensor；剩 mp5990×2（bus57）為最後缺口。**
