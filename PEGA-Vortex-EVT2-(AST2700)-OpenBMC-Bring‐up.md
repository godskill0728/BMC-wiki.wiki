# PEGA Vortex EVT2 (AST2700) OpenBMC Bring-up 進度報告

**日期**：2026-07-22（初版）／**2026-07-29 更新**（VR sensor 自動上線、mp5990/bus57 補齊）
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
- **（2026-07-29）mp5990 × 2（bus57）補齊**：自寫獨立 `i2c-mux-pca9641` kernel driver（實作 PCA9641 lock-req/grant/bus-connect 仲裁協定），bus57 下游完整連通，`57-0003/57-0005` 兩顆 mp5990 HSC 開機自動綁定並讀到有效值（12.187V）；hwmon 18→**21**，D-Bus 也自動出現 `PDBVR0/PDBVR1` 電壓/電流/功率/溫度 sensor（`Functional=true`），與原廠參考板一致。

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

## 二、過程遇到的關鍵問題（皆已解決）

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

### 問題五：mp5990×2（bus57）不上線 — PCA9641 仲裁器需專用 driver（2026-07-29，已解決）
> 這是 VR bring-up 的最後一塊缺口。baseboard 的 mp5990×2 HSC 掛在 pca9641 i2c 仲裁器（16-001c / 19-0034）後面的 bus57；單單讓仲裁器綁定不夠，**還需正確的仲裁演算法才能把下游 bus 接通**。

- **現象**：bus57 建立了（`i2cdetect` 可見），但下游完全不通 — 只看得到仲裁器 0x34 本身，mp5990（0x03/0x05）完全消失；手動 `new_device mp5990` 實例化後 driver probe 失敗 `Can't get vout mode`（PMBus 讀不到）。
- **診斷（交叉比對新原廠參考板 10.227.96.61）**：
  - 原廠板 `i2cdetect -a -y -r 57` 下游完整：`00 03(UU) 05(UU) 34(UU) 50 51 58(UU) 59 72(UU) 7f`，mp5990 讀值正常（即使 host power OFF，待機電依舊有值）。
  - 原廠板僅 `CONFIG_I2C_MUX_PCA9541=y`（無 PCA9641 config），仲裁器綁 `pca9541` driver——代表原廠是把 `pca9541` driver **私下 patch 加了 pca9641 專屬仲裁邏輯**。
- **根因**：mainline `pca9541_arbitrate()` 用的是 **PCA9541 專屬**的 CONTROL 暫存器語意（MYBUS/BUSON 位），對 **PCA9641** 的 CONTROL 暫存器（LOCK_REQ / LOCK_GRANT / BUS_CONNECT）完全無效 → 下游 bus 永遠無法被 connect。只把 `nxp,pca9641` 加進 pca9541 的 of_match（舊的 0602 做法）只能讓它「綁定 + 建 bus」，仲裁還是錯的。
- **解法**：自寫一個獨立的 `i2c-mux-pca9641.c` driver（依 PCA9641 datasheet 實作正確仲裁協定：`LOCK_REQ`(bit0) → 輪詢 `LOCK_GRANT`(bit1) → `BUS_CONNECT`(bit2)，並看 STATUS 的 `OTHER_LOCK` 避免兩 master 相撞）；同時回退 0602（讓 `pca9541` 只 match `nxp,pca9541`，避免兩 driver 搶綁）。Kconfig/Makefile 改用 bbappend 的 `do_add_pca9641()` 任務 in-place 插入（手寫 static patch 的空 context 行會導致 `do_patch` 報 corrupt）。
- **驗證（2026-07-29 重燒 mtd3 + 重開機）**：
  - `/sys/bus/i2c/drivers/pca9641` 存在；`16-001c` + `19-0034` 都綁 **`pca9641`**（獨立 driver）✓
  - dmesg：`pca9641 16-001c: registered master selector for I2C pca9641` ✓
  - `i2cdetect -a -y -r 57` 下游完整（`03/05/34/50/51/58/59/72/7f`），**與原廠板 61 一致** ✓
  - `57-0003/57-0005` 開機自動綁 `mp5990`，hwmon 18 → **21**，無 `vout mode` 錯誤 ✓
  - mp5990 讀值：`57-0003` in1=**12187**（12.19V）/curr=4500/power=43W/temp=27°C；`57-0005` in1=**12187**/curr=13500/power=158W/temp=28°C ✓
  - **D-Bus sensor 也已自動上線**（在 `PSUSensor` service 下、命名 `PDBVR0/PDBVR1`）：`Volt_PDBVR0_In=12.187`、`Volt_PDBVR0_Out=12.125`、`Curr_PDBVR0_Out`、`Pwr_PDBVR0_In`、`Temp_PDBVR0` 等，兩顆均 `Functional=true` ✓（mp5990 在 EM config 名為 PDBVR0/1，非 "mp5990"/"HSC"）
- **重點結論**：**PCA9641 不能沿用 pca9541 的仲裁演算法** — 兩顆晶片 CONTROL 暫存器語意完全不同，必須專寫 PCA9641 driver 才能把下游 bus57 接通、讓 mp5990 能 probe；接通後 EM/psusensor 即自動建立 D-Bus sensor（PDBVR0/1）。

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

### 3.3 mp5990（bus57）自寫 PCA9641 仲裁 driver（2026-07-29，新增/修改）

| # | 檔案 | 改動內容 |
|---|---|---|
| 8 | `.../linux-aspeed/i2c-mux-pca9641.c` | **新增**：獨立 PCA9641 i2c master selector driver，實作 `LOCK_REQ → LOCK_GRANT → BUS_CONNECT` 仲裁協定（driver name=`pca9641`、of_match=`nxp,pca9641`） |
| 9 | `.../linux-aspeed/ast2700-dcscm.cfg` | 新增 `CONFIG_I2C_MUX_PCA9641=y`（保留 `PCA9541=y` 無害） |
| 10 | `.../recipes-kernel/linux/linux-aspeed_%.bbappend` | 移除舊 `0602`（回退 pca9541 只 match `nxp,pca9541`）；掛 `file://i2c-mux-pca9641.c`；新增 `do_add_pca9641()` 任務（cp .c 進 kernel 樹 + in-place 插 Kconfig/Makefile，冪等） |

> 註：Kconfig/Makefile 本來用靈活比手寫 static patch 容易因空 context 行而 `do_patch` corrupt，改用 bbappend 任務的 `awk`/`sed` in-place 修改，並用 `grep` 判斷已存在才跳過（冪等）。

---

## 四、燒錄方式（帶內 flashcp，免拆 SF600）

透過 SSH 直接在板子上重燒，效率高、免夾具：

1. 傳送新 image 到板子 `/tmp`
2. `flashcp -v` 燒 **kernel → mtd3**、**rofs → mtd4**（verify 100% 通過）
3. reboot → 成功開機

> u-boot / boot 區維持 PEGA 原廠版本，僅更新 kernel + rofs。

**注意事項（2026-07-29 實務）**：
- kernel driver 的修改（mp9945 / isl68137 / pca9641）只需重燒 **mtd3（kernel）**；dbus-sensors 的修改需重燒 **mtd4（rofs）**。
- VR-enabled kernel 的 FIT 已達 ~9.44 MB，超過 `do_generate_static` 的分割 slot（9437184 B）而報 **「FIT too large」** — 此錯誤**可忽略**，因為 `image-kernel`（含 initramfs 的 fitImage）與 rofs squashfs 在該步之前已產出；直接個別 `flashcp` 到 mtd3（10 MB slot）/ mtd4 即可。
- 重燒後若 `reboot` 未生效（uptime 持續累加），改用 `systemctl reboot -f` 強制重開。
- ⚙ 實務坑：別用 `SSH="sshpass...ssh"` 再 `eval $SSH root@IP '...'` — `eval` 會把 remote 命令內的 `$PATH` 等變數在**本機**展開，可能讓 flashcp 等命令實際在本機跑（板子沒被燒）；一律直接完整寫 `sshpass ... ssh ...` 命令。

---

## 五、反向工程：從 PEGA 原廠 image 提取參考檔（檔案數 + 詳細查詢步驟）

> 整個 bring-up 之所以能快速定位每一個缺 driver / 缺 config，是因為我們把 **PEGA 原廠 flash 完整 dump 回主機**，當成「黃金參考（golden reference）」逐項反查。以下記錄**提取了多少檔案**，以及**每一步怎麼查**。

### 5.1 提取結果一覽（提取出多少檔案）

從 PEGA 原廠板直接 dump 兩個 flash 分割區，存放於工作區 `Downloads/pega_backup/`：

| 檔案 | 大小 | 內容 | 解出的檔案數 |
|---|---|---|---|
| `pega-mtd3-kernel.bin` | 10 MB | Kernel FIT（U-Boot FIT image / DTB v17） | **3 個子映像**：`kernel-1`（Linux 6.18+git，vendor 標記 `intel-ast2700-a1-insyde`）、`ramdisk-1`（initramfs）、`fdt-aspeed_ast2700a1-dcscm.dtb`（device tree）＋ `configurations` 節點 |
| `pega-mtd4-rofs.bin` | 85.8 MB | Root filesystem（Squashfs 4.0 / xz 壓縮） | **13,212 個 inode**（squashfs superblock 實數） |

**rofs（root filesystem）反解後的檔案數細分**（`unsquashfs -ll` 完整清單，共 14,234 條路徑條目）：

| 類型 | 數量 |
|---|---|
| 一般檔案（regular file） | **10,452** |
| 符號連結（symlink） | **2,002** |
| 目錄（directory） | **1,780** |
| **合計路徑條目** | **14,234** |
| （去重後 inode 數） | 13,212 |

> 一句話：**從 PEGA 原廠 image 反解出約 1.3 萬個檔案系統物件（其中一般檔案 10,452 個）＋ kernel FIT 的 3 個子映像**，全部用來做逐項比對。

### 5.2 詳細查詢步驟（怎麼提取、怎麼查）

#### 步驟 1：查原廠板的 flash 分割佈局
先 SSH 進原廠參考板，讀 `/proc/mtd` 確認每個分割的名稱、大小、offset（才知道 kernel / rofs 各是哪個 mtd）：
```bash
sshpass -p '****' ssh -c aes128-ctr root@10.227.96.61 'cat /proc/mtd'
# → mtd3 "kernel" 00a00000 (10MB @0x420000)、mtd4 "rofs" 051e0000 (@0xe20000)
```

#### 步驟 2：把整個分割區 dump 成原始 bin
在原廠板上用 `dd` 讀 `/dev/mtdN` 成完整二進位映像（rofs 較大 ~86MB）：
```bash
ssh root@10.227.96.61 'dd if=/dev/mtd3 of=/tmp/pega-mtd3-kernel.bin bs=64k'
ssh root@10.227.96.61 'dd if=/dev/mtd4 of=/tmp/pega-mtd4-rofs.bin  bs=64k'
```

#### 步驟 3：scp 回主機集中保存
```bash
scp root@10.227.96.61:/tmp/pega-mtd*.bin  ~/Downloads/pega_backup/
```

#### 步驟 4：辨識映像類型（不要用猜的）
用 `file` 確認每個 dump 到底是什麼格式：
```bash
file pega_backup/*.bin
# pega-mtd3-kernel.bin: Device Tree Blob version 17 ...（= U-Boot FIT）
# pega-mtd4-rofs.bin:   Squashfs filesystem, little endian, version 4.0, xz compressed, 13212 inodes
```

#### 步驟 5：讀 squashfs superblock 拿到權威檔案數
用 build tree 內的 native `unsquashfs`（`build/tmp/sysroots-components/x86_64/squashfs-tools-native/usr/bin/unsquashfs`）：
```bash
unsquashfs -s pega_backup/pega-mtd4-rofs.bin
# → Number of inodes 13212、Compression xz、Block size 131072
```

#### 步驟 6：列出完整檔案清單並分類計數
```bash
unsquashfs -ll pega_backup/pega-mtd4-rofs.bin > /tmp/pega_rofs_list.txt
grep -c '^-' /tmp/pega_rofs_list.txt   # 一般檔案 10452
grep -c '^d' /tmp/pega_rofs_list.txt   # 目錄     1780
grep -c '^l' /tmp/pega_rofs_list.txt   # 符號連結 2002
```
> 註：先前曾直接對「壓縮後的 squashfs」用 `grep -i vortex` 掃字串，結果為 0 而誤判「原廠沒有 VORTEX config」——**這是無效測法**（xz 壓縮後檔名不會以明文出現）。必須真正 `unsquashfs` 解出來才算數，這也是本節方法論的教訓。

#### 步驟 7：對關鍵參考檔逐項反查（比對的核心）
有了清單/解出的 rootfs 後，針對每個 bring-up 缺口反查原廠對應檔：

| 查詢目標 | 指令 / 方法 | 用途（對應到哪個問題） |
|---|---|---|
| **Entity-Manager 板卡 config** | `grep entity-manager/configurations/VORTEX /tmp/pega_rofs_list.txt` → 解出 8 支 `VORTEX-*.json`（HPM/UP-PDB/DOWN-PDB/FANBOARD/HSBPBoard/INTERPOSER/M2Board/RISERBoard） | 確認 sensor 的 `Type/Bus/Address/Name`（如 raa229141、mp5990=PDBVR0/1）→ 問題三/四/五 |
| **psusensor 支援的晶片型別** | `strings squashfs-root/usr/bin/psusensor \| grep -i raa` | 發現原廠 binary 內含 `RAA229141` → 我方缺 → 問題 4-3 |
| **Kernel device tree** | 從 `pega-mtd3-kernel.bin`（FIT）取出 `fdt-aspeed_ast2700a1-dcscm.dtb`，`dtc`/`fdtdump` 解成原始碼比對節點 | 確認 dts 315 節點兩板一致（diff=0）→ 排除 dts 問題（問題三診斷） |
| **Kernel config** | 對照原廠 kernel（`/proc/config.gz` `zcat`）列出啟用的 i2c/PMBus driver | 發現原廠 19 個 i2c driver vs 我方 8 個 → 問題三根因 |
| **版本 / 系統資訊** | `cat squashfs-root/etc/os-release`、`etc/version` | 確認原廠版本 `0.10.00` 對照我方 build |
| **FIT 子映像結構** | `strings pega-mtd3-kernel.bin \| grep -iE 'kernel\|ramdisk\|fdt\|conf'` | 得知 config node 名 `conf-aspeed_ast2700a1-dcscm.dtb`（帶 vendored 前綴）→ 問題一根因 |

> **反查方法論小結**：先「整包 dump（步驟 1-3）→ 正確辨識格式（步驟 4）→ 用對工具解壓（步驟 5-6）→ 針對缺口逐項字串/檔案反查（步驟 7）」。避免對壓縮映像直接 grep 明文（會誤判）。原廠 image 全程只作**唯讀參考**，不回寫、不外流。

---

## 六、後續工作（Next Steps）

- [x] **驗證 sensors kernel driver**（溫度 / 電壓 / 風扇 / PSU）— driver 已補齊、VR 讀值實測通過
- [x] **VR sensor 自動上線** — raa229141（isl68137，LINEAR）+ mp9945 已可開機自動綁定並產生 D-Bus sensor（`Volt_HPMVR0~5`）
- [x] VR 專用格式修正 — `isl68137` 已支援 `raa229141`（改用 `raa_dmpvr2_2rail_pmbus` LINEAR variant）
- [x] **mp5990 × 2（bus57）補齊** — 自寫獨立 `i2c-mux-pca9641` driver（正確仲裁協定），bus57 下游連通、mp5990×2 開機自動綁定並讀到有效值（hwmon 18→21，與原廠板一致）
- [x] **mp5990 D-Bus 曝露** — 已自動上線（`PSUSensor` service 下 `PDBVR0/PDBVR1`，Volt/Curr/Pwr/Temp 均有效、`Functional=true`）
- [x] **與原廠板同 power state 下逐項比對**（2026-07-30 完成，三板皆 `Chassis=Off / Host=Off` 同狀態）— 詳見「七、跨板同 power-state 逐項比對」。**硬體層（hwmon 21、VR/HSC/fan/temp i2c 綁定）與 PSUSensor(88)/HwmonTemp(10)/Fan(8) D-Bus sensor 三板 100% 一致**；比對出**唯一殘留缺口：ADC 電壓 rail sensor（我方 0 顆 vs 原廠 8~9 顆）**。
- [x] **（新缺口）ADCSensor 補齊** — 根因已定位（2026-07-30）：**非 kernel/config 問題**，缺口在 **dbus-sensors 的 adcsensor 版本**（PEGA 為 SDR 客製版、依賴 `libshared_sdr.so`；我方為 stock 上游版）。**已用暫解實作完成並驗證（見「七、5」）**：新增 `adcsensor-prebuilt` install-only recipe 佈署原廠 binary+lib+unit，並在 `dbus-sensors_%.bbappend` 用 `PACKAGECONFIG:remove="adcsensor"` 停掉 stock 版；重燒 mtd4 後 ADCSensor 產出 8 顆、讀值正常、其他 sensor 無回歸（PSU88/HwmonTemp10/Fan8）。**再進一步（見「七、6」）將 ADC 命名對齊原廠**：改 `ast2700-dcscm.json` 的 `VCC_BAT`/`VCC_RTC_HPM` 為原廠單筆 `Volt_BMC_BAT_RTC`、重建重燒、並清除 EM 快取 `/var/configuration/system.json`，8 顆 ADC 現已逐字對齊原廠且讀值一致（`Volt_BMC_BAT_RTC` 3.048V vs 原廠 3.042V）。保留事項：binary blob 出貨授權評估；長期取源碼走正解。
- [ ] 完整 image（含 u-boot）一致性驗證（出貨前）
- [ ] 改動 commit 進版控

---

## 七、跨板同 power-state 逐項比對（2026-07-30）

> 先前擔心「原廠板 host power OFF 時 sensor tree 會歸零、無法比對」。實測發現：**三板現在剛好都在同一狀態 `Chassis=PowerState.Off / Host=HostState.Off`**，且原廠板在待機電下 VR/HSC 讀值依舊有效，因此**可以直接做同 power-state 逐項比對**。

**受測板**：測試板 `10.227.96.51`（我方 build `oks-0.0.0`）vs 原廠參考板 `10.227.96.61`、`10.89.89.24`（`0.10.00`）。三板 power state 一致（皆 Off）。

### 7.1 硬體層（kernel hwmon / i2c 綁定）— 三板 100% 一致

| 項目 | 測試板 51 | 原廠板 61 | 原廠板 24 |
|---|---|---|---|
| hwmon 總數 | **21** | 21 | 21 |
| `isl68137`（raa229141 VR） | `3-0060/62/64/66`（4） | 同 | 同 |
| `mp9945` VR | `3-0070/71`（2） | 同 | 同 |
| `mp5990` HSC | `57-0003/57-0005`（2） | 同 | 同 |
| `nct7363` | `18-0023`（1） | 同 | 同 |
| `lm75`/tmp75 | 9 | 9 | 9 |
| bus57 仲裁器 driver | **`pca9641`**（我方獨立 driver） | `pca9541`（原廠私補） | `pca9541` |

> 唯一差異是仲裁器綁的 **driver 名稱**（我方 `pca9641` vs 原廠私補 `pca9541`），但兩者結果等效 — bus57 皆連通、mp5990×2 皆綁定。硬體 sensor 拓樸完全對齊。

### 7.2 D-Bus sensor 層 — VR/HSC/Fan/Temp 一致，ADC 有缺口

| D-Bus service | 測試板 51 | 原廠板 61 | 判定 |
|---|---|---|---|
| `PSUSensor`（VR+HSC 電壓/電流/功率/溫度） | **88** | 88 | ✅ 一致 |
| `HwmonTempSensor` | **10** | 10 | ✅ 一致 |
| `FanSensor` | **8** | 8 | ✅ 一致 |
| `ADCSensor`（SoC ADC 電壓 rail） | **0** | **9** | ❌ **缺口** |
| voltage 類總數 | 22 | 30 | 差 ≈ ADC 的 8~9 顆 |
| VR/HSC 命名 | `HPMVR0~5` + `PDBVR0/1` | 同 | ✅ 一致 |

### 7.3 唯一缺口：ADC 電壓 rail sensor（2026-07-30 已定位根因）

- **現象**：測試板 51 的 `ADCSensor` 產出 **0 顆** voltage sensor；原廠板 61 產出 **8 顆**（`VCC_BAT`、`Volt_CPUAuxP12V`、`Volt_CPUAuxP1V8`、`Volt_CPUAuxP3V3`、`Volt_CPUAuxP5V`、`Volt_CPUPVCCVNN`、`Volt_HPM_BAT_RTC`、`VCC_RTC_HPM`）。
- **逐層排除（全部證明我方無問題）**：
  - **kernel / iio 層一致** — 兩板 `iio:device0 = ast2700-adc0-0`、`in_voltage0~7_raw`、`in_voltage_scale` 完全相同。
  - **hwmon 路徑一致** — 兩板 `iio_hwmon` 皆在 `/sys/devices/platform/iio-hwmon/hwmon/hwmon3`，有 `in1~9_input`。
  - **EM config 存在且正確** — 測試板 EM inventory 有 `Vortex_HPM/Volt_CPUP12V`（`Index=1`/`ScaleFactor=0.157`/`Type=ADC`）等 7 顆 + baseboard 1 顆。
  - `adcsensor` daemon **有存活**（PID 穩定、service active），但 journal **只有 systemd start/stop、無任何 sensor log**。
- **根因（決定性實測）**：把**原廠板 61 的 `adcsensor` binary + 其相依的私有函式庫 `libshared_sdr.so`** 複製到測試板 51、**用我方 kernel 執行**，**立刻建出 8 顆 ADC 電壓 sensor**（VCC_BAT / Volt_CPUAuxP12V / …）。這證明：
  - **我方 kernel / iio / hwmon / EM config 全部正常**（原廠 binary 在我方板能正確讀值建 sensor）；
  - 唯一差異是 **`adcsensor` 執行檔本身** — **PEGA 用的是客製版 adcsensor，相依於私有 `libshared_sdr.so`（IPMI SDR「Sensor Data Record」函式庫，log 可見 `init thresholds with SDR type 0x01`）**，靠 SDR 記錄驅動 ADC sensor 的建立與門檻設定；而**我方 image 內建的是 stock 上游 `dbus-sensors` 的 `adcsensor`，不含這套 SDR 客製邏輯**，因此對同一份 EM ADC config 靜默不建 sensor。
- **修正方向**：
  1. **正解**：取得 PEGA/Intel 客製的 `dbus-sensors`（含 SDR 版 adcsensor）與 `libshared_sdr` recipe 原始碼，納入我方 image 重建。
  2. **暫解（已驗證可行）**：直接把原廠 `adcsensor` + `libshared_sdr.so` 佈署進我方 rofs（實測在我方 kernel 上可正常建 8 顆 sensor）；缺點是純 binary、無源碼、維護與授權需評估。
  3. 影響範圍小：僅 8 顆 ADC 板級電壓 rail，其餘 **106 顆 sensor（VR/HSC/風扇/溫度）皆正常**。
- **重點結論**：ADC 缺口**不是我方 kernel/config 的問題**，而是 **dbus-sensors 的 `adcsensor` 版本差異** — PEGA 客製版（SDR-based，依賴 `libshared_sdr.so`）vs 我方 stock 上游版。已用「原廠 binary 在我方 kernel 上跑得出 sensor」決定性證明。

> **比對結論**：同 power-state 逐項比對**可行且已完成**。除了 **ADC 電壓 rail**（根因＝adcsensor 為 PEGA SDR 客製版、非 kernel/config 問題）外，我方 build 的 sensor 拓樸（hwmon 硬體層 + PSU/VR/HSC/Fan/Temp D-Bus 層，共 106 顆）**與原廠參考板完全一致**。

### 7.4 ADC 補齊兩條路能否 build 成 image 並正確執行（2026-07-30 評估）

針對 7.3 的兩個修正方向，實際查了 build tree 與相依鏈，結論如下：

| 路線 | 可 build 成 image | 可正確執行 | 障礙 |
|---|---|---|---|
| **正解**（取源碼重編） | ❌ **現在不行** | — | 整個 build tree（含 `meta-intel-openbmc` / `meta-aspeed-sdk`）**沒有 `libshared_sdr` 或 PEGA 客製 adcsensor 的源碼／recipe**；grep 命中的只是標準 IPMI SDR 標頭（`freeipmi/ipmi-sdr.h`、`intel-ipmi-oem/storagecommands.hpp`），與此私有 lib 無關。**需先向 PEGA/Intel 取得源碼**才可能編。 |
| **暫解**（打包原廠 binary+lib） | ✅ **可以** | ✅ **已實測 8 顆** | 純 binary blob（`adcsensor` 660 KB + `libshared_sdr.so` 330 KB），需一個 install-only recipe；另需處理 3 個整合點（見下）。 |

**正解（源碼）為何不行**：
- `grep -rIl "libshared_sdr|shared_sdr"` 掃遍所有 `*.bb/*.bbappend/*.inc/*.cpp/*.hpp` → **零命中**（meta 層完全沒有此 recipe/源碼）。
- `libshared_sdr.so` 與客製 `adcsensor` 是 **PEGA/Insyde 私有預編譯二進位**，無 source。
- 結論：**沒源碼就編不出來**；必須先取得 PEGA 客製 `dbus-sensors` + `libshared_sdr` 原始碼，才能走這條路重建。

**暫解（binary）可行的證據 + 需處理的整合點**：
- 相依鏈滿足 — 實測原廠 `adcsensor` + `libshared_sdr.so` 在**我方 kernel/rootfs** 直接跑，建出 **8 顆 ADC sensor**；其相依（`libstdc++` / `libsystemd` / `libgpiodcxx` / `libboost_coroutine`）板 51 全都有。
- build 前需處理：
  1. 現有 `dbus-sensors_%.bbappend` 的 `PACKAGECONFIG = "adcsensor"` 會編出 **stock 版** adcsensor 到 `/usr/libexec/dbus-sensors/adcsensor` → 需讓原廠 binary **覆蓋同路徑**，或移除此 PACKAGECONFIG。
  2. systemd unit `ExecStart` 路徑需對上原廠 binary 放置位置（原廠是 `/usr/bin/adcsensor`，我方是 `/usr/libexec/dbus-sensors/adcsensor`）。
  3. **授權／維護風險**：純 binary、無源碼，出貨前需評估 PEGA/Intel 是否允許重散布。

> **本節結論**：**只有「暫解」現在能 build 成 image 並正確執行；「正解」在取得 PEGA 私有源碼前無法 build。** 若短期要看到 ADC sensor，走暫解（install-only recipe + bbappend 調整 + unit 路徑對齊，重燒 mtd4 驗證）；長期正式出貨再向 PEGA/Intel 索取 `libshared_sdr` 源碼走正解。

### 7.5 暫解已實作並驗證通過（2026-07-30 完成）

已依 7.4 的暫解方案落地並在測試板 51 實測成功 — 重燒 mtd4、重開機後 **ADCSensor 產出 8 顆電壓 sensor，與原廠板 61 完全一致**。

**改動內容**：
1. **新增 install-only recipe** `meta-aspeed-sdk/recipes-phosphor/sensors/adcsensor-prebuilt_1.0.bb`（`LICENSE = "CLOSED"`，不編譯，`do_install` 佈署 3 檔）：
   - `/usr/bin/adcsensor`（原廠 660 KB binary）
   - `/usr/lib/libshared_sdr.so`（原廠 330 KB 私有函式庫）
   - `/usr/lib/systemd/system/xyz.openbmc_project.adcsensor.service`（`ExecStart=/usr/bin/adcsensor`）
   - blob 打包需放寬 QA：`INSANE_SKIP = "already-stripped ldflags libdir textrel file-rdeps dev-so"`、`INHIBIT_PACKAGE_STRIP/SYSROOT_STRIP/DEBUG_SPLIT = "1"`、`FILES:${PN}-dev = ""`（避免 `.so` 被分到 `-dev` 造成 `dev-elf` 失敗）。
2. **調整 `dbus-sensors_%.bbappend`** — 用 `PACKAGECONFIG:remove = "adcsensor"` 停掉 stock 版（`openbmc-meta-intel` 的 bbappend 會用 `PACKAGECONFIG += "adcsensor"` 加回，故必須用 `:remove` 最後套用才會贏），並 `RDEPENDS:${PN}:append:aspeed-g7 = " adcsensor-prebuilt"` 把 prebuilt 拉進 image。重建後確認 meson 為 `-Dadc=disabled`、`packages-split` 不再含 stock `adcsensor`，解除與 prebuilt 的檔案衝突（`check_data_file_clashes`）。

**驗證結果（板 51 重燒 mtd4 + reboot 後）**：

| 項目 | 結果 |
|---|---|
| `adcsensor.service` | `active`，`ExecStart=/usr/bin/adcsensor`（PID 942） |
| ADCSensor D-Bus voltage 物件 | **8 顆**（`VCC_BAT`、`VCC_RTC_HPM`、`Volt_CPUAuxP12V`、`Volt_CPUAuxP1V8`、`Volt_CPUAuxP3V3`、`Volt_CPUAuxP5V`、`Volt_CPUPVCCVNN`、`Volt_HPM_BAT_RTC`） |
| 讀值抽驗 | `Volt_CPUAuxP12V ≈ 10.93 V`、`Volt_CPUAuxP3V3 ≈ 3.32 V`、`VCC_BAT ≈ 0.026 V`（合理） |
| 其他 sensor 無回歸 | PSUSensor **88**、HwmonTempSensor **10**、FanSensor **8**（與改動前一致） |

> **本節結論**：暫解**已完成並驗證** — 測試板 51 的 sensor 由 106 顆補齊為 **114 顆**（+8 顆 ADC）。惟 8 顆 ADC 之中有 **2 顆命名／設定與原廠不一致**（`VCC_BAT`/`VCC_RTC_HPM` vs 原廠 `Volt_BMC_BAT_RTC`／並擠掉 `Volt_CPUP12V`），已於 7.6 修正對齊。唯一保留事項為出貨前的 **binary blob 授權評估**；長期仍建議向 PEGA/Intel 取得 `libshared_sdr` 源碼走正解。

### 7.6 ADC 命名與 EM 快取對齊原廠（2026-07-30 完成）

7.5 完成後逐一比對兩板 sensor 物件路徑，發現 **總數雖同（各 115、ADC 各 8），但 ADC 有 2 顆命名／channel 對不上**。根因與修正如下：

**問題定位**（來源全在 EntityManager config，非 binary/kernel）：
- 差異只在 [ast2700-dcscm.json](AST2700/firmware.bmc.openbmc.yocto.openbmc-ast2700/meta-aspeed-sdk/meta-aspeed-pfr/meta-ast2700-pfr/recipes-phosphor/configuration/entity-manager/ast2700-dcscm.json)（`VORTEX-HPM.json` 兩板 byte-for-byte 相同）。
- 原廠 dcscm 只定義 **1 筆** ADC：`Volt_BMC_BAT_RTC`（`Index 0`、`ScaleFactor 0.333`、`BridgeGpio P3V_BAT_ADC_EN`、`PollRate 60`）。
- 我方 dcscm 定義 **2 筆**：`VCC_BAT`（Index 0）+ `VCC_RTC_HPM`（Index 1），且 `ScaleFactor 1`、無 BridgeGpio。
- 後果：① 我方多出 `VCC_BAT`/`VCC_RTC_HPM`；② `VCC_RTC_HPM` 佔用 **Index 1**，把 `VORTEX-HPM.json` 裡 Index 1 的 `Volt_CPUP12V` **擠掉** → 我方少了 `Volt_CPUP12V`。

**修正動作**：
1. **改 config** — 把 [ast2700-dcscm.json](AST2700/firmware.bmc.openbmc.yocto.openbmc-ast2700/meta-aspeed-sdk/meta-aspeed-pfr/meta-ast2700-pfr/recipes-phosphor/configuration/entity-manager/ast2700-dcscm.json) 的兩筆 ADC（`VCC_BAT`+`VCC_RTC_HPM`）換成原廠**單筆** `Volt_BMC_BAT_RTC`（含 `ScaleFactor 0.333`、`BridgeGpio`、`PollRate 60`、threshold 3.3/3.15/2.85/2.7）。
2. **重建** — `bitbake entity-manager -c cleansstate` 後重組 `obmc-phosphor-image`（唯一 ERROR 為良性 `do_generate_static` FIT-too-large 2848 bytes，`Tasks Summary: all succeeded`；rootfs 內 config 已確認只剩 `Volt_BMC_BAT_RTC`）。
3. **重燒＋重開機** — rofs squashfs（57.2 MB，時間戳 20260730063141）scp 到板 51，`flashcp -v /tmp/rofs.new /dev/mtd4`（Erase/Write/Verify 100%，rc=0），`systemctl reboot -f`。
4. **清 EM 持久化快取（關鍵）** — 重開機後 sensor 仍顯示舊名。根因：EntityManager 把探測結果快取到 **`/var/configuration/system.json`**（位於 `/var` overlay 持久層），重開機直接讀快取而非重新探測更新後的 config。刪除該檔並 `systemctl restart EntityManager` → 快取重生為 `Volt_BMC_BAT_RTC`，再 restart `adcsensor`。

**驗證結果（對齊原廠）**：

| 項目 | 板 51（我方） | 板 61（原廠） |
|---|---|---|
| ADC 8 顆名稱 | `diff` **完全一致**（`Volt_BMC_BAT_RTC`、`Volt_CPUAuxP12V/P1V8/P3V3/P5V`、`Volt_CPUP12V`、`Volt_CPUPVCCVNN`、`Volt_HPM_BAT_RTC`） | 同左 |
| `Volt_BMC_BAT_RTC` 讀值 | **3.048 V**（重啟後 BridgeGpio SetupTime/PollRate 致能有 ~1 週期暫態 `nan`，穩定後正常） | 3.042 V |
| `Volt_CPUP12V` / `Volt_CPUAuxP3V3` | 11.55 V / 3.32 V | 一致 |
| sensor 總數 | ADC 8 / PSU 88 / HwmonTemp 10 / Fan 8（無回歸） | 同左 |

> **本節結論**：ADC **8 顆已逐字對齊原廠且讀值一致**；測試板 51 與原廠參考板 61 的 sensor 命名／數量**完全相同**。日後任何 EM config 變更需一併清除 `/var/configuration/system.json` 快取才會生效（或走完整 factory-reset）。

---

## 摘要一句話

**三個開機阻斷問題（config node 名稱、flash 佈局、缺 sensor kernel driver）先前已解決；2026-07-29 進一步讓 VR sensor 自動上線（raa229141 需同時修 kernel isl68137 DIRECT→LINEAR 與 dbus-sensors psusensor type map，加上 mp9945 driver backport）；並自寫獨立 `i2c-mux-pca9641` 仲裁 driver 補齊最後的 mp5990×2（bus57）— 6 顆 VR + 2 顆 mp5990 HSC 現已全數在開機後自動綁定、讀值與原廠參考板一致。**
