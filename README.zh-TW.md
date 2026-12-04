# Sample_Project_RH850_S1_Xmodem_Transfer

[繁體中文](README.zh-TW.md) | [English](README.md)

EVM R7F701684／16 MHz 的獨立 RH850／F1KM-S1 Xmodem Transfer 工程。

| 項目 | 設定 |
| --- | --- |
| 映像角色 | Standalone Transfer，獨立於配對 Boot／App 安裝 |
| UART／Xmodem data | RLIN31 TX P0_5、RX P0_4，115200／8-N-1 |
| 診斷 Log | RLIN30 TX P0_2／RX P0_3，115200 8-N-1，經 J14 連至板載 UART／USB |
| Data sink | 僅 RAM，無 Flash erase／program commands |

- `image_metadata_config.h` 負責 MCU、Flash 與 image-format 設定。
- `isp_transport_config.h` 負責所選 data interface。
- 在 CS+ 開啟 `Sample_Project_RH850_S1_Xmodem_Transfer.mtpj`，選擇 `DefaultBuild`，執行 **Build** 或 **Rebuild**。
- 既有 project hooks 驗證 sources 並封裝 `DefaultBuild/Sample_Project_RH850_S1_Xmodem_Transfer.hex`。
- Smart Configurator Generate Code 後，保留已註冊的 project sources，再執行 CS+ **Rebuild**。
- Xmodem control-byte transmission 失敗時取消 streaming，不 reset MCU。

## 硬體連接與映像角色

- Data UART 使用 RLIN31 TX P0_5、RX P0_4，與 bridge UART 交叉連接，設定 115200、8-N-1 並共地。
- 斷開共用 CAN／LPS branches。BLDC Starter Kit V2 移除 J21 3-4 及 5-6，其 10 kOhm 下拉會影響 reset 期間的 UART pins。
- 診斷 UART0 使用 RLIN30 P0_2／P0_3，經 J14 連接，與 binary UART data 獨立。
- 完整 board switch／pin table 見 [RH850 接線](https://released.github.io/slide_boot_loader_for_RH850/serial-device.html#rh850-uart-wiring)。
- [Xmodem 操作](https://released.github.io/slide_simple_renesas_isp_tool/xmodem.html)提供 Tool 步驟，[RH850 Xmodem](https://released.github.io/slide_boot_loader_for_RH850/xmodem-device.html#upgrade-rh850-xmodem)提供配對映像設定與機制。

只安裝本工程的 standalone HEX。Transfer 使用 PING／ECHO、read-only counters 與 CRC128 RAM sink，不擦寫 Flash，也不需要 App BIN。960 KiB App 上限屬於配對 Boot／App 契約。

```mermaid
flowchart TD
  accTitle: 獨立 Xmodem Transfer
  accDescr: 在前景驗證 framed commands 與 RAM 中的 CRC128 blocks，不寫入 Flash。
  A[hardware_init] --> B[loop 處理 framed request]
  B --> C{Request 有效？}
  C -->|否| B
  C -->|PING 或 ECHO 或 INFO| D[送出 framed reply]
  C -->|Transfer stream| E[驗證 blocks 與 RAM CRC32]
  E --> D
  D --> B
```

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

- 本工程包含自己的來源碼、configuration headers 與建置工具，編譯不需要相鄰 Boot、App 或 Transfer checkout。
- 工程目錄名稱與 `.mtpj` 檔名保持一致，必要時移除 ZIP 下載後綴。
- CS+ **Build／Rebuild** 為正常建置入口，已註冊的 pre／post-build hooks 透過安裝的 CS+／CC-RH toolchain 自動執行。

<details>
<summary>選用：自動化命令列建置</summary>

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

此替代入口使用相同工程與檢查。從 CS+ 建置時，既有 hooks 仍使用 Windows PowerShell。

</details>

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

## 診斷文字輸出

工程本地 `retarget_config.h` 在編譯時選擇 formatter：

```c
#define TINY_PRINTF_FULL 1 /* 1: Full C99-format mode; 0: Current mode. */
```

- Mode 變更後須 Rebuild。Full 為預設，支援 C99 integer、string／character、pointer、`f/F/e/E/g/G/a/A`、`n`、`hh/h/l/ll/j/z/t/L`、flags、numeric／dynamic width 與 precision。
- Current 保留既有 format subset、finite rounding 與 attempted-character counts。
- 兩者均保留 streamed precision 與工程有界的 UART0 等待，ISP data 使用獨立介面。

```c
#include "retarget.h"
/* Foreground, after UART0 initialization. Use types matching each format. */
tiny_printf("counter=%lu status=0x%08lX\r\n", counter, status);
tiny_printf("voltage=%*.*f size=%zu\r\n", 12, 3, voltage, size);
```

- Full 使用固定 C locale 與 nearest／ties-to-even rounding。精確十進位轉換不呼叫 vendor `printf`。
- Double／long-double precision 依所選 CC-RH `-Xdbl_size` 設定，兩種類型須相同。多印小數位不會增加 floating-point precision。
- `%lc`／`%ls` 接受 C-locale ASCII wide characters，無法表示的字元回傳負值。一般 `%s` 複製 encoded bytes。
- `%p` 使用 hexadecimal `0x...`，null 為 `0x0`。C standard 將 pointer notation 定義為 implementation-defined。

- Full 回傳 UART 接受的字元數，format／count／encoding error 或 UART timeout 則回傳負值。這不代表 receiver／wire acknowledgement。
- `SendChar()` 在既有等待上限內回傳接受的 unsigned byte 或 -1。Current mode 忽略 hook error，保留 attempted-output count。
- Formatting 在 foreground 執行，不在 ISR 或 Flash P／E 路徑執行。

Format 範例與 mode table 見 [RH850 Log 指南](https://released.github.io/slide_boot_loader_for_RH850/app-development.html#rh850-runtime-log)。

## UART0 診斷 console

- 獨立診斷 UART0 terminal 使用 115200／8-N-1。開機宣告韌體與 console，UART1 保持為二進位通道。
- 有效的 framed ISP request／reply 會列印 sequence、command、length 與 payload，十六進位資料每行八個 bytes，以 CRLF 分隔。CRC128 data block 由獨立 stream receiver 管理，不當作 framed trace。
- UART0 z／Z 在二進位 bus 閒置，且沒有 stream、update 或 partial frame 時要求一般 MCU reset。串流期間延後按鍵動作，不要求 Tool ENTER。
- 診斷輸出有界。文字遺失會明確回報，不改變二進位 wire bytes 或 CRC 接受條件。

## 角色與啟動流程

- 角色：Transfer。
- [RH850／Xmodem Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RH850/architecture.html#boot-flow-rh850-xmodem)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
