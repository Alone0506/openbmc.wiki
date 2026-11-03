本文以 I²C bus 4、7-bit address `0x1D` 的 QEMU 溫度 sensor 為例，說明 OpenBMC 如何分配 MCTP Endpoint ID（EID）、建立 PLDM sensor，並將溫度更新至 D-Bus。整體流程如下：

1. **Entity Manager（EM）發佈設定**：讀取 JSON，建立 D-Bus 設定物件。
2. **MCTPReactor 註冊端點**：偵測 EM 設定，呼叫 `mctpd` 的 `AssignEndpoint`，為裝置分配 EID。
3. **pldmd 探索裝置**：偵測 `mctpd` 發佈的 EID，並透過 `configured_by` association 找到對應的 EM 設定。
4. **pldmd 建立sensor**：查詢 PLDM Terminus ID（TID）與支援的命令，再讀取 Platform Descriptor Records（PDR），依名稱、單位與換算參數建立 D-Bus 物件。
5. **pldmd 更新讀值**：定期透過 PLDM over MCTP over SMBus 讀取 sensor，換算溫度後更新 D-Bus。

## 目錄

- [目錄](#目錄)
- [1. Entity Manager (EM)](#1-entity-manager-em)
- [2. MCTP](#2-mctp)
  - [2.1: Get Endpoint ID](#21-get-endpoint-id)
    - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest)
    - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse)
  - [2.2: Set Endpoint ID](#22-set-endpoint-id)
    - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-1)
    - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-1)
  - [2.3: Get Message Type Support](#23-get-message-type-support)
    - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-2)
    - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-2)
  - [2.4: Get Endpoint UUID](#24-get-endpoint-uuid)
    - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-3)
    - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-3)
- [3. PLDM](#3-pldm)
  - [3.1: GetTID（Base / `0x02`）](#31-gettidbase--0x02)
    - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-4)
    - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-4)
  - [3.2: GetPLDMTypes（Base / `0x04`）](#32-getpldmtypesbase--0x04)
    - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-5)
    - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-5)
  - [3.3: GetPLDMVersion（Base / `0x03`）](#33-getpldmversionbase--0x03)
    - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-6)
    - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-6)
    - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-7)
    - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-7)
  - [3.4: GetPLDMCommands（Base / `0x05`）](#34-getpldmcommandsbase--0x05)
    - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-8)
    - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-8)
    - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-9)
    - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-9)
  - [3.5: GetPDRRepositoryInfo（Platform / `0x50`）](#35-getpdrrepositoryinfoplatform--0x50)
    - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-10)
    - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-10)
  - [3.6: GetPDR（Platform / `0x51`）](#36-getpdrplatform--0x51)
    - [第一筆：Terminus Locator PDR](#第一筆terminus-locator-pdr)
      - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-11)
      - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-11)
    - [第二筆：Numeric Sensor PDR](#第二筆numeric-sensor-pdr)
      - [第一段 Tx：BMC -\> Sensor（Request）](#第一段-txbmc---sensorrequest)
      - [第一段 Rx：Sensor -\> BMC（Response）](#第一段-rxsensor---bmcresponse)
      - [第二段 Tx：BMC -\> Sensor（Request）](#第二段-txbmc---sensorrequest)
      - [第二段 Rx：Sensor -\> BMC（Response）](#第二段-rxsensor---bmcresponse)
    - [第三筆：Sensor Auxiliary Names PDR](#第三筆sensor-auxiliary-names-pdr)
      - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-12)
      - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-12)
    - [第四筆：Entity Auxiliary Names PDR](#第四筆entity-auxiliary-names-pdr)
      - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-13)
      - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-13)
  - [3.7: GetSensorReading（Platform / `0x11`）](#37-getsensorreadingplatform--0x11)
    - [Tx：BMC -\> Sensor（Request）](#txbmc---sensorrequest-14)
    - [Rx：Sensor -\> BMC（Response）](#rxsensor---bmcresponse-14)
- [QEMU sensor原始碼](#qemu-sensor原始碼)

## 1. Entity Manager (EM)

系統啟動時，EM 讀取 JSON 設定，將 `Exposes` 中的項目發佈為 D-Bus 物件。以下設定描述 I²C bus 4、address `0x1D` 的 MCTP 裝置。

```json
{
  "Exposes": [
    {
      "Name": "MCTP Temperature Sensor",
      "Type": "MCTPI2CTarget",
      "Bus": 4,
      "Address": "0x1d"
    }
  ],
  "Name": "Ted_Board",
  "Probe": "TRUE",
  "Type": "Board"
}
```

EM 建立的物件如下；`Address` 顯示為十進位 `29`，即 `0x1D`。

```bash
root@evb-ast2600:~# busctl introspect xyz.openbmc_project.EntityManager /xyz/openbmc_project/inventory/system/board/Ted_Board/MCTP_Temperature_Sensor
NAME                                            TYPE      SIGNATURE RESULT/VALUE              FLAGS
org.freedesktop.DBus.Introspectable             interface -         -                         -
.Introspect                                     method    -         s                         -
org.freedesktop.DBus.Peer                       interface -         -                         -
.GetMachineId                                   method    -         s                         -
.Ping                                           method    -         -                         -
org.freedesktop.DBus.Properties                 interface -         -                         -
.Get                                            method    ss        v                         -
.GetAll                                         method    s         a{sv}                     -
.Set                                            method    ssv       -                         -
.PropertiesChanged                              signal    sa{sv}as  -                         -
xyz.openbmc_project.Configuration.MCTPI2CTarget interface -         -                         -
.Address                                        property  t         29                        emits-change
.Bus                                            property  t         4                         emits-change
.Name                                           property  s         "MCTP Temperature Sensor" emits-change
.Type                                           property  s         "MCTPI2CTarget"           emits-change
```

## 2. MCTP

EM 發佈設定介面後會發出 `InterfacesAdded` signal，dbus-sensors 中的 MCTPReactor 發現 type 為 "MCTPI2CTarget" 後會呼叫 `mctpd` 的 `AssignEndpoint` method，為sensor分配 EID。

此 method 只有一個參數 `physaddr`，型別為 `ay`（byte 陣列），本例內容為 sensor 的 7-bit I²C address `0x1D`。I²C bus 則由 method 所在的介面路徑 `mctpi2c4` 指定，等同以下呼叫：

```bash
busctl call au.com.codeconstruct.MCTP1 \
  /au/com/codeconstruct/mctp1/interfaces/mctpi2c4 \
  au.com.codeconstruct.MCTP.BusOwner1 AssignEndpoint \
  ay 1 0x1d
```

完成分配後，`mctpd` 回傳 `yisb`，各欄位如下。

Reference:

- [CodeConstruct mctpd documentation](https://github.com/CodeConstruct/mctp/blob/main/docs/mctpd.md)

| 欄位   | D-Bus 型別   | 本例                                                 | 說明                                            |
| ------ | ------------ | ---------------------------------------------------- | ----------------------------------------------- |
| `eid`  | `y`：byte    | `9`                                                  | 分配的 Endpoint ID                              |
| `net`  | `i`：int32   | `1`                                                  | MCTP Network ID                                 |
| `path` | `s`：string  | `/au/com/codeconstruct/mctp1/networks/1/endpoints/9` | 端點的 D-Bus 路徑                               |
| `new`  | `b`：boolean | `true`                                               | `true` 表示此次新分配；`false` 表示沿用既有端點 |

本例的分配流程依序使用以下 MCTP Control 命令：

| MCTP Command             | Command Code | 用途                          |
| ------------------------ | ------------ | ----------------------------- |
| Get Endpoint ID          | `0x02`       | 查詢 sensor 目前的 EID        |
| Set Endpoint ID          | `0x01`       | 指定 sensor 的 EID            |
| Get Message Type Support | `0x05`       | 確認是否支援 PLDM (`0x01`)    |
| Get Endpoint UUID        | `0x03`       | 取得 UUID，用於辨識同一個裝置 |

MCTP Packet Header Reference:

- [DSP0237 v1.2.0 Table 1 – Packet header field descriptions](https://www.dmtf.org/sites/default/files/standards/documents/DSP0237_1.2.0.pdf#page=12)

### 2.1: Get Endpoint ID

#### Tx：BMC -> Sensor（Request）

Reference:

- [DSP0236 v1.3.3 12.5 Get Endpoint ID](https://www.dmtf.org/sites/default/files/standards/documents/DSP0236_1.3.3.pdf#page=72)

```text
3A 0F 08 21 01 00 08 C8 00 80 02 56
```

| Offset | Byte | 欄位                      | 意義                                                                           | 備註                                    |
| ------ | ---- | ------------------------- | ------------------------------------------------------------------------------ | --------------------------------------- |
| 0      | `3A` | Destination Slave Address | sensor的 address (7-bit) = 0x1D；0x3A = (0x1D << 1) + 0。                      | 最後一位 0 表示 Write。                 |
| 1      | `0F` | SMBus Command Code        | 固定的 MCTP over SMBus command code。                                          |                                         |
| 2      | `08` | Byte Count                | 後面有 8 bytes 資料：offset 3～10，不包含 PEC。                                |                                         |
| 3      | `21` | Source Slave Address      | BMC 的 7-bit I²C address = 0x10；0x21 = (0x10 << 1) + 1。                      | 此欄 bit 0 固定為 1，不是 Read 的意思。 |
| 4      | `01` | MCTP Header Version       | [7:4] reserved = 0；[3:0] header version = 1。                                 |                                         |
| 5      | `00` | Destination EID           | Null Destination EID = 0x00。                                                  | 不代表sensor目前的 EID 必定為 0。       |
| 6      | `08` | Source EID                | BMC 的 MCTP EID = 0x08。                                                       | 與 I²C address 0x10 是不同欄位。        |
| 7      | `C8` | MCTP Flags / Tag          | [7] SOM=1、[6] EOM=1：此訊息僅含一個封包；[5:4] Seq=0、[3] TO=1、[2:0] Tag=0。 | BMC 是此 Tag 的擁有者。                 |
| 8      | `00` | IC / Message Type         | [7] IC=0：沒有訊息層完整性檢查；[6:0] Type=0：MCTP Control。                   | SMBus PEC 仍然存在。                    |
| 9      | `80` | MCTP Control Header       | [7] Rq=1：Request；[6] D=0：需要回應；[5] reserved = 0；[4:0] Instance ID=0。  |                                         |
| 10     | `02` | MCTP Control Command      | Get Endpoint ID 命令，無額外請求資料。                                         |                                         |
| 11     | `56` | SMBus PEC                 | 對 offset 0～10 計算 CRC-8，結果為 `0x56`。                                    |                                         |

Note:
BMC 的 Source Slave Address 定義在 dts (ex: aspeed-ast2600-evb.dts), 將 BMC 的 I²C slave address設為 `0x10`:

```dts
// arch/arm/boot/dts/aspeed/aspeed-ast2600-evb.dts
&i2c4 {
	status = "okay";
	multi-master;
	mctp-controller;

	mctp@10 {
		compatible = "mctp-i2c-controller";
		reg = <(0x10 | I2C_OWN_SLAVE_ADDRESS)>;
	};
};
```

在 BMC 執行 `i2cdetect -y 4`，可看到 `0x10` 顯示為 `UU`，表示已經上了 mctp driver；sensor則位於 `0x1D`。

```bash
root@evb-ast2600:~# i2cdetect -y 4
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:                         -- -- -- -- -- -- -- --
10: UU -- -- -- -- -- -- -- -- -- -- -- -- 1d -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

**PEC 計算方式**

MCTP over SMBus 的 PEC 採用 CRC-8，生成多項式為 `C(x) = x⁸ + x² + x + 1`。

Reference:

- [DSP0237 v1.2.0 Table 1 – Packet header field descriptions, Byte: N](https://www.dmtf.org/sites/default/files/standards/documents/DSP0237_1.2.0.pdf#page=13)
- [SMBus v3.1 Section 6.4.1.3](https://smbus.org/specs/SMBus_3_1_20180319.pdf#page=37)

```text
Polynomial:
   x8 x7 x6 x5 x4 x3 x2 x1 x0
    1  0  0  0  0  0  1  1  1

Binary = 1 0000 0111
Hex    = 0x107
```

完整多項式為 `0x107`。8-bit CRC 實作省略最高次項 `x⁸`，因此使用 `0x07`，初值為 `0x00`。計算範圍涵蓋目的地 address 至 PEC 前一個 byte。

#### Rx：Sensor -> BMC（Response）

Reference:

- [DSP0236 v1.3.3 12.5 Get Endpoint ID](https://www.dmtf.org/sites/default/files/standards/documents/DSP0236_1.3.3.pdf#page=72)
- [DSP0237 v1.2.0 Table 4 – Medium-specific information](https://www.dmtf.org/sites/default/files/standards/documents/DSP0237_1.2.0.pdf#page=15)

若sensor尚未獲分配 EID，`Get Endpoint ID` 會回傳 `Completion Code=0x00`（成功）、`Endpoint ID=0x00`（尚未分配）。以下回覆沿用前述address、Instance ID=0 與 Tag=0。

```text
20 0f 0c 3b 01 08 00 c0 00 00 02 00 00 00 00 02
```

| Offset | Byte | 欄位                        | 意義                                                                              | 備註                                    |
| ------ | ---- | --------------------------- | --------------------------------------------------------------------------------- | --------------------------------------- |
| 0      | `20` | Destination Slave Address   | BMC 的 7-bit I²C address = 0x10；0x20 = (0x10 << 1) + 0。                         | 最後一位 0 表示 Write。                 |
| 1      | `0F` | SMBus Command Code          | 固定的 MCTP over SMBus command code。                                             |                                         |
| 2      | `0C` | Byte Count                  | 後面有 12 bytes 資料：offset 3～14，不包含 PEC。                                  |                                         |
| 3      | `3B` | Source Slave Address        | sensor的 7-bit I²C address = 0x1D；0x3B = (0x1D << 1) + 1。                       | 此欄 bit 0 固定為 1，不是 Read 的意思。 |
| 4      | `01` | MCTP Header Version         | [7:4] reserved = 0；[3:0] header version = 1。                                    |                                         |
| 5      | `08` | Destination EID             | BMC 的 MCTP EID = 0x08。                                                          |                                         |
| 6      | `00` | Source EID                  | sensor使用 Null Source EID = 0x00。                                               | 表示來源使用實體address定址。           |
| 7      | `C0` | MCTP Flags / Tag            | [7] SOM=1、[6] EOM=1：此訊息僅含一個封包；[5:4] Seq=0、[3] TO=0、[2:0] Tag=0。    | 回覆沿用請求的 Tag，並將 TO 清為 0。    |
| 8      | `00` | IC / Message Type           | [7] IC=0：沒有訊息層完整性檢查；[6:0] Type=0：MCTP Control。                      | SMBus PEC 仍然存在。                    |
| 9      | `00` | MCTP Control Header         | [7] Rq=0：Response；[6] D=0；[5] reserved = 0；[4:0] Instance ID=0。              |                                         |
| 10     | `02` | MCTP Control Command        | Get Endpoint ID 命令。                                                            |                                         |
| 11     | `00` | Completion Code             | SUCCESS，命令執行成功。                                                           |                                         |
| 12     | `00` | Endpoint ID                 | sensor目前的 Endpoint ID = 0x00，表示尚未分配 EID。                               | 此欄是 Get Endpoint ID 回傳的查詢結果。 |
| 13     | `00` | Endpoint Type / EID Type    | [5:4] = 00b：simple endpoint；[1:0] = 00b：dynamic EID；其餘 reserved bits 為 0。 |                                         |
| 14     | `00` | Medium-Specific Information | Medium-Specific Information = 0x00。                                              |                                         |
| 15     | `02` | SMBus PEC                   | 對 offset 0～14 計算 CRC-8，結果為 `0x02`。                                       |                                         |

### 2.2: Set Endpoint ID

`mctpd` 得知sensor尚未獲分配 EID 後，會選取可用 EID，再送出 `Set Endpoint ID`（`0x01`）。

本例的 `/etc/mctpd.conf` 將動態範圍設為 `[8, 254]`。BMC 已使用 EID=8，而 EID=9 可用，因此分配到 9。此值取決於當時的分配狀態。

設定檔見 [mctpd.conf](meta-ted/recipes-support/mctp/mctp/conf/mctpd.conf)；EID 分配實作位於 `meta-ted/recipes-support/mctp/mctp/src/mctpd.c:2322`。

#### Tx：BMC -> Sensor（Request）

Reference:

- [DSP0236 v1.3.3 Table 14](https://www.dmtf.org/sites/default/files/standards/documents/DSP0236_1.3.3.pdf#page=70)

```text
3A 0F 0A 21 01 00 08 C8 00 81 01 00 09 D8
```

| Offset | Byte | 欄位                      | 意義                                                                           | 備註                                    |
| ------ | ---- | ------------------------- | ------------------------------------------------------------------------------ | --------------------------------------- |
| 0      | `3A` | Destination Slave Address | sensor的 7-bit I²C address = 0x1D；0x3A = (0x1D << 1) + 0。                    | 最後一位 0 表示 Write。                 |
| 1      | `0F` | SMBus Command Code        | 固定的 MCTP over SMBus command code。                                          |                                         |
| 2      | `0A` | Byte Count                | 後面有 10 bytes 資料：offset 3～12，不包含 PEC。                               |                                         |
| 3      | `21` | Source Slave Address      | BMC 的 7-bit I²C address = 0x10；0x21 = (0x10 << 1) + 1。                      | 此欄 bit 0 固定為 1，不是 Read 的意思。 |
| 4      | `01` | MCTP Header Version       | [7:4] reserved = 0；[3:0] header version = 1。                                 |                                         |
| 5      | `00` | Destination EID           | Null Destination EID = 0x00，僅依實體 I²C address 投遞。                       |                                         |
| 6      | `08` | Source EID                | BMC 的 MCTP EID = 0x08。                                                       | 與 I²C address 0x10 是不同欄位。        |
| 7      | `C8` | MCTP Flags / Tag          | [7] SOM=1、[6] EOM=1：此訊息僅含一個封包；[5:4] Seq=0、[3] TO=1、[2:0] Tag=0。 | BMC 是此 Tag 的擁有者。                 |
| 8      | `00` | IC / Message Type         | [7] IC=0：沒有訊息層完整性檢查；[6:0] Type=0：MCTP Control。                   | SMBus PEC 仍然存在。                    |
| 9      | `81` | MCTP Control Header       | [7] Rq=1：Request；[6] D=0：需要回應；[5] reserved = 0；[4:0] Instance ID=1。  |                                         |
| 10     | `01` | MCTP Control Command      | Set Endpoint ID 命令。                                                         | 後面有 2 bytes 請求資料。               |
| 11     | `00` | Operation                 | [7:2] reserved = 0；[1:0] = 00b：Set EID。                                     | 提交一個 EID，要求分配給sensor。        |
| 12     | `09` | Endpoint ID               | 要分配給sensor的 MCTP EID = 0x09。                                             | 不會改變sensor的 I²C address。          |
| 13     | `D8` | SMBus PEC                 | 對 offset 0～12 計算 CRC-8，結果為 `0xD8`。                                    |                                         |

#### Rx：Sensor -> BMC（Response）

sensor接受分配、將 EID 設為 9 後，回覆如下：

```text
20 0F 0C 3B 01 08 09 C0 00 01 01 00 00 09 00 88
```

| Offset | Byte | 欄位                               | 意義                                                                                | 備註                                    |
| ------ | ---- | ---------------------------------- | ----------------------------------------------------------------------------------- | --------------------------------------- |
| 0      | `20` | Destination Slave Address          | BMC 的 7-bit I²C address = 0x10；0x20 = (0x10 << 1) + 0。                           | 最後一位 0 表示 Write。                 |
| 1      | `0F` | SMBus Command Code                 | 固定的 MCTP over SMBus command code。                                               |                                         |
| 2      | `0C` | Byte Count                         | 後面有 12 bytes 資料：offset 3～14，不包含 PEC。                                    |                                         |
| 3      | `3B` | Source Slave Address               | sensor的 7-bit I²C address = 0x1D；0x3B = (0x1D << 1) + 1。                         | 此欄 bit 0 固定為 1，不是 Read 的意思。 |
| 4      | `01` | MCTP Header Version                | [7:4] reserved = 0；[3:0] header version = 1。                                      |                                         |
| 5      | `08` | Destination EID                    | BMC 的 MCTP EID = 0x08。                                                            | 對應請求的 Source EID。                 |
| 6      | `09` | Source EID                         | sensor的 MCTP EID = 0x09。                                                          | 此範例中，sensor已接受首次 EID 分配。   |
| 7      | `C0` | MCTP Flags / Tag                   | [7] SOM=1、[6] EOM=1：此訊息僅含一個封包；[5:4] Seq=0、[3] TO=0、[2:0] Tag=0。      | 回覆沿用請求的 Tag，並將 TO 清為 0。    |
| 8      | `00` | IC / Message Type                  | [7] IC=0：沒有訊息層完整性檢查；[6:0] Type=0：MCTP Control。                        | SMBus PEC 仍然存在。                    |
| 9      | `01` | MCTP Control Header                | [7] Rq=0：Response；[6] D=0；[5] reserved = 0；[4:0] Instance ID=1。                | 對應請求的 Instance ID。                |
| 10     | `01` | MCTP Control Command               | Set Endpoint ID 命令。                                                              |                                         |
| 11     | `00` | Completion Code                    | SUCCESS，命令處理成功。                                                             | 是否接受 EID 分配，仍需查看 offset 12。 |
| 12     | `00` | EID Assignment / Allocation Status | [5:4] = 00b：接受 EID 分配；[1:0] = 00b：不使用 EID pool；其餘 reserved bits 為 0。 |                                         |
| 13     | `09` | EID Setting                        | sensor接受的 EID = 0x09。                                                           | 與請求指定的 EID 相同。                 |
| 14     | `00` | EID Pool Size                      | EID pool 大小為 0，沒有動態 EID pool。                                              |                                         |
| 15     | `88` | SMBus PEC                          | 對 offset 0～14 計算 CRC-8，結果為 `0x88`。                                         |                                         |

### 2.3: Get Message Type Support

EID 分配完成後，`mctpd` 使用 `Get Message Type Support`（`0x05`）確認 sensor 支援的訊息類型。

Reference:

- [DSP0236 v1.3.3 Table 19](https://www.dmtf.org/sites/default/files/standards/documents/DSP0236_1.3.3.pdf#page=77)

#### Tx：BMC -> Sensor（Request）

```text
3A 0F 08 21 01 09 08 C8 00 82 05 0F
```

| Offset | Byte | 欄位                      | 意義                                                                           | 備註                                    |
| ------ | ---- | ------------------------- | ------------------------------------------------------------------------------ | --------------------------------------- |
| 0      | `3A` | Destination Slave Address | sensor的 7-bit I²C address = 0x1D；0x3A = (0x1D << 1) + 0。                    | 最後一位 0 表示 Write。                 |
| 1      | `0F` | SMBus Command Code        | 固定的 MCTP over SMBus command code。                                          |                                         |
| 2      | `08` | Byte Count                | 後面有 8 bytes 資料：offset 3～10，不包含 PEC。                                |                                         |
| 3      | `21` | Source Slave Address      | BMC 的 7-bit I²C address = 0x10；0x21 = (0x10 << 1) + 1。                      | 此欄 bit 0 固定為 1，不是 Read 的意思。 |
| 4      | `01` | MCTP Header Version       | [7:4] reserved = 0；[3:0] header version = 1。                                 |                                         |
| 5      | `09` | Destination EID           | sensor的 MCTP EID = 0x09。                                                     | 使用先前分配成功的 EID。                |
| 6      | `08` | Source EID                | BMC 的 MCTP EID = 0x08。                                                       | 與 I²C address 0x10 是不同欄位。        |
| 7      | `C8` | MCTP Flags / Tag          | [7] SOM=1、[6] EOM=1：此訊息僅含一個封包；[5:4] Seq=0、[3] TO=1、[2:0] Tag=0。 | BMC 是此 Tag 的擁有者。                 |
| 8      | `00` | IC / Message Type         | [7] IC=0：沒有訊息層完整性檢查；[6:0] Type=0：MCTP Control。                   | SMBus PEC 仍然存在。                    |
| 9      | `82` | MCTP Control Header       | [7] Rq=1：Request；[6] D=0：需要回應；[5] reserved = 0；[4:0] Instance ID=2。  |                                         |
| 10     | `05` | MCTP Control Command      | Get Message Type Support 命令，查詢sensor支援的訊息類型。                      | 無額外請求資料。                        |
| 11     | `0F` | SMBus PEC                 | 對 offset 0～10 計算 CRC-8，結果為 `0x0F`。                                    |                                         |

#### Rx：Sensor -> BMC（Response）

本例回覆支援 MCTP Control（`0x00`）與 PLDM（`0x01`）。

Reference:

- [DSP0239 v1.12.0 Table 1 – MCTP Message Types](https://www.dmtf.org/sites/default/files/standards/documents/DSP0239_1.12.0.pdf#page=13)

```text
20 0F 0C 3B 01 08 09 C0 00 02 05 00 02 00 01 10
```

| Offset | Byte | 欄位                      | 意義                                                                           | 備註                                             |
| ------ | ---- | ------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------ |
| 0      | `20` | Destination Slave Address | BMC 的 7-bit I²C address = 0x10；0x20 = (0x10 << 1) + 0。                      | 最後一位 0 表示 Write。                          |
| 1      | `0F` | SMBus Command Code        | 固定的 MCTP over SMBus command code。                                          |                                                  |
| 2      | `0C` | Byte Count                | 後面有 12 bytes 資料：offset 3～14，不包含 PEC。                               |                                                  |
| 3      | `3B` | Source Slave Address      | sensor的 7-bit I²C address = 0x1D；0x3B = (0x1D << 1) + 1。                    | 此欄 bit 0 固定為 1，不是 Read 的意思。          |
| 4      | `01` | MCTP Header Version       | [7:4] reserved = 0；[3:0] header version = 1。                                 |                                                  |
| 5      | `08` | Destination EID           | BMC 的 MCTP EID = 0x08。                                                       | 對應請求的 Source EID。                          |
| 6      | `09` | Source EID                | sensor的 MCTP EID = 0x09。                                                     |                                                  |
| 7      | `C0` | MCTP Flags / Tag          | [7] SOM=1、[6] EOM=1：此訊息僅含一個封包；[5:4] Seq=0、[3] TO=0、[2:0] Tag=0。 | 回覆沿用請求的 Tag，並將 TO 清為 0。             |
| 8      | `00` | IC / Message Type         | [7] IC=0：沒有訊息層完整性檢查；[6:0] Type=0：MCTP Control。                   | SMBus PEC 仍然存在。                             |
| 9      | `02` | MCTP Control Header       | [7] Rq=0：Response；[6] D=0；[5] reserved = 0；[4:0] Instance ID=2。           | 對應請求的 Instance ID。                         |
| 10     | `05` | MCTP Control Command      | Get Message Type Support 命令。                                                |                                                  |
| 11     | `00` | Completion Code           | SUCCESS，命令執行成功。                                                        |                                                  |
| 12     | `02` | Message Type Count        | sensor支援的訊息類型數量為 2。                                                 | 後面有 2 個 Message Type，各占 1 byte。          |
| 13     | `00` | Supported Message Type 1  | 支援 0x00：MCTP Control。                                                      |                                                  |
| 14     | `01` | Supported Message Type 2  | 支援 0x01：PLDM。                                                              | 此欄宣告支援 PLDM；本回覆本身仍是 MCTP Control。 |
| 15     | `10` | SMBus PEC                 | 對 offset 0～14 計算 CRC-8，結果為 `0x10`。                                    |                                                  |

### 2.4: Get Endpoint UUID

Reference:

- [DSP0236 v1.3.3 Table 16](https://www.dmtf.org/sites/default/files/standards/documents/DSP0236_1.3.3.pdf#page=73)

#### Tx：BMC -> Sensor（Request）

```text
3A 0F 08 21 01 09 08 C8 00 83 03 08
```

| Offset | Byte | 欄位                      | 意義                                                                           | 備註                                    |
| ------ | ---- | ------------------------- | ------------------------------------------------------------------------------ | --------------------------------------- |
| 0      | `3A` | Destination Slave Address | sensor的 7-bit I²C address = 0x1D；0x3A = (0x1D << 1) + 0。                    | 最後一位 0 表示 Write。                 |
| 1      | `0F` | SMBus Command Code        | 固定的 MCTP over SMBus command code。                                          |                                         |
| 2      | `08` | Byte Count                | 後面有 8 bytes 資料：offset 3～10，不包含 PEC。                                |                                         |
| 3      | `21` | Source Slave Address      | BMC 的 7-bit I²C address = 0x10；0x21 = (0x10 << 1) + 1。                      | 此欄 bit 0 固定為 1，不是 Read 的意思。 |
| 4      | `01` | MCTP Header Version       | [7:4] reserved = 0；[3:0] header version = 1。                                 |                                         |
| 5      | `09` | Destination EID           | sensor的 MCTP EID = 0x09。                                                     |                                         |
| 6      | `08` | Source EID                | BMC 的 MCTP EID = 0x08。                                                       | 與 I²C address 0x10 是不同欄位。        |
| 7      | `C8` | MCTP Flags / Tag          | [7] SOM=1、[6] EOM=1：此訊息僅含一個封包；[5:4] Seq=0、[3] TO=1、[2:0] Tag=0。 | BMC 是此 Tag 的擁有者。                 |
| 8      | `00` | IC / Message Type         | [7] IC=0：沒有訊息層完整性檢查；[6:0] Type=0：MCTP Control。                   | SMBus PEC 仍然存在。                    |
| 9      | `83` | MCTP Control Header       | [7] Rq=1：Request；[6] D=0：需要回應；[5] reserved = 0；[4:0] Instance ID=3。  |                                         |
| 10     | `03` | MCTP Control Command      | Get Endpoint UUID 命令，查詢sensor的 Endpoint UUID。                           | 無額外請求資料。                        |
| 11     | `08` | SMBus PEC                 | 對 offset 0～10 計算 CRC-8，結果為 `0x08`。                                    |                                         |

#### Rx：Sensor -> BMC（Response）

本例 UUID 設為 `8af8149a-76ee-4aa1-b042-19a609ff1d00`，對應 `qemu` 的設定。

```text
20 0F 19 3B 01 08 09 C0 00 03 03 00 8A F8 14 9A 76 EE 4A A1 B0 42 19 A6 09 FF 1D 00 1E
```

| Offset | Byte | 欄位                      | 意義                                                                           | 備註                                    |
| ------ | ---- | ------------------------- | ------------------------------------------------------------------------------ | --------------------------------------- |
| 0      | `20` | Destination Slave Address | BMC 的 7-bit I²C address = 0x10；0x20 = (0x10 << 1) + 0。                      | 最後一位 0 表示 Write。                 |
| 1      | `0F` | SMBus Command Code        | 固定的 MCTP over SMBus command code。                                          |                                         |
| 2      | `19` | Byte Count                | 後面有 25 bytes 資料：offset 3～27，不包含 PEC。                               | 0x19 = 十進位 25。                      |
| 3      | `3B` | Source Slave Address      | sensor的 7-bit I²C address = 0x1D；0x3B = (0x1D << 1) + 1。                    | 此欄 bit 0 固定為 1，不是 Read 的意思。 |
| 4      | `01` | MCTP Header Version       | [7:4] reserved = 0；[3:0] header version = 1。                                 |                                         |
| 5      | `08` | Destination EID           | BMC 的 MCTP EID = 0x08。                                                       | 對應請求的 Source EID。                 |
| 6      | `09` | Source EID                | sensor的 MCTP EID = 0x09。                                                     |                                         |
| 7      | `C0` | MCTP Flags / Tag          | [7] SOM=1、[6] EOM=1：此訊息僅含一個封包；[5:4] Seq=0、[3] TO=0、[2:0] Tag=0。 | 回覆沿用請求的 Tag，並將 TO 清為 0。    |
| 8      | `00` | IC / Message Type         | [7] IC=0：沒有訊息層完整性檢查；[6:0] Type=0：MCTP Control。                   | SMBus PEC 仍然存在。                    |
| 9      | `03` | MCTP Control Header       | [7] Rq=0：Response；[6] D=0；[5] reserved = 0；[4:0] Instance ID=3。           | 對應請求的 Instance ID。                |
| 10     | `03` | MCTP Control Command      | Get Endpoint UUID 命令。                                                       |                                         |
| 11     | `00` | Completion Code           | SUCCESS，命令執行成功。                                                        |                                         |
| 12     | `8A` | Endpoint UUID             | UUID 的第 1 個 byte。                                                          | UUID 共 16 bytes                        |
| 13     | `F8` | Endpoint UUID             | UUID 的第 2 個 byte。                                                          |                                         |
| 14     | `14` | Endpoint UUID             | UUID 的第 3 個 byte。                                                          |                                         |
| 15     | `9A` | Endpoint UUID             | UUID 的第 4 個 byte。                                                          |                                         |
| 16     | `76` | Endpoint UUID             | UUID 的第 5 個 byte。                                                          |                                         |
| 17     | `EE` | Endpoint UUID             | UUID 的第 6 個 byte。                                                          |                                         |
| 18     | `4A` | Endpoint UUID             | UUID 的第 7 個 byte。                                                          |                                         |
| 19     | `A1` | Endpoint UUID             | UUID 的第 8 個 byte。                                                          |                                         |
| 20     | `B0` | Endpoint UUID             | UUID 的第 9 個 byte。                                                          |                                         |
| 21     | `42` | Endpoint UUID             | UUID 的第 10 個 byte。                                                         |                                         |
| 22     | `19` | Endpoint UUID             | UUID 的第 11 個 byte。                                                         |                                         |
| 23     | `A6` | Endpoint UUID             | UUID 的第 12 個 byte。                                                         |                                         |
| 24     | `09` | Endpoint UUID             | UUID 的第 13 個 byte。                                                         |                                         |
| 25     | `FF` | Endpoint UUID             | UUID 的第 14 個 byte。                                                         |                                         |
| 26     | `1D` | Endpoint UUID             | UUID 的第 15 個 byte。                                                         |                                         |
| 27     | `00` | Endpoint UUID             | UUID 的第 16 個 byte。                                                         |                                         |
| 28     | `1E` | SMBus PEC                 | 對 offset 0～27 計算 CRC-8，結果為 `0x1E`。                                    |                                         |

完成查詢後，`mctpd` 以 service name: `au.com.codeconstruct.MCTP1`，在 `/au/com/codeconstruct/mctp1/networks/1/endpoints/9` 發佈 EID、UUID 與支援的訊息類型，送出 `InterfacesAdded` 訊號，再回覆 mctp reactor 的`AssignEndpoint`。

MCTPReactor 收到回覆後，會在自己的服務 `xyz.openbmc_project.MCTPReactor` 下，於相同物件路徑提供 `xyz.openbmc_project.Association.Definitions`。其中的 `configured_by` association 指向原始 EM 設定。

以下輸出分別顯示 MCTPReactor 的 association，以及 `mctpd` 管理的端點資訊：

- MCTP Reactor

```bash
root@evb-ast2600:~# busctl tree xyz.openbmc_project.MCTPReactor
`- /au
  `- /au/com
    `- /au/com/codeconstruct
      `- /au/com/codeconstruct/mctp1
        `- /au/com/codeconstruct/mctp1/networks
          `- /au/com/codeconstruct/mctp1/networks/1
            `- /au/com/codeconstruct/mctp1/networks/1/endpoints
              `- /au/com/codeconstruct/mctp1/networks/1/endpoints/9

root@evb-ast2600:~# busctl introspect xyz.openbmc_project.MCTPReactor /au/com/codeconstruct/mctp1/networks/1/endpoints/9
NAME                                        TYPE      SIGNATURE RESULT/VALUE                             FLAGS
org.freedesktop.DBus.Introspectable         interface -         -                                        -
.Introspect                                 method    -         s                                        -
org.freedesktop.DBus.Peer                   interface -         -                                        -
.GetMachineId                               method    -         s                                        -
.Ping                                       method    -         -                                        -
org.freedesktop.DBus.Properties             interface -         -                                        -
.Get                                        method    ss        v                                        -
.GetAll                                     method    s         a{sv}                                    -
.Set                                        method    ssv       -                                        -
.PropertiesChanged                          signal    sa{sv}as  -                                        -
xyz.openbmc_project.Association.Definitions interface -         -                                        -
.Associations                               property  a(sss)    1 "configured_by" "configures" "/xyz/... emits-change

root@evb-ast2600:~# busctl get-property xyz.openbmc_project.MCTPReactor /au/com/codeconstruct/mctp1/networks/1/endpoints/9 xyz.openbmc_project.Association.Definitions Associations
a(sss) 1 "configured_by" "configures" "/xyz/openbmc_project/inventory/system/board/Ted_Board/MCTP_Temperature_Sensor"

```

- mctpd (au.com.codeconstruct.MCTP1)

```bash
root@evb-ast2600:~# busctl tree au.com.codeconstruct.MCTP1
`- /au
  `- /au/com
    `- /au/com/codeconstruct
      `- /au/com/codeconstruct/mctp1
        |- /au/com/codeconstruct/mctp1/interfaces
        | |- /au/com/codeconstruct/mctp1/interfaces/lo
        | `- /au/com/codeconstruct/mctp1/interfaces/mctpi2c4
        `- /au/com/codeconstruct/mctp1/networks
          `- /au/com/codeconstruct/mctp1/networks/1
            `- /au/com/codeconstruct/mctp1/networks/1/endpoints
              |- /au/com/codeconstruct/mctp1/networks/1/endpoints/8
              `- /au/com/codeconstruct/mctp1/networks/1/endpoints/9

root@evb-ast2600:~# busctl introspect au.com.codeconstruct.MCTP1 /au/com/codeconstruct/mctp1/interfaces/mctpi2c4
NAME                                 TYPE      SIGNATURE RESULT/VALUE FLAGS
au.com.codeconstruct.MCTP.BusOwner1  interface -         -            -
.AssignBridgeStatic                  method    ayyyy     yyisb        -
.AssignEndpoint                      method    ay        yisb         -
.AssignEndpointStatic                method    ayy       yisb         -
.LearnEndpoint                       method    ay        yisb         -
.SetupEndpoint                       method    ay        yisb         -
au.com.codeconstruct.MCTP.Interface1 interface -         -            -
.NetworkId                           property  u         1            emits-change
.Role                                property  s         "BusOwner"   emits-change writable
org.freedesktop.DBus.Introspectable  interface -         -            -
.Introspect                          method    -         s            -
org.freedesktop.DBus.Peer            interface -         -            -
.GetMachineId                        method    -         s            -
.Ping                                method    -         -            -
org.freedesktop.DBus.Properties      interface -         -            -
.Get                                 method    ss        v            -
.GetAll                              method    s         a{sv}        -
.Set                                 method    ssv       -            -
.PropertiesChanged                   signal    sa{sv}as  -            -

# endpoint 8: BMC
root@evb-ast2600:~# busctl introspect au.com.codeconstruct.MCTP1 /au/com/codeconstruct/mctp1/networks/1/endpoints/8
NAME                                TYPE      SIGNATURE RESULT/VALUE                           FLAGS
au.com.codeconstruct.MCTP.Endpoint1 interface -         -                                      -
.Recover                            method    -         -                                      -
.Remove                             method    -         -                                      -
.SetMTU                             method    u         -                                      -
.Connectivity                       property  s         "Available"                            emits-change
org.freedesktop.DBus.Introspectable interface -         -                                      -
.Introspect                         method    -         s                                      -
org.freedesktop.DBus.Peer           interface -         -                                      -
.GetMachineId                       method    -         s                                      -
.Ping                               method    -         -                                      -
org.freedesktop.DBus.Properties     interface -         -                                      -
.Get                                method    ss        v                                      -
.GetAll                             method    s         a{sv}                                  -
.Set                                method    ssv       -                                      -
.PropertiesChanged                  signal    sa{sv}as  -                                      -
xyz.openbmc_project.Common.UUID     interface -         -                                      -
.UUID                               property  s         "75c4d3cd-e0ca-4210-8a80-baaa4daba2ec" const
xyz.openbmc_project.MCTP.Endpoint   interface -         -                                      -
.EID                                property  y         8                                      const
.NetworkId                          property  u         1                                      const
.SupportedMessageTypes              property  ay        1 0                                    const
.VendorDefinedMessageTypes          property  a(yvq)    0                                      const

# endpoint 9: sensor
root@evb-ast2600:~# busctl introspect au.com.codeconstruct.MCTP1 /au/com/codeconstruct/mctp1/networks/1/endpoints/9
NAME                                TYPE      SIGNATURE RESULT/VALUE                           FLAGS
au.com.codeconstruct.MCTP.Endpoint1 interface -         -                                      -
.Recover                            method    -         -                                      -
.Remove                             method    -         -                                      -
.SetMTU                             method    u         -                                      -
.Connectivity                       property  s         "Available"                            emits-change
org.freedesktop.DBus.Introspectable interface -         -                                      -
.Introspect                         method    -         s                                      -
org.freedesktop.DBus.Peer           interface -         -                                      -
.GetMachineId                       method    -         s                                      -
.Ping                               method    -         -                                      -
org.freedesktop.DBus.Properties     interface -         -                                      -
.Get                                method    ss        v                                      -
.GetAll                             method    s         a{sv}                                  -
.Set                                method    ssv       -                                      -
.PropertiesChanged                  signal    sa{sv}as  -                                      -
xyz.openbmc_project.Common.UUID     interface -         -                                      -
.UUID                               property  s         "8af8149a-76ee-4aa1-b042-19a609ff1d00" const
xyz.openbmc_project.MCTP.Endpoint   interface -         -                                      -
.EID                                property  y         9                                      const
.NetworkId                          property  u         1                                      const
.SupportedMessageTypes              property  ay        2 0 1                                  const
.VendorDefinedMessageTypes          property  a(yvq)    0                                      const
```

## 3. PLDM

`pldmd` 收到 `mctpd` 的 `InterfacesAdded` 訊號後，開始探索端點。若端點在 `pldmd` 啟動前已存在，則透過 ObjectMapper 的 `GetSubTree` 取得。

探索時，`searchConfigurationFor()` 會沿著 `configured_by` association 找到 EM 設定；`initMctpTerminus()` 再以設定中的 `Name` 作為預設 terminus 名稱，本例為 `MCTP Temperature Sensor`。後續讀取 PDR 後，如果存在 `Entity Auxiliary Names PDR` 與 `Sensor Auxiliary Names PDR`, 會使用這兩個 PDR 中的名稱組合成 sensor name。
| 名稱部分 | 來源 PDR | PDR Type |
|---|---|---|
| QEMU_MCTP_1d | Entity Auxiliary Names PDR | 0x10 |
| Temperature | Sensor Auxiliary Names PDR | 0x06 |

pldmd 解析後，在 terminus.cpp:813 (meta-ted/recipes-phosphor/pldm/pldm/platform-mc/terminus.cpp:813) 用這行組合名稱：

```cpp
// terminusName: Entity Auxiliary Names PDR
// name: Sensor Auxiliary Names PDR
sensorName = std::format("{}_{}", terminusName, name);
```

```text
mctpd InterfacesAdded（或啟動時呼叫 GetSubTree）
 -> GetTID -> GetPLDMTypes
 -> 對 Base、Platform 都發出 GetPLDMVersion / GetPLDMCommands
 -> GetPDRRepositoryInfo -> GetPDR（4 筆 PDR）
 -> 解析 PDR，建立 PLDM inventory / sensor D-Bus 物件
 -> 定期 GetSensorReading，更新 Sensor.Value
```

PLDM 封包經由 `pldmd -> libpldm AF_MCTP socket -> Linux MCTP routing -> MCTP over I²C 驅動程式 -> sensor` 傳送。`mctpd` 負責端點管理；`pldmd` 直接透過 Linux MCTP socket 與裝置通訊。

為方便測試，此 QEMU sensor僅實作以下命令：

| PLDM Command         | PLDM Type | Command Code | 用途                                      |
| -------------------- | --------- | ------------ | ----------------------------------------- |
| GetTID               | `0x00`    | `0x02`       | 查詢sensor的 PLDM Terminus ID（TID）      |
| SetTID（必要時）     | `0x00`    | `0x01`       | 分配sensor的 TID                          |
| GetPLDMTypes         | `0x00`    | `0x04`       | 查詢支援的 PLDM Type                      |
| GetPLDMVersion       | `0x00`    | `0x03`       | 查詢指定 PLDM Type 支援的版本             |
| GetPLDMCommands      | `0x00`    | `0x05`       | 查詢指定 Type 與版本支援的命令            |
| GetPDRRepositoryInfo | `0x02`    | `0x50`       | 查詢 PDR repository 的狀態、記錄數與容量  |
| GetPDR               | `0x02`    | `0x51`       | 取得 Sensor ID、單位、資料格式等 PDR 資訊 |
| GetSensorReading     | `0x02`    | `0x11`       | 讀取sensor的目前讀值與狀態                |

PLDM Type 為 `0x00` 的命令，屬於 Base Type；Type 為 `0x02` 的命令，屬於 Platform Type。

Reference:

- [Base Type: DSP0240 v1.2.1](https://www.dmtf.org/sites/default/files/standards/documents/DSP0240_1.2.1.pdf)
- [Platform Type: DSP0248 v1.3.0](https://www.dmtf.org/sites/default/files/standards/documents/DSP0248_1.3.0.pdf)

以下完整封包範例統一使用 **PLDM Instance ID=0、MCTP Tag=0、Seq=0、SOM=EOM=1**。實際執行時，`pldmd` 與 Linux 分別分配 Instance ID 和 Tag，PEC 也會隨之改變。此外也可以使用 `pldmtool` 的輸出保留實際值。

- **Tx**：BMC -> Sensor的請求。
- **Rx**：Sensor -> BMC 的回覆。
- 多位元組整數以 **little-endian** 傳輸；名稱字串的編碼見各 PDR 說明。

各 PLDM 封包的共用欄位如下；後續命令表格從 offset 9 開始說明。

| Offset | Byte             | 欄位                       | 意義                                                                                                               | 備註                                                                    |
| ------ | ---------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| 0      | `3A`, `20`       | Destination Slave Address  | Tx：sensor 的 7-bit I²C address = 0x1D；Rx：BMC 的 7-bit I²C address = 0x10。                                      | Address byte = (目的地 7-bit address << 1) + 0，最後一位 0 表示 Write。 |
| 1      | `0F`             | SMBus Command Code         | 固定的 MCTP over SMBus command code。                                                                              |                                                                         |
| 2      | 依封包           | Byte Count                 | 從 offset 3 到 PEC 前一個 byte 的資料長度。                                                                        | 不包含 PEC。                                                            |
| 3      | `21`, `3B`       | Source Slave Address       | Tx：0x21 = (0x10 << 1) + 1；Rx：0x3B = (0x1D << 1) + 1。                                                           | 此欄 bit 0 固定為 1，不是 Read 的意思。                                 |
| 4      | `01`             | MCTP Header Version        | [7:4] reserved = 0；[3:0] header version = 1。                                                                     |                                                                         |
| 5      | `09`, `08`       | Destination EID            | Tx：sensor的 MCTP EID = 0x09；Rx：BMC 的 MCTP EID = 0x08。                                                         |                                                                         |
| 6      | `08`, `09`       | Source EID                 | Tx：BMC 的 MCTP EID = 0x08；Rx：sensor的 MCTP EID = 0x09。                                                         |                                                                         |
| 7      | `C8`, `C0`       | MCTP Flags / Tag           | [7] SOM=1、[6] EOM=1；[5:4] Seq=0；[3] TO：Tx=1、Rx=0；[2:0] Tag=0。                                               | 此例為單一 packet；回覆沿用請求的 Tag。                                 |
| 8      | `01`             | IC / Message Type          | [7] IC=0：沒有訊息層完整性檢查；[6:0] Type=0x01：PLDM。                                                            | SMBus PEC 仍然存在。                                                    |
| 9      | `80`, `00`       | PLDM Request Header        | [7] Rq：Tx=1、Rx=0；[6] D=0；[5] reserved = 0；[4:0] Instance ID=0。                                               | 此例 Instance ID=0；response 需與 request 相同。                        |
| 10     | `00`, `02`, `05` | PLDM Header Version / Type | [7:6] header version = 0；[5:0] PLDM Type：0x00=Base、0x02=Platform Monitoring and Control、0x05=Firmware Update。 | 此列是三種可能的 Type，非 Tx/Rx 配對。                                  |
| 11     | 依命令           | PLDM Command Code          | 指定要執行的 PLDM 命令。                                                                                           | 需搭配 PLDM Type 辨識命令。                                             |
| 12 起  | 依命令           | PLDM Payload               | Tx：Request parameters（若有）；Rx：offset 12 為 Completion Code，offset 13 起為 Response parameters（若有）。     | Tx 沒有 請求參數 時，offset 12 直接是 PEC。                             |
| 最後   | 依封包           | SMBus PEC                  | 對 offset 0 到 PEC 前一個 byte 計算 CRC-8，polynomial = 0x07、初值 = 0x00。                                        |                                                                         |

### 3.1: GetTID（Base / `0x02`）

Reference:

- [DSP0240 v1.2.1 Table 9 – GetTID Request and Response Message Format](https://www.dmtf.org/sites/default/files/standards/documents/DSP0240_1.2.1.pdf#page=34)
- [DSP0248 v1.3.0 Section 16.2 – GetTID command](https://www.dmtf.org/sites/default/files/standards/documents/DSP0248_1.3.0.pdf#page=59)

**TID 簡介:**

```
TID（Terminus ID）是 PLDM 端點 (terminus) 的識別碼 (id) (與 MCTP EID 概念上類似)，讓 BMC 知道某份 PDR、sensor 或事件屬於哪個 PLDM 端點。定義見 [DSP0240 v1.2.1 9.1 PLDM Terminus](https://www.dmtf.org/sites/default/files/standards/documents/DSP0240_1.2.1.pdf#page=34)。

在 9.1.1 和 9.1.2 可以看到 TID 的資料格式。
| TID | 意義 |
| --------- | -------------- |
| 0x00 | Unassigned TID |
| 0x01 ~ 0xFE | 可分配使用 |
| 0xFF | Reserved |

一個 terminus (PLDM 端點) 可以有多個 sensor，sensor 由 Sensor ID 辨識。BMC 透過 (TID, Sensor ID) 區分不同 terminus 上的 sensor；不同 terminus 可以使用相同的 Sensor ID。

| 識別碼    | 用途                            | 範例           |
| --------- | ------------------------------- | -------------- |
| MCTP EID  | MCTP 傳輸時，封包要送到哪個端點 | EID = 8        |
| PLDM TID  | PLDM 層用來辨識、管理端點       | TID = 1        |
| Sensor ID | 辨識該端點內的某個 sensor       | Sensor ID = 10 |

例如，一張擴充卡可以有：

PLDM TID = 1，對應 MCTP EID = 8
├─ Sensor ID = 10：溫度
├─ Sensor ID = 11：電壓
└─ Sensor ID = 12：功耗

讀溫度時會：

1. 用 TID = 1 查表，取得對應的 MCTP EID。
2. 將 Sensor ID = 10 放入 Get Sensor Reading request。
3. 透過 MCTP 將 request 送往該 EID。

`Get TID` 查詢端點目前的 TID，`Set TID` 則在需要時設定它。
```

```text
Tx: 3A 0F 09 21 01 09 08 C8 01 80 00 02 CA
Rx: 20 0F 0B 3B 01 08 09 C0 01 00 00 02 00 01 7E
```

#### Tx：BMC -> Sensor（Request）

| Offset | Byte | 欄位                            | 意義                                                                          | 備註              |
| ------ | ---- | ------------------------------- | ----------------------------------------------------------------------------- | ----------------- |
| 9      | `80` | PLDM Header Flags / Instance ID | [7] Rq=1：Request；[6] D=0：需要回應；[5] reserved = 0；[4:0] Instance ID=0。 |                   |
| 10     | `00` | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x00：Base。                      |                   |
| 11     | `02` | PLDM Command Code               | GetTID 命令，查詢sensor的 PLDM Terminus ID。                                  | 無額外 請求參數。 |
| 12     | `CA` | SMBus PEC                       | 對 offset 0～11 計算 CRC-8，結果為 `0xCA`。                                   |                   |

#### Rx：Sensor -> BMC（Response）

| Offset | Byte | 欄位                            | 意義                                                                 | 備註                                  |
| ------ | ---- | ------------------------------- | -------------------------------------------------------------------- | ------------------------------------- |
| 9      | `00` | PLDM Header Flags / Instance ID | [7] Rq=0：Response；[6] D=0；[5] reserved = 0；[4:0] Instance ID=0。 | 對應請求的 Instance ID。              |
| 10     | `00` | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x00：Base。             |                                       |
| 11     | `02` | PLDM Command Code               | GetTID 命令。                                                        | 對應請求的 Command Code。             |
| 12     | `00` | Completion Code                 | SUCCESS，命令執行成功。                                              |                                       |
| 13     | `01` | Terminus ID（TID）              | sensor的 PLDM TID = 0x01。                                           | 與sensor的 MCTP EID 0x09 是不同欄位。 |
| 14     | `7E` | SMBus PEC                       | 對 offset 0～13 計算 CRC-8，結果為 `0x7E`。                          |                                       |

```bash
root@evb-ast2600:~# pldmtool base GetTID -m 9 -v
pldmtool: Tx: 80 00 02
pldmtool: Rx: 00 00 02 00 01
{
    "Response": 1
}
```

### 3.2: GetPLDMTypes（Base / `0x04`）

Reference:

- [DSP0240 v1.2.1 Table 12 – GetPLDMTypes Request and Response Message Format](https://www.dmtf.org/sites/default/files/standards/documents/DSP0240_1.2.1.pdf#page=37)

```text
Tx: 3A 0F 09 21 01 09 08 C8 01 80 00 04 D8
Rx: 20 0F 12 3B 01 08 09 C0 01 00 00 04 00 05 00 00
    00 00 00 00 00 1D
```

#### Tx：BMC -> Sensor（Request）

| Offset | Byte | 欄位                            | 意義                                                                          | 備註              |
| ------ | ---- | ------------------------------- | ----------------------------------------------------------------------------- | ----------------- |
| 9      | `80` | PLDM Header Flags / Instance ID | [7] Rq=1：Request；[6] D=0：需要回應；[5] reserved = 0；[4:0] Instance ID=0。 |                   |
| 10     | `00` | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x00：Base。                      |                   |
| 11     | `04` | PLDM Command Code               | GetPLDMTypes 命令，查詢sensor支援的 PLDM Types。                              | 無額外 請求參數。 |
| 12     | `D8` | SMBus PEC                       | 對 offset 0～11 計算 CRC-8，結果為 `0xD8`。                                   |                   |

#### Rx：Sensor -> BMC（Response）

| Offset | Byte                   | 欄位                            | 意義                                                                                                  | 備註                                              |
| ------ | ---------------------- | ------------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| 9      | `00`                   | PLDM Header Flags / Instance ID | [7] Rq=0：Response；[6] D=0；[5] reserved = 0；[4:0] Instance ID=0。                                  | 對應請求的 Instance ID。                          |
| 10     | `00`                   | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x00：Base。                                              |                                                   |
| 11     | `04`                   | PLDM Command Code               | GetPLDMTypes 命令。                                                                                   | 對應請求的 Command Code。                         |
| 12     | `00`                   | Completion Code                 | SUCCESS，命令執行成功。                                                                               |                                                   |
| 13     | `05`                   | PLDM Types Supported [0]        | 對應 Type 0x00～0x07。0x05 = 00000101b：bit 0、bit 2 為 1，表示支援 Base（0x00）與 Platform（0x02）。 | 此值是 bitmask，不是單一 PLDM Type。              |
| 14～20 | `00 00 00 00 00 00 00` | PLDM Types Supported [1～7]     | 對應 Type 0x08～0x3F，均不支援。                                                                      | offset 13～20 共 8 bytes，涵蓋 64 個 PLDM Types。 |
| 21     | `1D`                   | SMBus PEC                       | 對 offset 0～20 計算 CRC-8，結果為 `0x1D`。                                                           |                                                   |

```bash
root@evb-ast2600:~# pldmtool base GetPLDMTypes -m 9 -v
pldmtool: Tx: 80 00 04
pldmtool: Rx: 00 00 04 00 05 00 00 00 00 00 00 00
{
    "CompletionCode": "SUCCESS",
    "PLDMTypes": [
        {
            "PLDM Type": "base",
            "PLDM Type Code": 0
        },
        {
            "PLDM Type": "platform",
            "PLDM Type Code": 2
        }
    ]
}
```

### 3.3: GetPLDMVersion（Base / `0x03`）

Reference:

- [DSP0240 v1.2.1 Table 10 – GetPLDMVersion Request and Response Message Format](https://www.dmtf.org/sites/default/files/standards/documents/DSP0240_1.2.1.pdf#page=36)

`GetPLDMTypes` 顯示sensor支援 Base 與 Platform，因此分別查詢兩種 Type 的版本。

**查詢 Base**

```text
Tx: 3A 0F 0F 21 01 09 08 C8 01 80 00 03 00 00 00 00
    01 00 41
Rx: 20 0F 17 3B 01 08 09 C0 01 00 00 03 00 00 00 00
    00 05 00 F0 F0 F1 FB 8F 86 4A 3F
```

#### Tx：BMC -> Sensor（Request）

| Offset | Byte          | 欄位                            | 意義                                                                          | 備註                                |
| ------ | ------------- | ------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------- |
| 9      | `80`          | PLDM Header Flags / Instance ID | [7] Rq=1：Request；[6] D=0：需要回應；[5] reserved = 0；[4:0] Instance ID=0。 |                                     |
| 10     | `00`          | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x00：Base。                      |                                     |
| 11     | `03`          | PLDM Command Code               | GetPLDMVersion 命令，查詢指定 PLDM Type 支援的版本。                          |                                     |
| 12～15 | `00 00 00 00` | Data Transfer Handle            | 0x00000000。                                                                  |                                     |
| 16     | `01`          | Transfer Operation Flag         | GetFirstPart，要求取得第一部分版本資料。                                      | 此操作會忽略 Data Transfer Handle。 |
| 17     | `00`          | Requested PLDM Type             | 要查詢版本的 PLDM Type = 0x00：Base。                                         |                                     |
| 18     | `41`          | SMBus PEC                       | 對 offset 0～17 計算 CRC-8，結果為 `0x41`。                                   |                                     |

#### Rx：Sensor -> BMC（Response）

| Offset | Byte          | 欄位                            | 意義                                                                 | 備註                                      |
| ------ | ------------- | ------------------------------- | -------------------------------------------------------------------- | ----------------------------------------- |
| 9      | `00`          | PLDM Header Flags / Instance ID | [7] Rq=0：Response；[6] D=0；[5] reserved = 0；[4:0] Instance ID=0。 | 對應請求的 Instance ID。                  |
| 10     | `00`          | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x00：Base。             |                                           |
| 11     | `03`          | PLDM Command Code               | GetPLDMVersion 命令。                                                |                                           |
| 12     | `00`          | Completion Code                 | SUCCESS，命令執行成功。                                              |                                           |
| 13～16 | `00 00 00 00` | Next Data Transfer Handle       | 0x00000000。                                                         |                                           |
| 17     | `05`          | Transfer Flag                   | StartAndEnd，這次回覆包含完整的版本資料。                            | 不需要繼續取得下一部分。                  |
| 18     | `00`          | Version Alpha                   | Alpha = 0x00，沒有版本字尾。                                         | offset 18～21 為一筆 4-byte Ver32。       |
| 19     | `F0`          | Version Update                  | Update version = 0。                                                 | BCD 編碼；高 nibble 的 F 表示使用單位數。 |
| 20     | `F0`          | Version Minor                   | Minor version = 0。                                                  |                                           |
| 21     | `F1`          | Version Major                   | Major version = 1。                                                  | ver32 = 0xF1F0F000，表示 1.0.0。          |
| 22～25 | `FB 8F 86 4A` | Version Data CRC-32             | 0x4A868FFB。對版本資料 offset 18～21 計算，CRC-32 校驗正確。         |                                           |
| 26     | `3F`          | SMBus PEC                       | 對 offset 0～25 計算 CRC-8，結果為 `0x3F`。                          |                                           |

**查詢 Platform**

```text
Tx: 3A 0F 0F 21 01 09 08 C8 01 80 00 03 00 00 00 00
    01 02 4F
Rx: 20 0F 17 3B 01 08 09 C0 01 00 00 03 00 00 00 00
    00 05 00 F0 F0 F1 FB 8F 86 4A 3F
```

#### Tx：BMC -> Sensor（Request）

| Offset | Byte          | 欄位                            | 意義                                                                          | 備註                                      |
| ------ | ------------- | ------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------- |
| 9      | `80`          | PLDM Header Flags / Instance ID | [7] Rq=1：Request；[6] D=0：需要回應；[5] reserved = 0；[4:0] Instance ID=0。 |                                           |
| 10     | `00`          | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x00：Base。                      | GetPLDMVersion 命令本身屬於 Base。        |
| 11     | `03`          | PLDM Command Code               | GetPLDMVersion 命令，查詢指定 PLDM Type 支援的版本。                          |                                           |
| 12～15 | `00 00 00 00` | Data Transfer Handle            | 0x00000000。                                                                  |                                           |
| 16     | `01`          | Transfer Operation Flag         | GetFirstPart，要求取得第一部分版本資料。                                      | 此操作會忽略 Data Transfer Handle。       |
| 17     | `02`          | Requested PLDM Type             | 要查詢版本的 PLDM Type = 0x02：Platform Monitoring and Control。              | 與 offset 10 的命令所屬 Type 是不同欄位。 |
| 18     | `4F`          | SMBus PEC                       | 對 offset 0～17 計算 CRC-8，結果為 `0x4F`。                                   |                                           |

#### Rx：Sensor -> BMC（Response）

| Offset | Byte          | 欄位                            | 意義                                                                 | 備註                                           |
| ------ | ------------- | ------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------- |
| 9      | `00`          | PLDM Header Flags / Instance ID | [7] Rq=0：Response；[6] D=0；[5] reserved = 0；[4:0] Instance ID=0。 | 對應請求的 Instance ID。                       |
| 10     | `00`          | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x00：Base。             |                                                |
| 11     | `03`          | PLDM Command Code               | GetPLDMVersion 命令。                                                |                                                |
| 12     | `00`          | Completion Code                 | SUCCESS，命令執行成功。                                              |                                                |
| 13～16 | `00 00 00 00` | Next Data Transfer Handle       | 0x00000000。                                                         |                                                |
| 17     | `05`          | Transfer Flag                   | StartAndEnd，這次回覆包含完整的版本資料。                            | 不需要繼續取得下一部分。                       |
| 18     | `00`          | Version Alpha                   | Alpha = 0x00，沒有版本字尾。                                         | offset 18～21 為一筆 4-byte Ver32。            |
| 19     | `F0`          | Version Update                  | Update version = 0。                                                 | BCD 編碼，高 nibble 的 F 表示忽略該位。        |
| 20     | `F0`          | Version Minor                   | Minor version = 0。                                                  |                                                |
| 21     | `F1`          | Version Major                   | Major version = 1。                                                  | ver32 = 0xF1F0F000，表示 Platform 版本 1.0.0。 |
| 22～25 | `FB 8F 86 4A` | Version Data CRC-32             | 0x4A868FFB。對版本資料 offset 18～21 計算，CRC-32 校驗正確。         |                                                |
| 26     | `3F`          | SMBus PEC                       | 對 offset 0～25 計算 CRC-8，結果為 `0x3F`。                          |                                                |

```bash
root@evb-ast2600:~# pldmtool base GetPLDMVersion -m 9 -t base -v
pldmtool: Tx: 80 00 03 00 00 00 00 01 00
pldmtool: Rx: 00 00 03 00 00 00 00 00 05 00 f0 f0 f1 fb 8f 86 4a
{
    "CompletionCode": "SUCCESS",
    "Response": "1.0.0"
}

root@evb-ast2600:~# pldmtool base GetPLDMVersion -m 9 -t platform -v
pldmtool: Tx: 80 00 03 00 00 00 00 01 02
pldmtool: Rx: 00 00 03 00 00 00 00 00 05 00 f0 f0 f1 fb 8f 86 4a
{
    "CompletionCode": "SUCCESS",
    "Response": "1.0.0"
}
```

PLDM 版本使用 Ver32 格式。Major、Minor 與 Update 欄位採 BCD（Binary-Coded Decimal）編碼，以下範例解碼為 `1.0.0`。

Reference:

- [DSP0240 v1.2.1 Section 2.7 – Ver32 encoding](https://www.dmtf.org/sites/default/files/standards/documents/DSP0240_1.2.1.pdf#page=12)

**Ver32 格式**

Ver32 共 4 bytes，傳輸順序如下：

| Byte（Little Endian） | 數值   | 欄位   | 解碼結果 |
| --------------------- | ------ | ------ | -------- |
| Byte 0                | `0x00` | Alpha  | 無       |
| Byte 1                | `0xF0` | Update | 0        |
| Byte 2                | `0xF0` | Minor  | 0        |
| Byte 3                | `0xF1` | Major  | 1        |

BCD 的高 4 bits（high nibble）為 `0xF` 時，表示欄位只有一位十進位數字，解碼時忽略 `F`。例如：

| BCD    | 顯示數字 |
| ------ | -------- |
| `0xF0` | 0        |
| `0xF1` | 1        |
| `0xF9` | 9        |
| `0x10` | 10       |
| `0x23` | 23       |

因此，傳輸資料 `00 F0 F0 F1` 對應 Alpha=0、Update=0、Minor=0、Major=1，即 `1.0.0`。

### 3.4: GetPLDMCommands（Base / `0x05`）

Reference:

- [DSP0240 v1.2.1 Table 13 – GetPLDMCommands Request and Response Message Format](https://www.dmtf.org/sites/default/files/standards/documents/DSP0240_1.2.1.pdf#page=38)

**查詢 Base**

請求指定 Base、版本 `1.0.0`。回覆以 bitmap 表示支援的命令；第一個 byte 為 `0x3E`（`00111110b`），表示支援 `SetTID`（`0x01`）、`GetTID`（`0x02`）、`GetPLDMVersion`（`0x03`）、`GetPLDMTypes`（`0x04`）與 `GetPLDMCommands`（`0x05`）。

```text
Tx: 3A 0F 0E 21 01 09 08 C8 01 80 00 05 00 00 F0 F0
    F1 FE
Rx: 20 0F 2A 3B 01 08 09 C0 01 00 00 05 00 3E 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 CE
```

#### Tx：BMC -> Sensor（Request）

| Offset | Byte | 欄位                            | 意義                                                                          | 備註                                    |
| ------ | ---- | ------------------------------- | ----------------------------------------------------------------------------- | --------------------------------------- |
| 9      | `80` | PLDM Header Flags / Instance ID | [7] Rq=1：Request；[6] D=0：需要回應；[5] reserved = 0；[4:0] Instance ID=0。 |                                         |
| 10     | `00` | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x00：Base。                      |                                         |
| 11     | `05` | PLDM Command Code               | GetPLDMCommands 命令，查詢指定 Type 與版本支援的命令。                        |                                         |
| 12     | `00` | Requested PLDM Type             | 要查詢命令支援情況的 PLDM Type = 0x00：Base。                                 |                                         |
| 13     | `00` | Version Alpha                   | Alpha = 0x00，沒有版本字尾。                                                  | offset 13～16 為 4-byte Ver32。         |
| 14     | `F0` | Version Update                  | Update version = 0。                                                          | BCD 編碼，高 nibble 的 F 表示忽略該位。 |
| 15     | `F0` | Version Minor                   | Minor version = 0。                                                           |                                         |
| 16     | `F1` | Version Major                   | Major version = 1。                                                           | ver32 = 0xF1F0F000，表示 1.0.0。        |
| 17     | `FE` | SMBus PEC                       | 對 offset 0～16 計算 CRC-8，結果為 `0xFE`。                                   |                                         |

#### Rx：Sensor -> BMC（Response）

| Offset | Byte                                                                                           | 欄位                            | 意義                                                                            | 備註                                                                   |
| ------ | ---------------------------------------------------------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| 9      | `00`                                                                                           | PLDM Header Flags / Instance ID | [7] Rq=0：Response；[6] D=0；[5] reserved = 0；[4:0] Instance ID=0。            | 對應請求的 Instance ID。                                               |
| 10     | `00`                                                                                           | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x00：Base。                        |                                                                        |
| 11     | `05`                                                                                           | PLDM Command Code               | GetPLDMCommands 命令。                                                          |                                                                        |
| 12     | `00`                                                                                           | Completion Code                 | SUCCESS，命令執行成功。                                                         |                                                                        |
| 13     | `3E`                                                                                           | PLDM Commands Supported [0]     | 對應命令 0x00～0x07。0x3E = 00111110b，bit 1～5 為 1，表示支援命令 0x01～0x05。 | 分別為 SetTID、GetTID、GetPLDMVersion、GetPLDMTypes、GetPLDMCommands。 |
| 14～44 | `00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` | PLDM Commands Supported [1～31] | Base 命令 0x08～0xFF 均不支援。                                                 | offset 13～44 共 32 bytes，涵蓋 256 個命令代碼。                       |
| 45     | `CE`                                                                                           | SMBus PEC                       | 對 offset 0～44 計算 CRC-8，結果為 `0xCE`。                                     |                                                                        |

**查詢 Platform**

請求指定 Platform、版本 `1.0.0`。回覆的 bitmap 中，索引 2 為 `0x02`，表示支援 `GetSensorReading`（`0x11`）；索引 10 為 `0x03`，表示支援 `GetPDRRepositoryInfo`（`0x50`）與 `GetPDR`（`0x51`）。索引從 0 起算，詳見下表。

```text
Tx: 3A 0F 0E 21 01 09 08 C8 01 80 00 05 02 00 F0 F0
    F1 3A
Rx: 20 0F 2A 3B 01 08 09 C0 01 00 00 05 00 00 00 02
    00 00 00 00 00 00 00 03 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 5D
```

#### Tx：BMC -> Sensor（Request）

| Offset | Byte | 欄位                            | 意義                                                                          | 備註                                      |
| ------ | ---- | ------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------- |
| 9      | `80` | PLDM Header Flags / Instance ID | [7] Rq=1：Request；[6] D=0：需要回應；[5] reserved = 0；[4:0] Instance ID=0。 |                                           |
| 10     | `00` | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x00：Base。                      | GetPLDMCommands 命令本身屬於 Base。       |
| 11     | `05` | PLDM Command Code               | GetPLDMCommands 命令，查詢指定 Type 與版本支援的命令。                        |                                           |
| 12     | `02` | Requested PLDM Type             | 要查詢命令支援情況的 PLDM Type = 0x02：Platform Monitoring and Control。      | 與 offset 10 的命令所屬 Type 是不同欄位。 |
| 13     | `00` | Version Alpha                   | Alpha = 0x00，沒有版本字尾。                                                  | offset 13～16 為 4-byte Ver32。           |
| 14     | `F0` | Version Update                  | Update version = 0。                                                          | BCD 編碼，高 nibble 的 F 表示忽略該位。   |
| 15     | `F0` | Version Minor                   | Minor version = 0。                                                           |                                           |
| 16     | `F1` | Version Major                   | Major version = 1。                                                           | ver32 = 0xF1F0F000，表示 1.0.0。          |
| 17     | `3A` | SMBus PEC                       | 對 offset 0～16 計算 CRC-8，結果為 `0x3A`。                                   |                                           |

#### Rx：Sensor -> BMC（Response）

| Offset | Byte                                                             | 欄位                             | 意義                                                                                      | 備註                                             |
| ------ | ---------------------------------------------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------ |
| 9      | `00`                                                             | PLDM Header Flags / Instance ID  | [7] Rq=0：Response；[6] D=0；[5] reserved = 0；[4:0] Instance ID=0。                      | 對應請求的 Instance ID。                         |
| 10     | `00`                                                             | PLDM Header Version / Type       | [7:6] header version = 0；[5:0] PLDM Type = 0x00：Base。                                  |                                                  |
| 11     | `05`                                                             | PLDM Command Code                | GetPLDMCommands 命令。                                                                    |                                                  |
| 12     | `00`                                                             | Completion Code                  | SUCCESS，命令執行成功。                                                                   |                                                  |
| 13～14 | `00 00`                                                          | PLDM Commands Supported [0～1]   | Platform 命令 0x00～0x0F 均不支援。                                                       |                                                  |
| 15     | `02`                                                             | PLDM Commands Supported [2]      | 對應 Platform 命令 0x10～0x17。0x02 = 00000010b，bit 1 為 1，表示支援 0x11。              | GetSensorReading。                               |
| 16～22 | `00 00 00 00 00 00 00`                                           | PLDM Commands Supported [3～9]   | Platform 命令 0x18～0x4F 均不支援。                                                       |                                                  |
| 23     | `03`                                                             | PLDM Commands Supported [10]     | 對應 Platform 命令 0x50～0x57。0x03 = 00000011b，bit 0、bit 1 為 1，表示支援 0x50、0x51。 | GetPDRRepositoryInfo、GetPDR。                   |
| 24～44 | `00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` | PLDM Commands Supported [11～31] | Platform 命令 0x58～0xFF 均不支援。                                                       | offset 13～44 共 32 bytes，涵蓋 256 個命令代碼。 |
| 45     | `5D`                                                             | SMBus PEC                        | 對 offset 0～44 計算 CRC-8，結果為 `0x5D`。                                               |                                                  |

```bash
root@evb-ast2600:~# pldmtool base GetPLDMCommands -m 9 -t base -d 0x00 0xF0 0xF0 0xF1 -v
pldmtool: Tx: 80 00 05 00 00 f0 f0 f1
pldmtool: Rx: 00 00 05 00 3e 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
[
    {
        "PLDM Command": "SetTID",
        "PLDM Command Code": 1
    },
    {
        "PLDM Command": "GetTID",
        "PLDM Command Code": 2
    },
    {
        "PLDM Command": "GetPLDMVersion",
        "PLDM Command Code": 3
    },
    {
        "PLDM Command": "GetPLDMTypes",
        "PLDM Command Code": 4
    },
    {
        "PLDM Command": "GetPLDMCommands",
        "PLDM Command Code": 5
    }
]

root@evb-ast2600:~# pldmtool base GetPLDMCommands -m 9 -t platform -d 0x00 0xF0 0xF0 0xF1 -v
pldmtool: Tx: 80 00 05 02 00 f0 f0 f1
pldmtool: Rx: 00 00 05 00 00 00 02 00 00 00 00 00 00 00 03 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
[
    {
        "PLDM Command": "GetSensorReading",
        "PLDM Command Code": 17
    },
    {
        "PLDM Command": "GetPDRRepositoryInfo",
        "PLDM Command Code": 80
    },
    {
        "PLDM Command": "GetPDR",
        "PLDM Command Code": 81
    }
]
```

### 3.5: GetPDRRepositoryInfo（Platform / `0x50`）

Reference:

- [DSP0248 v1.3.0 Section 26.1 – GetPDRRepositoryInfo command](https://www.dmtf.org/sites/default/files/standards/documents/DSP0248_1.3.0.pdf#page=121)

```text
Tx: 3A 0F 09 21 01 09 08 C8 01 80 02 50 59
Rx: 20 0F 32 3B 01 08 09 C0 01 00 02 50 00 00 00 00
    00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 00 04 00 00 00 BB 00 00 00
    4E 00 00 00 00 18
```

#### Tx：BMC -> Sensor（Request）

| Offset | Byte | 欄位                            | 意義                                                                                | 備註              |
| ------ | ---- | ------------------------------- | ----------------------------------------------------------------------------------- | ----------------- |
| 9      | `80` | PLDM Header Flags / Instance ID | [7] Rq=1：Request；[6] D=0：需要回應；[5] reserved = 0；[4:0] Instance ID=0。       |                   |
| 10     | `02` | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x02：Platform Monitoring and Control。 |                   |
| 11     | `50` | PLDM Command Code               | GetPDRRepositoryInfo 命令，查詢 PDR repository 的狀態與容量資訊。                   | 無額外 請求參數。 |
| 12     | `59` | SMBus PEC                       | 對 offset 0～11 計算 CRC-8，結果為 `0x59`。                                         |                   |

#### Rx：Sensor -> BMC（Response）

| Offset | Byte          | 欄位                            | 意義                                                                                | 備註                                             |
| ------ | ------------- | ------------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------ |
| 9      | `00`          | PLDM Header Flags / Instance ID | [7] Rq=0：Response；[6] D=0；[5] reserved = 0；[4:0] Instance ID=0。                | 對應請求的 Instance ID。                         |
| 10     | `02`          | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x02：Platform Monitoring and Control。 |                                                  |
| 11     | `50`          | PLDM Command Code               | GetPDRRepositoryInfo 命令。                                                         |                                                  |
| 12     | `00`          | Completion Code                 | SUCCESS，命令執行成功。                                                             |                                                  |
| 13     | `00`          | Repository State                | Available，repository 中的紀錄可以讀取。                                            |                                                  |
| 14     | `00`          | Update Time [0]                 | UTC offset 的 [7:0]。                                                               | offset 14～26 為標準 PDR 更新時間，共 13 bytes。 |
| 15     | `00`          | Update Time [1]                 | UTC offset 的 [15:8]。                                                              |                                                  |
| 16     | `00`          | Update Time [2]                 | 微秒欄位的 [7:0]。                                                                  |                                                  |
| 17     | `00`          | Update Time [3]                 | 微秒欄位的 [15:8]。                                                                 |                                                  |
| 18     | `00`          | Update Time [4]                 | 微秒欄位的 [23:16]。                                                                |                                                  |
| 19     | `00`          | Update Time [5]                 | 秒數欄位 = 0。                                                                      |                                                  |
| 20     | `00`          | Update Time [6]                 | 分鐘欄位 = 0。                                                                      |                                                  |
| 21     | `00`          | Update Time [7]                 | 小時欄位 = 0。                                                                      |                                                  |
| 22     | `00`          | Update Time [8]                 | 日期中的日欄位 = 0。                                                                |                                                  |
| 23     | `00`          | Update Time [9]                 | 月份欄位 = 0。                                                                      |                                                  |
| 24     | `00`          | Update Time [10]                | 年份欄位的 [7:0]。                                                                  |                                                  |
| 25     | `00`          | Update Time [11]                | 年份欄位的 [15:8]。                                                                 |                                                  |
| 26     | `00`          | Update Time [12]                | [7:4] UTC resolution = 0：未指定；[3:0] Time resolution = 0：微秒。                 | 此時間欄位全部為零，無法解碼為有效日期。         |
| 27     | `00`          | OEM Update Time [0]             | UTC offset 的 [7:0]。                                                               | offset 27～39 為 OEM PDR 更新時間，共 13 bytes。 |
| 28     | `00`          | OEM Update Time [1]             | UTC offset 的 [15:8]。                                                              |                                                  |
| 29     | `00`          | OEM Update Time [2]             | 微秒欄位的 [7:0]。                                                                  |                                                  |
| 30     | `00`          | OEM Update Time [3]             | 微秒欄位的 [15:8]。                                                                 |                                                  |
| 31     | `00`          | OEM Update Time [4]             | 微秒欄位的 [23:16]。                                                                |                                                  |
| 32     | `00`          | OEM Update Time [5]             | 秒數欄位 = 0。                                                                      |                                                  |
| 33     | `00`          | OEM Update Time [6]             | 分鐘欄位 = 0。                                                                      |                                                  |
| 34     | `00`          | OEM Update Time [7]             | 小時欄位 = 0。                                                                      |                                                  |
| 35     | `00`          | OEM Update Time [8]             | 日期中的日欄位 = 0。                                                                |                                                  |
| 36     | `00`          | OEM Update Time [9]             | 月份欄位 = 0。                                                                      |                                                  |
| 37     | `00`          | OEM Update Time [10]            | 年份欄位的 [7:0]。                                                                  |                                                  |
| 38     | `00`          | OEM Update Time [11]            | 年份欄位的 [15:8]。                                                                 |                                                  |
| 39     | `00`          | OEM Update Time [12]            | [7:4] UTC resolution = 0：未指定；[3:0] Time resolution = 0：微秒。                 | 此時間欄位全部為零，無法解碼為有效日期。         |
| 40～43 | `04 00 00 00` | Record Count                    | 0x00000004，共 4 筆 PDR。                                                           |                                                  |
| 44～47 | `BB 00 00 00` | Repository Size                 | 0x000000BB，即 187 bytes。                                                          |                                                  |
| 48～51 | `4E 00 00 00` | Largest Record Size             | 0x0000004E，最大紀錄為 78 bytes。                                                   |                                                  |
| 52     | `00`          | Data Transfer Handle Timeout    | 0x00：No timeout，data transfer handle 不設逾時。                                   |                                                  |
| 53     | `18`          | SMBus PEC                       | 對 offset 0～52 計算 CRC-8，結果為 `0x18`。                                         |                                                  |

```bash
root@evb-ast2600:~# pldmtool raw -m 9 -v -d 0x80 0x02 0x50
pldmtool: Tx: 80 02 50
pldmtool: Rx: 00 02 50 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 04 00 00 00 bb 00 00 00 4e 00 00 00 00
```

### 3.6: GetPDR（Platform / `0x51`）

Reference:

- [DSP0248 v1.3.0 Section 26.2.1 – GetPDR command format](https://www.dmtf.org/sites/default/files/standards/documents/DSP0248_1.3.0.pdf#page=122)

本例 QEMU sensor提供以下 4 筆 PDR：

| Record Handle | PDR Type                        | 代表的資訊                                                |
| ------------- | ------------------------------- | --------------------------------------------------------- |
| 1             | 0x01 Terminus Locator PDR       | 描述 PLDM terminus 的識別與通訊位置                       |
| 2             | 0x02 Numeric Sensor PDR         | 描述數值型 sensor 的資料格式、單位、換算方式與所屬 entity |
| 3             | 0x06 Sensor Auxiliary Names PDR | 提供 sensor 的可讀名稱與語言                              |
| 4             | 0x10 Entity Auxiliary Names PDR | 提供 sensor 所屬 entity 的可讀名稱與語言                  |

這些 PDR 由 `qemu-system-native` 的 `hw/sensor/mctp-i2c-sensor.c:273` 建立，描述同一裝置中的一顆溫度sensor。`pldmd` 依 Numeric Sensor PDR 解讀讀值，並以兩筆 Auxiliary Names PDR 組成名稱 `QEMU_MCTP_1d_Temperature`。

PDR 提供sensor的描述與換算參數；即時溫度由後續 `GetSensorReading` 取得。

本例以 **5 組完整的 PLDM 請求與回覆**取得 4 筆 PDR，其中 Numeric Sensor PDR 分成兩組傳輸。

#### 第一筆：Terminus Locator PDR

Reference:

- [DSP0248 v1.3.0 Table 78 – Terminus Locator PDR format](https://www.dmtf.org/sites/default/files/standards/documents/DSP0248_1.3.0.pdf#page=146)

```text
Tx: 3A 0F 16 21 01 09 08 C8 01 80 02 51 00 00 00 00
    00 00 00 00 01 00 04 00 00 D4
Rx: 20 0F 28 3B 01 08 09 C0 01 00 02 51 00 02 00 00
    00 00 00 00 00 05 13 00 01 00 00 00 01 01 02 00
    09 00 01 00 01 01 00 00 01 01 09 EE
```

##### Tx：BMC -> Sensor（Request）

| Offset | Byte          | 欄位                            | 意義                                                                                | 備註 |
| ------ | ------------- | ------------------------------- | ----------------------------------------------------------------------------------- | ---- |
| 9      | `80`          | PLDM Header Flags / Instance ID | [7] Rq=1：Request；[6] D=0：需要回應；[5] reserved = 0；[4:0] Instance ID=0。       |      |
| 10     | `02`          | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x02：Platform Monitoring and Control。 |      |
| 11     | `51`          | PLDM Command Code               | GetPDR 命令，讀取指定的 PDR。                                                       |      |
| 12～15 | `00 00 00 00` | Record Handle                   | 0x00000000，表示取得第一筆 PDR。                                                    |      |
| 16～19 | `00 00 00 00` | Data Transfer Handle            | 0x00000000。                                                                        |      |
| 20     | `01`          | Transfer Operation Flag         | GetFirstPart，要求取得此 PDR 的第一部分。                                           |      |
| 21～22 | `00 04`       | Request Count                   | 0x0400，最多要求 1024 bytes。                                                       |      |
| 23～24 | `00 00`       | Record Change Number            | 0x0000；GetFirstPart 時設為零。                                                     |      |
| 25     | `D4`          | SMBus PEC                       | 對 offset 0～24 計算 CRC-8，結果為 `0xD4`。                                         |      |

##### Rx：Sensor -> BMC（Response）

| Offset | Byte          | 欄位                            | 意義                                                                                                   | 備註                                          |
| ------ | ------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------ | --------------------------------------------- |
| 9      | `00`          | PLDM Header Flags / Instance ID | [7] Rq=0：Response；[6] D=0；[5] reserved = 0；[4:0] Instance ID=0。                                   | 對應請求的 Instance ID。                      |
| 10     | `02`          | PLDM Header Version / Type      | [7:6] header version = 0；[5:0] PLDM Type = 0x02：Platform Monitoring and Control。                    |                                               |
| 11     | `51`          | PLDM Command Code               | GetPDR 命令。                                                                                          |                                               |
| 12     | `00`          | Completion Code                 | SUCCESS，命令執行成功。                                                                                |                                               |
| 13～16 | `02 00 00 00` | Next Record Handle              | 0x00000002，下一筆 PDR 的 Handle 為 2。                                                                |                                               |
| 17～20 | `00 00 00 00` | Next Data Transfer Handle       | 0x00000000，此筆 PDR 沒有剩餘資料。                                                                    |                                               |
| 21     | `05`          | Transfer Flag                   | StartAndEnd，這次回覆包含完整的一筆 PDR。                                                              | 此傳輸模式不附加 transferCRC。                |
| 22～23 | `13 00`       | Response Count                  | 0x0013，回傳 19 bytes recordData。 recordData 位於 offset 24～42，包含 10-byte header 與 9-byte data。 |                                               |
| 24～27 | `01 00 00 00` | PDR Record Handle               | 0x00000001，此筆 Record Handle 為 1。                                                                  |                                               |
| 28     | `01`          | PDR Header Version              | PDR header version = 1。                                                                               |                                               |
| 29     | `01`          | PDR Type                        | PDR Type = 0x01：Terminus Locator PDR。                                                                | 用於關聯 Terminus Handle、TID 與存取address。 |
| 30～31 | `02 00`       | PDR Record Change Number        | 0x0002，此紀錄的變更編號為 2。                                                                         |                                               |
| 32～33 | `09 00`       | PDR Data Length                 | 0x0009，後續 PDR data 為 9 bytes。不包含前面的 10-byte PDR header。                                    |                                               |
| 34～35 | `01 00`       | PLDM Terminus Handle            | offset 34～35 組成 0x0001，用於關聯屬於此 terminus 的 PDR。                                            |                                               |
| 36     | `01`          | Validity                        | Valid，此 Terminus Locator PDR 的資訊有效。                                                            |                                               |
| 37     | `01`          | Terminus ID（TID）              | 此 terminus 的 PLDM TID = 0x01。                                                                       |                                               |
| 38～39 | `00 00`       | Container ID                    | 0x0000，此 terminus 的容器識別碼。                                                                     |                                               |
| 40     | `01`          | Terminus Locator Type           | 0x01：MCTP_EID，以 MCTP EID 定位此 terminus。                                                          |                                               |
| 41     | `01`          | Terminus Locator Value Size     | 後面的 locator value 長度為 1 byte。                                                                   |                                               |
| 42     | `09`          | Terminus Locator Value          | 此 terminus 的 MCTP EID = 0x09。                                                                       |                                               |
| 43     | `EE`          | SMBus PEC                       | 對 offset 0～42 計算 CRC-8，結果為 `0xEE`。                                                            |                                               |

此回覆的 recordData 位於 offset 24～42，共 19 bytes：前 10 bytes 為 Common PDR Header，後 9 bytes 為 Terminus Locator Data。

```text
Common PDR Header(10 bytes): 01 00 00 00 01 01 02 00 09 00
Terminus Locator Data(9 bytes): 01 00 01 01 00 00 01 01 09
```

Reference:

- [DSP0248 v1.3.0 Table 76 – Common PDR header format](https://www.dmtf.org/sites/default/files/standards/documents/DSP0248_1.3.0.pdf#page=144)

- **Record Handle=`0x00000001`**：請求中的 `recordHandle=0` 表示讀取第一筆；實際回傳的記錄 Handle 為 1。
- **Record Change Number=`0x0002`**：若需分段傳輸，後續 `GetNextPart` 請求須帶入此值。
- **Data Length=`0x0009`**：Common PDR Header 後有 9 bytes 的 PDR 資料。

```bash
root@evb-ast2600:~# pldmtool platform GetPDR -m 9 -d 0 -v
pldmtool: Tx: 80 02 51 00 00 00 00 00 00 00 00 01 ff ff 00 00
pldmtool: Rx: 00 02 51 00 02 00 00 00 00 00 00 00 05 13 00 01 00 00 00 01 01 02 00 09 00 01 00 01 01 00 00 01 01 09
{
    "nextRecordHandle": 2,
    "responseCount": 19,
    "recordHandle": 1,
    "PDRHeaderVersion": 1,
    "PDRType": "Terminus Locator PDR",
    "recordChangeNumber": 2,
    "dataLength": 9,
    "PLDMTerminusHandle": 1,
    "validity": "valid",
    "TID": 1,
    "containerID": 0,
    "terminusLocatorType": "MCTP_EID",
    "terminusLocatorValueSize": 1,
    "EID": 9
}
```

#### 第二筆：Numeric Sensor PDR

Reference:

- [DSP0248 v1.3.0 Table 79 – Numeric Sensor PDR format](https://www.dmtf.org/sites/default/files/standards/documents/DSP0248_1.3.0.pdf#page=148)

```text
Tx: 3A 0F 16 21 01 09 08 C8 01 80 02 51 02 00 00 00
    00 00 00 00 01 00 04 00 00 FB
Rx: 20 0F 44 3B 01 08 09 C0 01 00 02 51 00 03 00 00
    00 2F 02 00 02 00 2F 00 02 00 00 00 01 02 02 00
    44 00 01 00 01 00 40 00 01 00 00 00 00 01 02 FD
    00 00 00 00 00 00 00 01 05 00 00 80 3F 00 00 00
    00 00 00 00 00 00 00 36
```

##### 第一段 Tx：BMC -> Sensor（Request）

| Offset | Byte          | 欄位                            | 意義                                            | 備註 |
| ------ | ------------- | ------------------------------- | ----------------------------------------------- | ---- |
| 9      | `80`          | PLDM Header Flags / Instance ID | Rq=1：Request；D=0；reserved=0；Instance ID=0。 |      |
| 10     | `02`          | PLDM Header Version / Type      | Header version=0；PLDM Type=0x02：Platform。    |      |
| 11     | `51`          | PLDM Command Code               | GetPDR 命令。                                   |      |
| 12～15 | `02 00 00 00` | Record Handle                   | 0x00000002，讀取 PDR 2。                        |      |
| 16～19 | `00 00 00 00` | Data Transfer Handle            | 0x00000000。                                    |      |
| 20     | `01`          | Transfer Operation Flag         | GetFirstPart，取得此 PDR 的第一部分。           |      |
| 21～22 | `00 04`       | Request Count                   | 0x0400，最多要求 1024 bytes。                   |      |
| 23～24 | `00 00`       | Record Change Number            | 0x0000；GetFirstPart 時設為零。                 |      |
| 25     | `FB`          | SMBus PEC                       | 對 offset 0～24 計算 CRC-8，結果為 `0xFB`。     |      |

##### 第一段 Rx：Sensor -> BMC（Response）

| Offset | Byte          | 欄位                            | 意義                                                                              | 備註                     |
| ------ | ------------- | ------------------------------- | --------------------------------------------------------------------------------- | ------------------------ |
| 9      | `00`          | PLDM Header Flags / Instance ID | Rq=0：Response；D=0；reserved=0；Instance ID=0。                                  |                          |
| 10     | `02`          | PLDM Header Version / Type      | Header version=0；PLDM Type=0x02：Platform。                                      |                          |
| 11     | `51`          | PLDM Command Code               | GetPDR 命令。                                                                     |                          |
| 12     | `00`          | Completion Code                 | SUCCESS。                                                                         |                          |
| 13～16 | `03 00 00 00` | Next Record Handle              | 0x00000003；下一筆 PDR 的 Handle 為 3。                                           |                          |
| 17～20 | `2F 02 00 02` | Next Data Transfer Handle       | 0x0200022F；續讀此筆 PDR 時帶回這個值。                                           |                          |
| 21     | `00`          | Transfer Flag                   | Start，這是此筆 PDR 的第一部分。                                                  | 尚未取得完整 PDR。       |
| 22～23 | `2F 00`       | Response Count                  | 0x002F，回傳 47 bytes recordData。 recordData 位於 offset 24～70。                |                          |
| 24～27 | `02 00 00 00` | PDR Record Handle               | 0x00000002。                                                                      |                          |
| 28     | `01`          | PDR Header Version              | PDR header version=1。                                                            |                          |
| 29     | `02`          | PDR Type                        | Numeric Sensor PDR。                                                              |                          |
| 30～31 | `02 00`       | PDR Record Change Number        | 0x0002；續讀時使用此變更編號。                                                    |                          |
| 32～33 | `44 00`       | PDR Data Length                 | 0x0044，PDR data 為 68 bytes。加上 10-byte PDR header，完整紀錄共 78 bytes。      |                          |
| 34～35 | `01 00`       | PLDM Terminus Handle            | offset 34～35 組成 0x0001。對應前面的 Terminus Locator PDR。                      |                          |
| 36～37 | `01 00`       | Sensor ID                       | 0x0001。                                                                          |                          |
| 38～39 | `40 00`       | Entity Type                     | 0x0040：System Board。                                                            |                          |
| 40～41 | `01 00`       | Entity Instance Number          | 0x0001。                                                                          |                          |
| 42～43 | `00 00`       | Container ID                    | 0x0000。                                                                          |                          |
| 44     | `00`          | Sensor Init                     | NoInit，不要求 Initialization Agent 初始化此sensor。                              |                          |
| 45     | `01`          | Sensor Auxiliary Names PDR      | True，此sensor有關聯的 Sensor Auxiliary Names PDR。                               |                          |
| 46     | `02`          | Base Unit                       | Degrees Celsius，攝氏溫度。                                                       |                          |
| 47     | `FD`          | Unit Modifier                   | sint8 的 0xFD 解碼為 −3，單位倍率為 10⁻³。                                        | 此處的單位為 0.001 °C。  |
| 48     | `00`          | Rate Unit                       | None。                                                                            |                          |
| 49     | `00`          | Base OEM Unit Handle            | 回傳值=0。                                                                        | Base Unit 使用標準單位。 |
| 50     | `00`          | Auxiliary Unit                  | None，沒有輔助單位。                                                              |                          |
| 51     | `00`          | Auxiliary Unit Modifier         | 輔助單位倍率指數=0。                                                              |                          |
| 52     | `00`          | Auxiliary Rate Unit             | None。                                                                            |                          |
| 53     | `00`          | Unit Relationship               | DividedBy，基本單位與輔助單位採相除關係。                                         | 此處沒有輔助單位。       |
| 54     | `00`          | Auxiliary OEM Unit Handle       | 回傳值=0。                                                                        |                          |
| 55     | `01`          | Is Linear                       | True，線性sensor。                                                                |                          |
| 56     | `05`          | Sensor Data Size                | sint32，32-bit 有號整數。                                                         |                          |
| 57～60 | `00 00 80 3F` | Resolution                      | IEEE 754 real32 為 1.0。                                                          |                          |
| 61～64 | `00 00 00 00` | Reading Offset                  | real32 值為 0.0。                                                                 |                          |
| 65～66 | `00 00`       | Accuracy                        | 0x0000；編碼單位為 0.01%。                                                        |                          |
| 67     | `00`          | Plus Tolerance                  | 正向容差欄位=0 counts。                                                           |                          |
| 68     | `00`          | Minus Tolerance                 | 負向容差欄位=0 counts。                                                           |                          |
| 69～70 | `00 00`       | Hysteresis                      | 此欄共 4 bytes，本包只收到低 2 bytes。高 2 bytes 接在第二段 Rx 的 offset 24～25。 |                          |
| 71     | `36`          | SMBus PEC                       | 對 offset 0～70 計算 CRC-8，結果為 `0x36`。                                       |                          |

`Transfer Flag=0x00`（Start）表示此回覆只包含第一段。47 bytes 的 recordData 包含 10-byte header 與 37 bytes 的 PDR 資料，仍缺 `68 − 37 = 31` bytes。下一個 `GetPDR` 請求須使用回傳的 Data Transfer Handle=`0x0200022F`、Record Change Number=2，並將操作設為 `GetNextPart`。

```text
Tx: 3A 0F 16 21 01 09 08 C8 01 80 02 51 02 00 00 00
    2F 02 00 02 00 00 04 02 00 63
Rx: 20 0F 35 3B 01 08 09 C0 01 00 02 51 00 03 00 00
    00 00 00 00 00 04 1F 00 00 00 00 00 00 00 00 00
    00 00 80 3F 00 F4 01 00 E8 0F FE FF 00 00 00 00
    00 00 00 00 00 00 00 25 22
```

##### 第二段 Tx：BMC -> Sensor（Request）

| Offset | Byte          | 欄位                            | 意義                                            | 備註 |
| ------ | ------------- | ------------------------------- | ----------------------------------------------- | ---- |
| 9      | `80`          | PLDM Header Flags / Instance ID | Rq=1：Request；D=0；reserved=0；Instance ID=0。 |      |
| 10     | `02`          | PLDM Header Version / Type      | Header version=0；PLDM Type=0x02：Platform。    |      |
| 11     | `51`          | PLDM Command Code               | GetPDR 命令。                                   |      |
| 12～15 | `02 00 00 00` | Record Handle                   | 0x00000002，繼續讀取 PDR 2。                    |      |
| 16～19 | `2F 02 00 02` | Data Transfer Handle            | 0x0200022F，沿用前一包回傳值。                  |      |
| 20     | `00`          | Transfer Operation Flag         | GetNextPart，取得同一筆 PDR 的下一部分。        |      |
| 21～22 | `00 04`       | Request Count                   | 0x0400，最多要求 1024 bytes。                   |      |
| 23～24 | `02 00`       | Record Change Number            | 0x0002，與第一段 PDR header 相同。              |      |
| 25     | `63`          | SMBus PEC                       | 對 offset 0～24 計算 CRC-8，結果為 `0x63`。     |      |

##### 第二段 Rx：Sensor -> BMC（Response）

第二段 recordData 接續第一段，從 Hysteresis 的高 2 bytes 開始。

| Offset | Byte          | 欄位                                | 意義                                                                                   | 備註                                                     |
| ------ | ------------- | ----------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| 9      | `00`          | PLDM Header Flags / Instance ID     | Rq=0：Response；D=0；reserved=0；Instance ID=0。                                       |                                                          |
| 10     | `02`          | PLDM Header Version / Type          | Header version=0；PLDM Type=0x02：Platform。                                           |                                                          |
| 11     | `51`          | PLDM Command Code                   | GetPDR 命令。                                                                          |                                                          |
| 12     | `00`          | Completion Code                     | SUCCESS。                                                                              |                                                          |
| 13～16 | `03 00 00 00` | Next Record Handle                  | 0x00000003，下一筆 PDR 為 3。                                                          |                                                          |
| 17～20 | `00 00 00 00` | Next Data Transfer Handle           | 0x00000000，此筆 PDR 已無剩餘資料。                                                    |                                                          |
| 21     | `04`          | Transfer Flag                       | End，這是此筆 PDR 的最後一部分。                                                       | 後面會附上整筆 PDR 的 transferCRC。                      |
| 22～23 | `1F 00`       | Response Count                      | 0x001F，回傳 31 bytes recordData。 recordData 位於 offset 24～54，不包含 transferCRC。 |                                                          |
| 24～25 | `00 00`       | Hysteresis                          | 接續第一段 Rx offset 69～70。合併後為 0x00000000，表示此sensor不使用 hysteresis。      |                                                          |
| 26     | `00`          | Supported Thresholds                | 各 threshold 支援位元皆為 0。                                                          | 不支援 upper/lower warning、critical、fatal thresholds。 |
| 27     | `00`          | Threshold and Hysteresis Volatility | 揮發性旗標皆為 0，編碼為 nonvolatile。                                                 |                                                          |
| 28～31 | `00 00 00 00` | State Transition Interval           | real32 值為 0.0 秒。                                                                   |                                                          |
| 32～35 | `00 00 80 3F` | Update Interval                     | real32 值為 1.0 秒。                                                                   |                                                          |
| 36～39 | `00 F4 01 00` | Max Readable                        | sint32 值為 128000，換算為 128 °C。                                                    |                                                          |
| 40～43 | `E8 0F FE FF` | Min Readable                        | sint32 值為 −127000，換算為 −127 °C。                                                  |                                                          |
| 44     | `00`          | Range Field Format                  | 後續範圍欄位的格式為 uint8。                                                           |                                                          |
| 45     | `00`          | Range Field Support                 | Nominal、normal、critical、fatal 等範圍支援位元皆為 0。                                |                                                          |
| 46     | `00`          | Nominal Value                       | 欄位值=0。                                                                             | 對應支援位元未設定。                                     |
| 47     | `00`          | Normal Max                          | 欄位值=0。                                                                             | 對應支援位元未設定。                                     |
| 48     | `00`          | Normal Min                          | 欄位值=0。                                                                             | 對應支援位元未設定。                                     |
| 49     | `00`          | Warning High                        | 回傳的欄位值=0。                                                                       |                                                          |
| 50     | `00`          | Warning Low                         | 回傳的欄位值=0。                                                                       |                                                          |
| 51     | `00`          | Critical High                       | 欄位值=0。                                                                             | 對應支援位元未設定。                                     |
| 52     | `00`          | Critical Low                        | 欄位值=0。                                                                             | 對應支援位元未設定。                                     |
| 53     | `00`          | Fatal High                          | 欄位值=0。                                                                             | 對應支援位元未設定。                                     |
| 54     | `00`          | Fatal Low                           | 欄位值=0。                                                                             | 對應支援位元未設定。                                     |
| 55     | `25`          | Transfer CRC                        | 對兩段合併後的完整 78-byte PDR 計算 CRC-8，結果為 0x25。                               | 校驗正確；範圍包含 PDR header 與 PDR data。              |
| 56     | `22`          | SMBus PEC                           | 對 offset 0～55 計算 CRC-8，結果為 `0x22`。                                            | 計算範圍包含前面的 transferCRC。                         |

此回覆的 offset 24～54 為剩餘的 31 bytes。合併兩段後得到完整的 78-byte PDR；offset 55 的 Transfer CRC 用於檢查整筆 PDR，offset 56 的 SMBus PEC 則檢查本次封包。

```bash
root@evb-ast2600:~# pldmtool platform GetPDR -m 9 -d 2 -v
pldmtool: Tx: 80 02 51 02 00 00 00 00 00 00 00 01 ff ff 00 00
pldmtool: Rx: 00 02 51 00 03 00 00 00 2f 02 00 02 00 2f 00 02 00 00 00 01 02 02 00 44 00 01 00 01 00 40 00 01 00 00 00 00 01 02 fd 00 00 00 00 00 00 00 01 05 00 00 80 3f 00 00 00 00 00 00 00 00 00 00
pldmtool: Tx: 81 02 51 02 00 00 00 2f 02 00 02 00 ff ff 02 00
pldmtool: Rx: 01 02 51 00 03 00 00 00 00 00 00 00 04 1f 00 00 00 00 00 00 00 00 00 00 00 80 3f 00 f4 01 00 e8 0f fe ff 00 00 00 00 00 00 00 00 00 00 00 25
{
    "nextRecordHandle": 3,
    "responseCount": 78,
    "recordHandle": 2,
    "PDRHeaderVersion": 1,
    "PDRType": "Numeric Sensor PDR",
    "recordChangeNumber": 2,
    "dataLength": 68,
    "PLDMTerminusHandle": 1,
    "sensorID": 1,
    "entityType": "[Physical] System Board",
    "entityInstanceNumber": 1,
    "containerID": 0,
    "sensorInit": 0,
    "sensorAuxiliaryNamesPDR": true,
    "baseUnit": "Degrees C(2)",
    "unitModifier": -3,
    "rateUnit": "None(0)",
    "baseOEMUnitHandle": 0,
    "auxUnit": "None(0)",
    "auxUnitModifier": 0,
    "auxrateUnit": "None(0)",
    "rel": 0,
    "auxOEMUnitHandle": 0,
    "isLinear": true,
    "sensorDataSize": 5,
    "resolution": 1.0,
    "offset": 0.0,
    "accuracy": 0,
    "plusTolerance": 0,
    "minusTolerance": 0,
    "hysteresis": 0,
    "maxReadable": 128000,
    "minReadable": -127000,
    "supportedThresholds": 0,
    "thresholAndHysteresisVolatility": 0,
    "stateTransitionInterval": 0.0,
    "updateInterval": 1.0,
    "rangeFieldFormat": 0,
    "rangeFieldSupport": 0,
    "nominalValue": 0,
    "normalMax": 0,
    "normalMin": 0,
    "warningHigh": 0,
    "warningLow": 0,
    "criticalHigh": 0,
    "criticalLow": 0,
    "fatalHigh": 0,
    "fatalLow": 0
}
```

#### 第三筆：Sensor Auxiliary Names PDR

Reference:

- [DSP0248 v1.3.0 Table 84 – Sensor Auxiliary Names PDR format](https://www.dmtf.org/sites/default/files/standards/documents/DSP0248_1.3.0.pdf#page=146)

```text
Tx: 3A 0F 16 21 01 09 08 C8 01 80 02 51 03 00 00 00
    00 00 00 00 01 00 04 00 00 6F
Rx: 20 0F 40 3B 01 08 09 C0 01 00 02 51 00 04 00 00
    00 00 00 00 00 05 2B 00 03 00 00 00 01 06 02 00
    21 00 01 00 01 00 01 01 65 6E 00 00 54 00 65 00
    6D 00 70 00 65 00 72 00 61 00 74 00 75 00 72 00
    65 00 00 FD
```

##### Tx：BMC -> Sensor（Request）

| Offset | Byte          | 欄位                            | 意義                                            | 備註 |
| ------ | ------------- | ------------------------------- | ----------------------------------------------- | ---- |
| 9      | `80`          | PLDM Header Flags / Instance ID | Rq=1：Request；D=0；reserved=0；Instance ID=0。 |      |
| 10     | `02`          | PLDM Header Version / Type      | Header version=0；PLDM Type=0x02：Platform。    |      |
| 11     | `51`          | PLDM Command Code               | GetPDR 命令。                                   |      |
| 12～15 | `03 00 00 00` | Record Handle                   | 0x00000003，讀取 PDR 3。                        |      |
| 16～19 | `00 00 00 00` | Data Transfer Handle            | 0x00000000。                                    |      |
| 20     | `01`          | Transfer Operation Flag         | GetFirstPart，取得此 PDR 的第一部分。           |      |
| 21～22 | `00 04`       | Request Count                   | 0x0400，最多要求 1024 bytes。                   |      |
| 23～24 | `00 00`       | Record Change Number            | 0x0000；GetFirstPart 時設為零。                 |      |
| 25     | `6F`          | SMBus PEC                       | 對 offset 0～24 計算 CRC-8，結果為 `0x6F`。     |      |

##### Rx：Sensor -> BMC（Response）

| Offset | Byte          | 欄位                            | 意義                                                                      | 備註                                         |
| ------ | ------------- | ------------------------------- | ------------------------------------------------------------------------- | -------------------------------------------- |
| 9      | `00`          | PLDM Header Flags / Instance ID | Rq=0：Response；D=0；reserved=0；Instance ID=0。                          |                                              |
| 10     | `02`          | PLDM Header Version / Type      | Header version=0；PLDM Type=0x02：Platform。                              |                                              |
| 11     | `51`          | PLDM Command Code               | GetPDR 命令。                                                             |                                              |
| 12     | `00`          | Completion Code                 | SUCCESS。                                                                 |                                              |
| 13～16 | `04 00 00 00` | Next Record Handle              | 0x00000004，下一筆 PDR 的 Handle 為 4。                                   |                                              |
| 17～20 | `00 00 00 00` | Next Data Transfer Handle       | 0x00000000，此筆 PDR 沒有剩餘資料。                                       |                                              |
| 21     | `05`          | Transfer Flag                   | StartAndEnd，一次回傳完整 PDR。                                           | 此模式不附加 transferCRC。                   |
| 22～23 | `2B 00`       | Response Count                  | 0x002B，回傳 43 bytes recordData。 recordData 位於 offset 24～66。        |                                              |
| 24～27 | `03 00 00 00` | PDR Record Handle               | 0x00000003。                                                              |                                              |
| 28     | `01`          | PDR Header Version              | PDR header version=1。                                                    |                                              |
| 29     | `06`          | PDR Type                        | Sensor Auxiliary Names PDR。                                              |                                              |
| 30～31 | `02 00`       | PDR Record Change Number        | 0x0002。                                                                  |                                              |
| 32～33 | `21 00`       | PDR Data Length                 | 0x0021，PDR data 為 33 bytes。加上 10-byte header，完整 PDR 為 43 bytes。 |                                              |
| 34～35 | `01 00`       | PLDM Terminus Handle            | offset 34～35 組成 0x0001。                                               |                                              |
| 36～37 | `01 00`       | Sensor ID                       | 0x0001，與前一筆 Numeric Sensor PDR 相同。                                |                                              |
| 38     | `01`          | Sensor Count                    | 此 PDR 包含 1 個sensor的名稱資訊。                                        |                                              |
| 39     | `01`          | Name String Count               | 此sensor有 1 組語言標籤與名稱。                                           |                                              |
| 40     | `65`          | Name Language Tag [0]           | ASCII 字元 e。                                                            | offset 40～42 為 en 加字串結束碼，表示英文。 |
| 41     | `6E`          | Name Language Tag [1]           | ASCII 字元 n。                                                            |                                              |
| 42     | `00`          | Language Tag Terminator         | ASCII 字串結束碼。                                                        |                                              |
| 43     | `00`          | Sensor Name [0]                 | 字元 T 的高 byte。                                                        | 00 54 = Unicode U+0054，即 T。               |
| 44     | `54`          | Sensor Name [1]                 | 字元 T 的低 byte。                                                        |                                              |
| 45     | `00`          | Sensor Name [2]                 | 字元 e 的高 byte。                                                        | 00 65 = e。                                  |
| 46     | `65`          | Sensor Name [3]                 | 字元 e 的低 byte。                                                        |                                              |
| 47     | `00`          | Sensor Name [4]                 | 字元 m 的高 byte。                                                        | 00 6D = m。                                  |
| 48     | `6D`          | Sensor Name [5]                 | 字元 m 的低 byte。                                                        |                                              |
| 49     | `00`          | Sensor Name [6]                 | 字元 p 的高 byte。                                                        | 00 70 = p。                                  |
| 50     | `70`          | Sensor Name [7]                 | 字元 p 的低 byte。                                                        |                                              |
| 51     | `00`          | Sensor Name [8]                 | 字元 e 的高 byte。                                                        | 00 65 = e。                                  |
| 52     | `65`          | Sensor Name [9]                 | 字元 e 的低 byte。                                                        |                                              |
| 53     | `00`          | Sensor Name [10]                | 字元 r 的高 byte。                                                        | 00 72 = r。                                  |
| 54     | `72`          | Sensor Name [11]                | 字元 r 的低 byte。                                                        |                                              |
| 55     | `00`          | Sensor Name [12]                | 字元 a 的高 byte。                                                        | 00 61 = a。                                  |
| 56     | `61`          | Sensor Name [13]                | 字元 a 的低 byte。                                                        |                                              |
| 57     | `00`          | Sensor Name [14]                | 字元 t 的高 byte。                                                        | 00 74 = t。                                  |
| 58     | `74`          | Sensor Name [15]                | 字元 t 的低 byte。                                                        |                                              |
| 59     | `00`          | Sensor Name [16]                | 字元 u 的高 byte。                                                        | 00 75 = u。                                  |
| 60     | `75`          | Sensor Name [17]                | 字元 u 的低 byte。                                                        |                                              |
| 61     | `00`          | Sensor Name [18]                | 字元 r 的高 byte。                                                        | 00 72 = r。                                  |
| 62     | `72`          | Sensor Name [19]                | 字元 r 的低 byte。                                                        |                                              |
| 63     | `00`          | Sensor Name [20]                | 字元 e 的高 byte。                                                        | 00 65 = e。                                  |
| 64     | `65`          | Sensor Name [21]                | 字元 e 的低 byte。                                                        |                                              |
| 65     | `00`          | Sensor Name Terminator [0]      | UTF-16 字串結束碼的高 byte。                                              | offset 65～66=00 00，表示名稱結束。          |
| 66     | `00`          | Sensor Name Terminator [1]      | UTF-16 字串結束碼的低 byte。                                              | 完整名稱為 Temperature。                     |
| 67     | `FD`          | SMBus PEC                       | 對 offset 0～66 計算 CRC-8，結果為 `0xFD`。                               |                                              |

```bash
root@evb-ast2600:~# pldmtool platform GetPDR -m 9 -d 3 -v
pldmtool: Tx: 80 02 51 03 00 00 00 00 00 00 00 01 ff ff 00 00
pldmtool: Rx: 00 02 51 00 04 00 00 00 00 00 00 00 05 2b 00 03 00 00 00 01 06 02 00 21 00 01 00 01 00 01 01 65 6e 00 00 54 00 65 00 6d 00 70 00 65 00 72 00 61 00 74 00 75 00 72 00 65 00 00
{
    "nextRecordHandle": 4,
    "responseCount": 43,
    "recordHandle": 3,
    "PDRHeaderVersion": 1,
    "PDRType": "Sensor Auxiliary Names PDR",
    "recordChangeNumber": 2,
    "dataLength": 33,
    "terminusHandle": 1,
    "sensorId": 1,
    "sensorCount": 1,
    "sensor0_nameLanguageTag0": "en",
    "sensor0_entityAuxName0": "Temperature"
}
```

#### 第四筆：Entity Auxiliary Names PDR

Reference:

- [DSP0248 v1.3.0 Table 96 – Entity Auxiliary Names PDR format](https://www.dmtf.org/sites/default/files/standards/documents/DSP0248_1.3.0.pdf#page=178)

```text
Tx: 3A 0F 16 21 01 09 08 C8 01 80 02 51 04 00 00 00
    00 00 00 00 01 00 04 00 00 8A
Rx: 20 0F 44 3B 01 08 09 C0 01 00 02 51 00 00 00 00
    00 00 00 00 00 05 2F 00 04 00 00 00 01 10 02 00
    25 00 40 00 01 00 00 00 00 01 65 6E 00 00 51 00
    45 00 4D 00 55 00 5F 00 4D 00 43 00 54 00 50 00
    5F 00 31 00 64 00 00 9D
```

##### Tx：BMC -> Sensor（Request）

| Offset | Byte          | 欄位                            | 意義                                            | 備註 |
| ------ | ------------- | ------------------------------- | ----------------------------------------------- | ---- |
| 9      | `80`          | PLDM Header Flags / Instance ID | Rq=1：Request；D=0；reserved=0；Instance ID=0。 |      |
| 10     | `02`          | PLDM Header Version / Type      | Header version=0；PLDM Type=0x02：Platform。    |      |
| 11     | `51`          | PLDM Command Code               | GetPDR 命令。                                   |      |
| 12～15 | `04 00 00 00` | Record Handle                   | 0x00000004，讀取 PDR 4。                        |      |
| 16～19 | `00 00 00 00` | Data Transfer Handle            | 0x00000000。                                    |      |
| 20     | `01`          | Transfer Operation Flag         | GetFirstPart，取得此 PDR 的第一部分。           |      |
| 21～22 | `00 04`       | Request Count                   | 0x0400，最多要求 1024 bytes。                   |      |
| 23～24 | `00 00`       | Record Change Number            | 0x0000；GetFirstPart 時設為零。                 |      |
| 25     | `8A`          | SMBus PEC                       | 對 offset 0～24 計算 CRC-8，結果為 `0x8A`。     |      |

##### Rx：Sensor -> BMC（Response）

| Offset | Byte          | 欄位                            | 意義                                                                      | 備註                                     |
| ------ | ------------- | ------------------------------- | ------------------------------------------------------------------------- | ---------------------------------------- |
| 9      | `00`          | PLDM Header Flags / Instance ID | Rq=0：Response；D=0；reserved=0；Instance ID=0。                          |                                          |
| 10     | `02`          | PLDM Header Version / Type      | Header version=0；PLDM Type=0x02：Platform。                              |                                          |
| 11     | `51`          | PLDM Command Code               | GetPDR 命令。                                                             |                                          |
| 12     | `00`          | Completion Code                 | SUCCESS。                                                                 |                                          |
| 13～16 | `00 00 00 00` | Next Record Handle              | 0x00000000，表示沒有下一筆 PDR。                                          |                                          |
| 17～20 | `00 00 00 00` | Next Data Transfer Handle       | 0x00000000，此筆 PDR 沒有剩餘資料。                                       |                                          |
| 21     | `05`          | Transfer Flag                   | StartAndEnd，一次回傳完整 PDR。                                           | 此模式不附加 transferCRC。               |
| 22～23 | `2F 00`       | Response Count                  | 0x002F，回傳 47 bytes recordData。 recordData 位於 offset 24～70。        |                                          |
| 24～27 | `04 00 00 00` | PDR Record Handle               | 0x00000004。                                                              |                                          |
| 28     | `01`          | PDR Header Version              | PDR header version=1。                                                    |                                          |
| 29     | `10`          | PDR Type                        | 0x10：Entity Auxiliary Names PDR。                                        | 為 entity 提供名稱。                     |
| 30～31 | `02 00`       | PDR Record Change Number        | 0x0002。                                                                  |                                          |
| 32～33 | `25 00`       | PDR Data Length                 | 0x0025，PDR data 為 37 bytes。加上 10-byte header，完整 PDR 為 47 bytes。 |                                          |
| 34～35 | `40 00`       | Entity Type                     | 0x0040：System Board。                                                    |                                          |
| 36～37 | `01 00`       | Entity Instance Number          | 0x0001。                                                                  |                                          |
| 38～39 | `00 00`       | Entity Container ID             | 0x0000。                                                                  |                                          |
| 40     | `00`          | Shared Name Count               | 額外共用此名稱的 entity instance 數量為 0。                               | 此名稱只適用於前面指定的 Instance=1。    |
| 41     | `01`          | Name String Count               | 有 1 組語言標籤與名稱。                                                   |                                          |
| 42     | `65`          | Name Language Tag [0]           | ASCII 字元 e。                                                            | offset 42～44 為 en 加結束碼，表示英文。 |
| 43     | `6E`          | Name Language Tag [1]           | ASCII 字元 n。                                                            |                                          |
| 44     | `00`          | Language Tag Terminator         | ASCII 字串結束碼。                                                        |                                          |
| 45     | `00`          | Entity Name [0]                 | 字元 Q 的高 byte。                                                        | 00 51 = Q。                              |
| 46     | `51`          | Entity Name [1]                 | 字元 Q 的低 byte。                                                        |                                          |
| 47     | `00`          | Entity Name [2]                 | 字元 E 的高 byte。                                                        | 00 45 = E。                              |
| 48     | `45`          | Entity Name [3]                 | 字元 E 的低 byte。                                                        |                                          |
| 49     | `00`          | Entity Name [4]                 | 字元 M 的高 byte。                                                        | 00 4D = M。                              |
| 50     | `4D`          | Entity Name [5]                 | 字元 M 的低 byte。                                                        |                                          |
| 51     | `00`          | Entity Name [6]                 | 字元 U 的高 byte。                                                        | 00 55 = U。                              |
| 52     | `55`          | Entity Name [7]                 | 字元 U 的低 byte。                                                        |                                          |
| 53     | `00`          | Entity Name [8]                 | 字元 \_ 的高 byte。                                                       | 00 5F = \_。                             |
| 54     | `5F`          | Entity Name [9]                 | 字元 \_ 的低 byte。                                                       |                                          |
| 55     | `00`          | Entity Name [10]                | 字元 M 的高 byte。                                                        | 00 4D = M。                              |
| 56     | `4D`          | Entity Name [11]                | 字元 M 的低 byte。                                                        |                                          |
| 57     | `00`          | Entity Name [12]                | 字元 C 的高 byte。                                                        | 00 43 = C。                              |
| 58     | `43`          | Entity Name [13]                | 字元 C 的低 byte。                                                        |                                          |
| 59     | `00`          | Entity Name [14]                | 字元 T 的高 byte。                                                        | 00 54 = T。                              |
| 60     | `54`          | Entity Name [15]                | 字元 T 的低 byte。                                                        |                                          |
| 61     | `00`          | Entity Name [16]                | 字元 P 的高 byte。                                                        | 00 50 = P。                              |
| 62     | `50`          | Entity Name [17]                | 字元 P 的低 byte。                                                        |                                          |
| 63     | `00`          | Entity Name [18]                | 字元 \_ 的高 byte。                                                       | 00 5F = \_。                             |
| 64     | `5F`          | Entity Name [19]                | 字元 \_ 的低 byte。                                                       |                                          |
| 65     | `00`          | Entity Name [20]                | 字元 1 的高 byte。                                                        | 00 31 = 1。                              |
| 66     | `31`          | Entity Name [21]                | 字元 1 的低 byte。                                                        |                                          |
| 67     | `00`          | Entity Name [22]                | 字元 d 的高 byte。                                                        | 00 64 = d。                              |
| 68     | `64`          | Entity Name [23]                | 字元 d 的低 byte。                                                        |                                          |
| 69     | `00`          | Entity Name Terminator [0]      | UTF-16 字串結束碼的高 byte。                                              | offset 69～70=00 00。                    |
| 70     | `00`          | Entity Name Terminator [1]      | UTF-16 字串結束碼的低 byte。                                              | 完整名稱為 QEMU_MCTP_1d。                |
| 71     | `9D`          | SMBus PEC                       | 對 offset 0～70 計算 CRC-8，結果為 `0x9D`。                               |                                          |

```bash
root@evb-ast2600:~# pldmtool platform GetPDR -m 9 -d 4 -v
pldmtool: Tx: 80 02 51 04 00 00 00 00 00 00 00 01 ff ff 00 00
pldmtool: Rx: 00 02 51 00 00 00 00 00 00 00 00 00 05 2f 00 04 00 00 00 01 10 02 00 25 00 40 00 01 00 00 00 00 01 65 6e 00 00 51 00 45 00 4d 00 55 00 5f 00 4d 00 43 00 54 00 50 00 5f 00 31 00 64 00 00
{
    "nextRecordHandle": 0,
    "responseCount": 47,
    "recordHandle": 4,
    "PDRHeaderVersion": 1,
    "PDRType": "Entity Auxiliary Names PDR",
    "recordChangeNumber": 2,
    "dataLength": 37
}
```

四筆 PDR 共 `19 + 78 + 43 + 47 = 187` bytes，與 `GetPDRRepositoryInfo` 回覆的 Repository Size=`0xBB` 相符。

解析完成後，`pldmd` 以 Entity Auxiliary Names PDR 中的 `QEMU_MCTP_1d` 作為 entity 名稱，再接上 Sensor Auxiliary Names PDR 的 `Temperature`，建立以下 inventory 與sensor物件：

```bash
root@evb-ast2600:~# busctl tree xyz.openbmc_project.PLDM
`- /xyz
  `- /xyz/openbmc_project
    |- /xyz/openbmc_project/inventory
    | `- /xyz/openbmc_project/inventory/system
    |   `- /xyz/openbmc_project/inventory/system/board
    |     `- /xyz/openbmc_project/inventory/system/board/QEMU_MCTP_1d
    |       `- /xyz/openbmc_project/inventory/system/board/QEMU_MCTP_1d/QEMU_MCTP_1d_Temperature
    |- /xyz/openbmc_project/metric
    |- /xyz/openbmc_project/pldm
    |- /xyz/openbmc_project/sensors
    | `- /xyz/openbmc_project/sensors/temperature
    |   `- /xyz/openbmc_project/sensors/temperature/QEMU_MCTP_1d_Temperature
    `- /xyz/openbmc_project/software
      `- /xyz/openbmc_project/software/pldm

root@evb-ast2600:~# busctl introspect xyz.openbmc_project.PLDM /xyz/openbmc_project/inventory/system/board/QEMU_MCTP_1d/QEMU_MCTP_1d_Temperature
NAME                                             TYPE      SIGNATURE RESULT/VALUE FLAGS
org.freedesktop.DBus.Introspectable              interface -         -            -
.Introspect                                      method    -         s            -
org.freedesktop.DBus.Peer                        interface -         -            -
.GetMachineId                                    method    -         s            -
.Ping                                            method    -         -            -
org.freedesktop.DBus.Properties                  interface -         -            -
.Get                                             method    ss        v            -
.GetAll                                          method    s         a{sv}        -
.Set                                             method    ssv       -            -
.PropertiesChanged                               signal    sa{sv}as  -            -
xyz.openbmc_project.Inventory.Source.PLDM.Entity interface -         -            -
.ContainerID                                     property  q         0            emits-change writable
.EntityInstanceNumber                            property  q         1            emits-change writable
.EntityType                                      property  q         64           emits-change writable
```

### 3.7: GetSensorReading（Platform / `0x11`）

sensor建立後，`pldmd` 依 Numeric Sensor PDR 的 `updateInterval` 定期讀取 Sensor ID=1 的數值與狀態。

Reference:

- [DSP0248 v1.3.0 Table 31 – GetSensorReading command format](https://www.dmtf.org/sites/default/files/standards/documents/DSP0248_1.3.0.pdf#page=83)

```text
Tx: 3A 0F 0C 21 01 09 08 C8 01 80 02 11 01 00 00 32
Rx: 20 0F 14 3B 01 08 09 C0 01 00 02 11 00 05 00 00
    01 01 01 B8 88 00 00 04
```

#### Tx：BMC -> Sensor（Request）

| Offset | Byte    | 欄位                            | 意義                                                              | 備註                   |
| ------ | ------- | ------------------------------- | ----------------------------------------------------------------- | ---------------------- |
| 9      | `80`    | PLDM Header Flags / Instance ID | [7] Rq=1：Request；[6] D=0；[5] reserved=0；[4:0] Instance ID=0。 |                        |
| 10     | `02`    | PLDM Header Version / Type      | Header version=0；PLDM Type=0x02：Platform。                      |                        |
| 11     | `11`    | PLDM Command Code               | GetSensorReading 命令，取得sensor的讀值與狀態。                   |                        |
| 12～13 | `01 00` | Sensor ID                       | 0x0001，對應前面的 Numeric Sensor PDR。                           |                        |
| 14     | `00`    | Rearm Event State               | False，不要求手動重新武裝 EventState。                            | 不執行 manual re-arm。 |
| 15     | `32`    | SMBus PEC                       | 對 offset 0～14 計算 CRC-8，結果為 `0x32`。                       |                        |

#### Rx：Sensor -> BMC（Response）

| Offset | Byte          | 欄位                            | 意義                                                               | 備註                                 |
| ------ | ------------- | ------------------------------- | ------------------------------------------------------------------ | ------------------------------------ |
| 9      | `00`          | PLDM Header Flags / Instance ID | [7] Rq=0：Response；[6] D=0；[5] reserved=0；[4:0] Instance ID=0。 | 對應請求的 Instance ID。             |
| 10     | `02`          | PLDM Header Version / Type      | Header version=0；PLDM Type=0x02：Platform。                       |                                      |
| 11     | `11`          | PLDM Command Code               | GetSensorReading 命令。                                            |                                      |
| 12     | `00`          | Completion Code                 | SUCCESS，命令執行成功。                                            |                                      |
| 13     | `05`          | Sensor Data Size                | sint32，32-bit 有號整數。                                          | 與前面 Numeric Sensor PDR 宣告相同。 |
| 14     | `00`          | Sensor Operational State        | Enabled，sensor已啟用並運作中。                                    | 可以回傳有效讀值。                   |
| 15     | `00`          | Sensor Event Message Enable     | NoEventGeneration，不產生事件訊息。                                |                                      |
| 16     | `01`          | Present State                   | Normal，目前評估的狀態為正常。                                     |                                      |
| 17     | `01`          | Previous State                  | 回傳值為 Normal。                                                  | 定義是進入目前狀態前的狀態。         |
| 18     | `01`          | Event State                     | Normal，事件狀態回報正常。                                         |                                      |
| 19～22 | `B8 88 00 00` | Present Reading                 | 0x000088B8，即 35000。套用 PDR 參數後為 35 °C。                    |                                      |
| 23     | `04`          | SMBus PEC                       | 對 offset 0～22 計算 CRC-8，結果為 `0x04`。                        |                                      |

回覆的原始讀值為 `35000`。套用 Numeric Sensor PDR 的 Resolution=1.0、Offset=0.0、Unit Modifier=−3：

**溫度 = (35000 × 1.0 + 0.0) × 10⁻³ = 35 °C**

以下可看到 `pldmtool` 取得原始值，而 D-Bus 的 `Value` 已更新為換算後的 `35`。

```bash
root@evb-ast2600:~# pldmtool platform GetSensorReading -m 9 -i 1 --rearm 0 -v
pldmtool: Tx: 80 02 11 01 00 00
pldmtool: Rx: 00 02 11 00 05 00 00 01 01 01 b8 88 00 00
{
    "sensorDataSize": "uint32",
    "sensorOperationalState": "Sensor Enabled",
    "sensorEventMessageEnable": "Sensor No Event Generation",
    "presentState": "Sensor Normal",
    "previousState": "Sensor Normal",
    "eventState": "Sensor Normal",
    "presentReading": 35000
}

root@evb-ast2600:~# busctl introspect xyz.openbmc_project.PLDM /xyz/openbmc_project/sensors/temperature/QEMU_MCTP_1d_Temperature
NAME                                                  TYPE      SIGNATURE RESULT/VALUE                             FLAGS
org.freedesktop.DBus.Introspectable                   interface -         -                                        -
.Introspect                                           method    -         s                                        -
org.freedesktop.DBus.Peer                             interface -         -                                        -
.GetMachineId                                         method    -         s                                        -
.Ping                                                 method    -         -                                        -
org.freedesktop.DBus.Properties                       interface -         -                                        -
.Get                                                  method    ss        v                                        -
.GetAll                                               method    s         a{sv}                                    -
.Set                                                  method    ssv       -                                        -
.PropertiesChanged                                    signal    sa{sv}as  -                                        -
xyz.openbmc_project.Association.Definitions           interface -         -                                        -
.Associations                                         property  a(sss)    1 "chassis" "all_sensors" "/xyz/openb... emits-change writable
xyz.openbmc_project.Sensor.Value                      interface -         -                                        -
.MaxValue                                             property  d         128                                      emits-change writable
.MinValue                                             property  d         -127                                     emits-change writable
.Unit                                                 property  s         "xyz.openbmc_project.Sensor.Value.Uni... emits-change writable
.UpdatedTime                                          property  t         1793610361297303                         emits-change
.Value                                                property  d         35                                       emits-change writable
xyz.openbmc_project.State.Decorator.Availability      interface -         -                                        -
.Available                                            property  b         true                                     emits-change writable
xyz.openbmc_project.State.Decorator.OperationalStatus interface -         -                                        -
.Functional                                           property  b         true                                     emits-change writable
```

本例 `pldmtool` 將 `sensorDataSize=0x05` 誤顯示為 `uint32`；協定定義與 `pldmd` 解碼均為 **sint32**。此處保留工具的實際輸出。

## QEMU sensor原始碼

本例sensor的實作與開發板初始化設定如下：

1. `hw/sensor/mctp-i2c-sensor.c`：sensor source code，實作 PLDM over MCTP over SMBus command。
2. `include/hw/sensor/mctp-i2c-sensor.h`
3. `hw/arm/aspeed_ast2600_evb.c`：建立sensor、設定 UUID，並掛載至 I²C bus 4 的 `0x1D` address。

```c
...
#include "hw/sensor/mctp-i2c-sensor.h"

...
static void ast2600_evb_i2c_init(AspeedMachineState *bmc)
{
    AspeedSoCState *soc = bmc->soc;

    /* Fixed I2C address; mctpd assigns the initially unassigned MCTP EID. */
    I2CSlave *mctp = i2c_slave_new(TYPE_MCTP_I2C_SENSOR, 0x1d);
    object_property_add_child(OBJECT(bmc), "mctp-sensor", OBJECT(mctp));
    object_property_set_str(OBJECT(mctp), "uuid",
                            "8af8149a-76ee-4aa1-b042-19a609ff1d00",
                            &error_abort);
    i2c_slave_realize_and_unref(mctp, aspeed_i2c_get_bus(&soc->i2c, 4),
                                &error_abort);
...
}
```
