# RL78／F24 CAN Bootloader App

[繁體中文](README.zh-TW.md) | [English](README.md)

RL78／F24 R7F124FPJ5xFB 的 Boot-aware App，配對 `..\RL78_F24_Boot_loader_CAN`。映像從 `0x2000` 開始，預期由 Boot handoff 啟動，不作為 standalone reset 安裝。

INFO health page `0x1B` 在初始化、CAN 設定及觀察到 timer IRQ 後回報 APP_READY。Tool 在 END 後檢查 live App version／build／size，補足 Boot CRC 驗證。見[更新確認](https://released.github.io/slide_simple_renesas_isp_tool/#update-confirmation)及[移植指南（繁中）](https://released.github.io/slide_boot_loader_for_RL78/#boot-app-porting)。

## 公開範例與 checkout 配置

- [CAN Transfer benchmark](https://github.com/released/RL78_F24_CAN_Transfer)
- [配對 Boot 專案](https://github.com/released/RL78_F24_Boot_loader_CAN)
- [此 App 專案](https://github.com/released/RL78_F24_Boot_loader_CAN_app)

- 每個工程都包含自己的 SC output、board sources、image／CAN／RAM 契約、parser 與建置工具。編譯 App 不需要相鄰 checkout。
- 使用合併安裝映像時，保留同一上層目錄下各 repository 的精確名稱，ZIP 解壓縮後移除 `-main` 後綴。
- 配對 [Boot README](https://github.com/released/RL78_F24_Boot_loader_CAN#readme)提供接線、完整 Flash geometry、Boot 決策與 recovery 說明。

## App-only IRQ 擴充

修改 `app_image_config.h` 與 `app_irq_handlers.h`。Pre-build 產生 `ftable.inc`、`app_identity.h`、`app_irq_table.inc` 及 `ftable_RL78_F24.asm` wrapper。產物可供檢查，設定應修改 C 輸入。設定變更後，post-build 會拒絕過時的 linked metadata／vectors。

- App release 設定位於 `app_image_config.h`。
- 本地 `image_metadata_config.h` 負責 format／MCU／Flash／policy／IRQ ABI，`can_boot_config.h` 負責 CAN，`boot_app_handoff.h` 負責 no-init RAM，均須與配對 Boot 相容。
- `image_metadata.c/.h` 分別用於 App parsing 與 Boot validation 的獨立編譯，expected values 來自 `image_metadata_profile.c`。
- 詳見 [C-header 實作指南](https://released.github.io/slide_boot_loader_for_RL78/#device-metadata-vector-workshop)與 [metadata C APIs](https://released.github.io/slide_boot_loader_for_RL78/#device-metadata-parser)。

每增加一個一般 interrupt：

1. 從此 MCU 的 `iodefine.h` 與硬體 interrupt-vector table 找到 physical vector byte 位址。
2. 在此 App CS+ 工程註冊其 C source。
3. 定義一個 global `#pragma interrupt Name` ISR，不使用 `vect=`。
4. 在 `APP_IRQ_HANDLERS(X)` 加入 vector／function 配對。
5. 初始化 peripheral、清除 pending causes 並啟用使用的 IRQ，再 clean rebuild／更新 App。

- 範例將 `0x2E`（`INTTM01`、TAU0 channel 1）對應至 `Device_TimerIsr`。Boot 擁有 physical vectors，App table 提供 RETI destinations。
- Boot／App 是分別 linked 的映像，可使用相同 ISR 名稱。未使用的來源保持 masked，default RETI 不清除 peripheral causes。
- 見 [interrupt ownership](https://released.github.io/slide_boot_loader_for_RL78/#device-irq-ownership)。

## 記憶體配置

| 範圍 | 用途 |
| --- | --- |
| `0x00000..0x01FFF` | 保留 Boot，不在 update BIN 內 |
| `0x02000..0x020FF` | 64 個四-byte App branch entries |
| `0x02100..0x021FF` | 256-byte metadata region，format 6 |
| `0x02100..0x0217F` | 128-byte defined core |
| `0x02180..0x021FF` | 128 reserved bytes，`0xFF` |
| `0x02200..linked end` | App startup／code／constants |
| 映像最後四 bytes | Little-endian CRC32 |
| 映像結尾之後至 `0x3FBFF` | 未用滿容量時，不屬於此映像 |
| `0x3FC00..0x3FFFF` | 受保護的最後 1 KiB |

App slot = `0x2000 + physical_vector_byte_address * 2`，容量為 `0x3DC00`（252928）bytes。由 map 推導的實際長度採四-byte 對齊，包含 table、metadata 與 CRC。

## Runtime identity 與 Boot provenance

`app_runtime_log.h` 的 `APP_RUNTIME_LOG_TAG` 是獨立於 metadata semantic version 的觀察 tag。選擇 `"V1"` 或 `"V2"`，再 clean rebuild App，可用於辨識不同更新測試。

```text
F24 CAN DEVICE APP: boot-validated; X1=4M CPU/CAN40
app image tag: V1
CAN update: completed
log(timer)-V1: 0
log(timer)-V1: 1
```

- `boot-validated` 代表 Boot 在 `0xFF714` 提供一次性 signature。只有 `0xFF718` 的獨立 signature 記錄完整更新後，才顯示 `CAN update: completed`。
- App 在 board 初始化前消費並清除兩個 signature。缺少 handoff 時會要求返回 Boot。
- 十進位 counter 從零開始，每秒在 main 列印，不在 timer ISR 列印。

## CAN 返回 Boot

- Classical CAN 預設 500 kbit/s：P10 TX、P11 RX、P12 LOW。
- UART0 P15／P16 為 115200 baud 診斷輸出。
- Clock：X1 4 MHz → PLL 80 MHz → CPU／CAN 40 MHz。
- CAN request 使用 polling，TAU0 channel 1 使用 IRQ。

- Analyzer discovery 使用 standard `0x700`、DLC 2、`07 00`。App 在 `0x701`、DLC 8 回覆 INFO page 0 與 application state。
- ENTER `0x06`、DLC 1 在 ACK 後，才於 `0xFF71C` 記錄 request 並 reset。Boot 消費該 request，啟動有效 App 的 inactivity window。
- Tool 操作為 `Discover Target` → `Enter Boot` → `Start Device Update`。Discovery 已回報 Boot 時省略 ENTER。
- [操作指南](https://released.github.io/slide_simple_renesas_isp_tool/#mcu-can-device)說明 START 前的 30 秒 timeout 與重新 discovery。

本地 `can_boot_config.h` 定義 IDs／rate declarations，並與配對 Boot 保持相容。`hal/device/f24_device_config.h` 負責 timing overrides。不同 bitrate 須同步 Boot／App 設定，依 [250K／500K／1M 步驟](https://released.github.io/slide_boot_loader_for_RL78/#device-can-bitrate)處理。Host Link baud 與診斷 UART baud 各自獨立。

- `APP_IMAGE_VERSION_CONTROL` 預設為 `0U`。已安裝的有效 App 若設定 `1U`，一般更新只允許同版／新版 App semantic version。
- Boot／App 發布各自獨立，minimum Boot 與 IRQ／layout 契約決定相容性。
- 見[版本政策與維護](https://released.github.io/slide_simple_renesas_isp_tool/#force-old-version)。CRC 與版本排序不提供密碼學認證。

## 建置與產物

以 CS+ 與 CC-RL 開啟此工程的 `.mtpj`，執行 **Build / Rebuild**。既有工程建置 hooks 會自動執行。

<details><summary>選用命令列建置</summary>

可直接使用 CS+／CC-RL 建置，不需要 Python 或 SRecord。以下為使用 Windows PowerShell 5.1／.NET，在此 App 目錄執行的替代入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

</details>

- 初次合併安裝先建置 Boot，再建置 App。Transfer、Boot 與 App 各自獨立建置，選用 `build.ps1` 只建置所選工程。
- App-only 發布不重建 Boot。MTPJ pre／post-build hooks 執行本地 `tools/prepare_projects.ps1` 與 `tools/package_images.ps1`。

- 封裝驗證 linked S-record／map、metadata 與 ISR targets，推導對齊後的映像長度、寫入 metadata size 並附加 CRC32。
- 不需要手動定義 image size。Source／header 變更後應 clean rebuild，不直接重新封裝過時產物。

| 檔案 | 用途 |
| --- | --- |
| `DefaultBuild/RL78_F24_Boot_loader_CAN_app_update.bin` | Tool CAN App 更新 |
| `DefaultBuild/flash_app_variable_CRC.hex` | 封裝的 App-only 燒錄映像 |
| `DefaultBuild/flash2000_3FBFF.hex` | 依允許 partition 命名的相同 App HEX，實際 populated length 仍可變 |
| `DefaultBuild/app_build_report.html` | 離線實際 BIN metadata、byte 位址、CRC／SHA-256 與 vector table |
| 根目錄 `boot_app.hex`／`boot_app.bin` | 初次合併安裝，validated Boot MOT／map 可用時產生 |
| `DefaultBuild/RL78_F24_Boot_loader_CAN_app.mot`／`.map` | 原始 compiler／debug／packaging 輸入，不是 Tool 更新映像 |

- Packager 從 raw MOT 排除 device-file physical／debug records。燒錄器安裝使用 packaged HEX 或 combined HEX，Tool 使用 update BIN。
- Git 發布時 DefaultBuild 只保留 update BIN。Reports／HEX／compiler outputs 可由重建產生，根目錄 combined images 保留。
- 見[發布與復原](https://github.com/released/simple_renesas_isp_tool/blob/main/docs/GITHUB_PUBLISH_zh-TW.md)及[瀏覽器建置摘要](https://released.github.io/slide_boot_loader_for_RL78/#device-app-build-report)。

## 使用 E2 Lite 除錯

- App 預期 Boot 建立 clock 與 handoff。整合測試先燒錄 combined Boot／App，保留 physical vectors／option bytes，載入 App symbols，再從 reset 經 Boot 執行。
- 把 raw compiler records 下載到 Boot-owned addresses，不是正式 App-update 路徑。
- Startup／linker 與 symbol-loading 注意事項見[移植流程](https://released.github.io/slide_boot_loader_for_RL78/#boot-app-porting)。

## 驗證要求

- `.app_vectors` 保持在 `0x2000..0x20FF`，metadata 在 `0x2100..0x21FF`，一般 code 從 `0x2200` 或之後開始。
- 檢查全部 64 branch destinations、mapped RETI handlers 與 default BRK RETB。
- Linked identity 須符合可編輯 headers，並檢查 image size、partition、reserved bytes 與獨立計算的 CRC。
- SC 重新產生後，核對 App projections／hooks 及 no-`vect=` mapping。
- 三工程完整 clean build 後，從 Boot 執行 `test.ps1`，檢查 artifacts／RAM RFD／metadata／vectors／corruption。選用 native C／Tool models 使用 `-ToolProject <Tool checkout>`。
- 實板確認 END、reset、APP_READY／live identity 與 UART tag／counter。Tool 自動儲存 Firmware update report。

一般 500K 更新、CRC、App startup 與 UART counter [已驗證](https://released.github.io/slide_simple_renesas_isp_tool/#f24-device-update-example)。其他 rates、IRQ mappings、壓力、取消／斷線及斷電，仍是連結 acceptance matrix 中的獨立測試。

## App 計時測試映像

- 成功建置 App 後，`test_bins/auto/` 會產生以 FF 填充的測試 BIN。`test_bins/auto/index.html` 依實際 size、CRC 與 hash 列出可選映像。
- 測試集包含支援的 Flash-budget tiers 與宣告的 App capacity。小於可執行映像或大於實體 Flash 的 tier 會略過。
- `DefaultBuild/*_update.bin`、code、IRQ tables 與 release 設定保持不變。僅更新測試映像的長度、FF padding 與最後 CRC。
- 自動重建僅更新這組受管理的檔案，遇到已變更或未知的檔案時停止取代。手動 `generate_test_bins.bat` 另建一批。
- 量測時使用相符的 ISP workflow，保留 JSON／HTML operation report。

詳見 [測試映像指南](https://released.github.io/slide_boot_loader_for_RL78/#device-test-images)。

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## UART0 本機 reset

- 診斷 UART0 使用 115200、8-N-1。Terminal TX 接 Device UART0 RX，兩端共地。
- 傳送 `z` 或 `Z`，由前景迴圈要求一般 MCU reset。
- App 重啟沿用既有 Boot／App 驗證流程。Tool Enter Boot 仍為獨立的更新模式操作。

## 角色與啟動流程

- 角色：App。
- [F24／CAN Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-f24-can)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
