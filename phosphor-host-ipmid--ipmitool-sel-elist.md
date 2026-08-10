# `phosphor-host-ipmid`: `ipmitool sel list` / `elist` 呼叫流程

本文說明在目前 `meta-ted` 的 static sensor YAML 架構下, 執行下列

```bash
ipmitool sel list
ipmitool sel elist
```

兩個命令時, `phosphor-ipmi-host.service`（D-Bus name: `xyz.openbmc_project.Ipmi.Host`）
會收到哪些 IPMI request、呼叫哪些 `phosphor-host-ipmid` function, 以及正常路徑下的呼叫順序與次數。

## 結論

假設 SEL 共有 `N` 筆、未使用 `ipmitool -S <SDR cache file>`, 且 `elist` 至少遇到一筆
standard SEL record:

| `phosphor-host-ipmid` handler |        IPMI NetFn / Cmd | `sel list` | `sel elist` |
| ----------------------------- | ----------------------: | ---------: | ----------: |
| `ipmiStorageGetSelInfo()`     | Storage `0x0A` / `0x40` |          1 |           1 |
| `getSELEntry()`               | Storage `0x0A` / `0x43` |        `N` |         `N` |
| `ipmiAppGetDeviceId()`        |     App `0x06` / `0x01` |          0 |           1 |
| `ipmiGetRepositoryInfo()`     | Storage `0x0A` / `0x20` |          0 |           1 |
| `ipmiSensorReserveSdr()`      | Storage `0x0A` / `0x22` |          0 |           1 |
| `ipmiSensorGetSdr()`          | Storage `0x0A` / `0x23` |          0 |         `Q` |

- `sel list` 呼叫總數是 `1 + N`。
- `sel elist` 呼叫總數是 `1 + N + 1 + 1 + 1 + Q` = `N + Q + 4`。

其中:

- `N`: SEL 筆數
- `Q`: 為了找到所有 SEL 對應的 SDR, ipmitool 實際發出的 `Get SDR` request 數。

_Q 的計算方式參考後文_

備註:

- `sel elist` 只有在至少一筆 standard SEL record (Record Type `< 0xC0`) 時才查詢 SDR。
- `sel elist` 只用 SDR 補 sensor name、換算係數與單位；它**不會**呼叫
  `ipmiSensorGetSensorReading()`。這點和 `ipmitool sdr elist` 不同。
- `elist` 不是先讀完所有 SEL 再一次掃 SDR。它會「取一筆 SEL -> 查到該筆所需的 SDR ->
  輸出 -> 再取下一筆 SEL」, 所以 `getSELEntry()` 與 `ipmiSensorGetSdr()` 可能交錯出現。

ipmitool 啟動時還會先送兩個和 SEL 無關的探測 request:

1. Get PICMG Properties: Group Extension `0x2C` / Cmd `0x00` / Group `0x00`
2. Get VSO Capabilities: Group Extension `0x2C` / Cmd `0x00` / Group `0x03`

目前平台沒有對應 handler, 所以兩次都回 `0xC1` (Invalid Command)。本文的流程圖與「handler 呼叫總數」也不計入它們。

## 目前 static YAML 建置內容

- 使用 [ted-ipmi-sensors-static.yaml](../meta-ted/recipes-phosphor/configuration/ted-yaml-config/ted-ipmi-sensors-static.yaml)
- `dynamic-sensors` 與 `dynamic-storages-only` 都是 disabled。因此
  Storage/Sensor command 使用 `storagehandler.cpp` 與 `sensorhandler.cpp` 的
  static handler, 不是 `dbus-sdr/*` 的 dynamic sensor handler。

## 本次實測資料

本次 SEL 共有 2 筆。

```bash
root@evb-ast2600:~# ipmitool sel list
   4 | 03/13/26 | 15:35:34 UTC | Temperature #0x11 | Lower Critical going low  | Asserted
   6 | 08/10/26 | 08:11:10 UTC | Temperature #0xa0 | Upper Non-critical going high | Asserted

root@evb-ast2600:~# ipmitool sel elist
   4 | 03/13/26 | 15:35:34 UTC | Temperature VirtualTemp2 | Lower Critical going low  | Asserted | Reading 0 < Threshold 8 degrees C
   6 | 08/10/26 | 08:11:10 UTC | Temperature TedSensor1 | Upper Non-critical going high | Asserted | Reading 30 > Threshold 24 degrees C

root@evb-ast2600:~# ipmitool sel get 4
SEL Record ID          : 0004
 Record Type           : 02
 Timestamp             : 15:35:34 UTC 15:35:34 UTC
 Generator ID          : 0020
 EvM Revision          : 04
 Sensor Type           : Temperature
 Sensor Number         : 11
 Event Type            : Threshold
 Event Direction       : Assertion Event
 Event Data (RAW)      : 520014
 Trigger Reading       : 0.000degrees C
 Trigger Threshold     : 8.000degrees C
 Description           : Lower Critical going low

Sensor ID              : VirtualTemp2 (0x11)
 Entity ID             : 55.1
 Sensor Type (Threshold)  : Temperature
 Sensor Reading        : 74.800 (+/- 0) degrees C
 Status                : Upper Non-Critical
 Lower Non-Recoverable : na
 Lower Critical        : 20.000
 Lower Non-Critical    : 30.000
 Upper Non-Critical    : 70.000
 Upper Critical        : 90.000
 Upper Non-Recoverable : na
 Positive Hysteresis   : Unspecified
 Negative Hysteresis   : Unspecified
 Assertions Enabled    : lnc- lnc+ lcr- lcr+ unc- unc+ ucr- ucr+
 Deassertions Enabled  : lnc- lnc+ lcr- lcr+ unc- unc+ ucr- ucr+

root@evb-ast2600:~# ipmitool sel get 6
SEL Record ID          : 0006
 Record Type           : 02
 Timestamp             : 08:11:10 UTC 08:11:10 UTC
 Generator ID          : 0020
 EvM Revision          : 04
 Sensor Type           : Temperature
 Sensor Number         : a0
 Event Type            : Threshold
 Event Direction       : Assertion Event
 Event Data (RAW)      : 574b3c
 Trigger Reading       : 30.000degrees C
 Trigger Threshold     : 24.000degrees C
 Description           : Upper Non-critical going high

Sensor ID              : TedSensor1 (0xa0)
 Entity ID             : 55.1
 Sensor Type (Threshold)  : Temperature
 Sensor Reading        : 74.800 (+/- 0) degrees C
 Status                : Upper Non-Critical
 Lower Non-Recoverable : na
 Lower Critical        : na
 Lower Non-Critical    : na
 Upper Non-Critical    : 60.000
 Upper Critical        : 80.000
 Upper Non-Recoverable : na
 Positive Hysteresis   : Unspecified
 Negative Hysteresis   : Unspecified
 Assertions Enabled    : unc- unc+ ucr- ucr+
 Deassertions Enabled  : unc- unc+ ucr- ucr+
```

## `ipmitool sel list`

### 呼叫順序

```text
ipmiStorageGetSelInfo()
  -> input parameters: NA
  -> response: 共有 N 筆 SEL + SEL 其餘資訊

getSELEntry(record ID = 0x0000, etc...)                   第 1 次
  -> response: nextRecordID + 第一筆 SEL (18 bytes)
  -> ipmitool decode、輸出

getSELEntry(record ID = 上一次的 nextRecordID)             第 2 次
  -> response: nextRecordID + 第二筆 SEL
  -> ipmitool decode、輸出

...

getSELEntry(record ID = 上一次的 nextRecordID)             第 N 次
  -> response: nextRecordID + 第 N 筆 SEL
  -> nextRecordID = 0xFFFF, 結束
```

實際 print 參數:

```bash
root@evb-ast2600:~# ipmitool sel list
   4 | 03/13/26 | 15:35:34 UTC | Temperature #0x11 | Lower Critical going low  | Asserted
   6 | 08/10/26 | 08:11:10 UTC | Temperature #0xa0 | Upper Non-critical going high | Asserted

root@evb-ast2600:~# journalctl -f | grep -i "IPMISEL"
Aug 10 08:14:35 evb-ast2600 ipmid[411]: IPMISEL [ipmiStorageGetSelInfo] called
Aug 10 08:14:35 evb-ast2600 ipmid[411]: IPMISEL [ipmiStorageGetSelInfo] output: SELVersion: 81, entries: 2, Free Space: 65535, addTimeStamp: 1786349470, eraseTimeStamp: 4294967295
Aug 10 08:14:35 evb-ast2600 ipmid[411]: IPMISEL [getSELEntry] input: reservationID: 0, selRecordID: 0, offset: 0, readLength: 255
Aug 10 08:14:35 evb-ast2600 ipmid[411]: IPMISEL [getSELEntry] output: nextRecordID: 6, buffer size: 18, buffer: 4 0 2 c6 2e b4 69 20 0 4 1 11 1 52 0 14 0 0
Aug 10 08:14:35 evb-ast2600 ipmid[411]: IPMISEL [getSELEntry] input: reservationID: 0, selRecordID: 6, offset: 0, readLength: 255
Aug 10 08:14:35 evb-ast2600 ipmid[411]: IPMISEL [getSELEntry] output: nextRecordID: 65535, buffer size: 18, buffer: 6 0 2 9e 87 79 6a 20 0 4 1 a0 1 57 4b 3c 0 0
```

handler 的註冊位置與實作:

- Get SEL Info -> [`ipmiStorageGetSelInfo()`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/storagehandler.cpp#L242)
- Get SEL Entry -> [`getSELEntry()`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/storagehandler.cpp#L288)

### service 內部做了什麼

`phosphor-ipmi-host` 啟動, 載入 cpp & hpp file 時,
`registerNetFnStorageFunctions()` 執行 `initSELCache()`, 把 logging D-Bus object 轉成
`selCacheMap`, 之後再靠 InterfacesAdded、InterfacesRemoved、PropertiesChanged signal 維護它。

所以正常情況下:

- `ipmiStorageGetSelInfo()` 從 `selCacheMap.size()` 取得筆數；SEL 非空時會再呼叫
  `ipmi::sel::getEntryTimeStamp()` 1 次, 取得最新一筆的 timestamp。
- 每一次取得 SEL 都只是在 `selCacheMap` 找並回傳 SEL 資料, 不會每筆重新取得 `phosphor-logging` 的 SEL 資訊。
- 只有 cache 初始化曾失敗時, 才會重試 `initSELCache()`。

SEL cache 初始化流程可由
[storagehandler.cpp](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/storagehandler.cpp#L186)
與 [selutility.cpp](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/selutility.cpp#L334) 查看。

## `ipmitool sel elist`

`elist` 取得 SEL 的方式和 `list` 相同；差別是在每取得一筆 standard SEL record 之後、
輸出之前, ipmitool 會用 Generator ID、Sensor Number 與 Sensor Type 查詢 SDR, 如果該 SDR 不
在 ipmitool 的 SDR cache 中的話, 發出 `Get SDR` request 收集 SDR 資訊, 再以 SDR 中
的 sensor name、單位及換算係數產生輸出。

`sel list` 只需要讀 SEL；`sel elist` 則會在需要時在 `getSELEntry()` 之間穿插 SDR request。

### 呼叫順序

```text
ipmiStorageGetSelInfo()
  -> input parameters: NA
  -> response: 共有 N 筆 SEL + SEL 其餘資訊

getSELEntry(record ID = 0x0000, etc...)                   第 1 次
  -> response: nextRecordID + 第一筆 SEL (18 bytes)
  -> standard SEL record 時, 用 sensor number/type 查 SDR

ipmiAppGetDeviceId()
  -> 第一次需要從 BMC 讀 SDR 時呼叫 1 次

ipmiGetRepositoryInfo()
  -> response: SDR record 總數及 repository 資訊

ipmiSensorReserveSdr()
  -> 建立本次 SDR repository reservation

ipmiSensorGetSdr(record ID = SDR iterator 目前位置, offset = 0, bytesToRead = 5)
  -> response: next SDR record ID + 5-byte SDR header

ipmiSensorGetSdr(record ID = 實際 SDR record ID, offset = 5/28/51)
  -> 分段取得 Full Sensor SDR body
  -> 放入 ipmitool 內部 SDR cache
  -> 找到目前 SEL 的 sensor 時, decode、輸出
  -> 找不到時, 使用 next SDR record ID 繼續讀取

getSELEntry(record ID = 上一次的 nextRecordID)             第 2 次
  -> response: nextRecordID + 第二筆 SEL
  -> 先查 ipmitool 內部 SDR cache
  -> cache 未命中時, 從上一次停止的 SDR iterator 位置繼續讀
  -> 找到 sensor 後 decode、輸出

...

getSELEntry(record ID = 上一次的 nextRecordID)             第 N 次
  -> response: nextRecordID + 第 N 筆 SEL
  -> 依相同流程查 SDR、decode、輸出
  -> nextRecordID = 0xFFFF, 結束
```

實際 print 參數:

```bash
root@evb-ast2600:~# ipmitool sel elist
   4 | 03/13/26 | 15:35:34 UTC | Temperature VirtualTemp2 | Lower Critical going low  | Asserted | Reading 0 < Threshold 8 degrees C
   6 | 08/10/26 | 08:11:10 UTC | Temperature TedSensor1 | Upper Non-critical going high | Asserted | Reading 30 > Threshold 24 degrees C

root@evb-ast2600:~# journalctl -f | grep -i "IPMISEL"
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiStorageGetSelInfo] called
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiStorageGetSelInfo] output: SELVersion: 81, entries: 2, Free Space: 65535, addTimeStamp: 1786349470, eraseTimeStamp: 4294967295
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [getSELEntry] input: reservationID: 0, selRecordID: 0, offset: 0, readLength: 255
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [getSELEntry] output: nextRecordID: 6, buffer size: 18, buffer: 4 0 2 c6 2e b4 69 20 0 4 1 11 1 52 0 14 0 0
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiAppGetDeviceId] called
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiGetRepositoryInfo] called
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiGetRepositoryInfo] output: SDRVersion: 81, records: 10, freeSpace: 65535, additionTimestamp: 0, deletionTimestamp: 0, operationSupport: 0
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorReserveSdr] called
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 0, offset: 0, bytesToRead: 5
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 16, recordData size: 5, recordData: 3 0 51 1 3b
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 3, offset: 5, bytesToRead: 23
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 16, recordData size: 23, recordData: 20 0 3 37 1 0 0 1 1 0 0 0 0 0 0 0 1 0 0 4 0 0 0
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 3, offset: 28, bytesToRead: 23
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 16, recordData size: 23, recordData: 0 f0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 cd 45 78 74
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 3, offset: 51, bytesToRead: 13
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 16, recordData size: 13, recordData: 65 72 6e 61 6c 54 65 6d 70 32 0 0 0
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 16, offset: 0, bytesToRead: 5
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 17, recordData size: 5, recordData: 10 0 51 1 3b
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 16, offset: 5, bytesToRead: 23
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 17, recordData size: 23, recordData: 20 0 10 37 1 0 0 1 1 0 0 0 0 0 0 0 1 0 0 4 0 0 0
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 16, offset: 28, bytesToRead: 23
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 17, recordData size: 23, recordData: 0 f0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 cc 56 69 72
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 16, offset: 51, bytesToRead: 13
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 17, recordData size: 13, recordData: 74 75 61 6c 54 65 6d 70 31 0 0 0 0
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 17, offset: 0, bytesToRead: 5
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 33, recordData size: 5, recordData: 11 0 51 1 3b
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 17, offset: 5, bytesToRead: 23
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 33, recordData size: 23, recordData: 20 0 11 37 1 0 0 1 1 0 0 0 0 0 0 0 1 0 0 4 0 0 0
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 17, offset: 28, bytesToRead: 23
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 33, recordData size: 23, recordData: 0 f0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 cc 56 69 72
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 17, offset: 51, bytesToRead: 13
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 33, recordData size: 13, recordData: 74 75 61 6c 54 65 6d 70 32 0 0 0 0
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [getSELEntry] input: reservationID: 0, selRecordID: 6, offset: 0, readLength: 255
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [getSELEntry] output: nextRecordID: 65535, buffer size: 18, buffer: 6 0 2 9e 87 79 6a 20 0 4 1 a0 1 57 4b 3c 0 0
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 33, offset: 0, bytesToRead: 5
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 160, recordData size: 5, recordData: 21 0 51 1 3b
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 33, offset: 5, bytesToRead: 23
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 160, recordData size: 23, recordData: 20 0 21 37 1 0 0 1 1 0 0 0 0 0 0 0 1 0 0 4 0 0 0
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 33, offset: 28, bytesToRead: 23
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 160, recordData size: 23, recordData: 0 f0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 cc 52 65 6e
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 33, offset: 51, bytesToRead: 13
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 160, recordData size: 13, recordData: 61 6d 65 53 65 6e 73 6f 72 0 0 0 0
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 160, offset: 0, bytesToRead: 5
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 256, recordData size: 5, recordData: a0 0 51 1 3b
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 160, offset: 5, bytesToRead: 23
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 256, recordData size: 23, recordData: 20 0 a0 37 1 0 0 1 1 0 0 0 0 0 0 0 1 0 0 4 0 0 0
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 160, offset: 28, bytesToRead: 23
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 256, recordData size: 23, recordData: 0 f0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 ca 54 65 64
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] input: recordID: 160, offset: 51, bytesToRead: 13
Aug 10 09:21:34 evb-ast2600 ipmid[411]: IPMISEL [ipmiSensorGetSdr] output: nextRecordId: 256, recordData size: 13, recordData: 53 65 6e 73 6f 72 31 0 0 0 0 0 0
```

第一個 SDR header request 的 input record ID 是 `0x0000`（repository 第一筆的特殊值）,
response 內的 SDR header 才指出實際 record 是 `0x0003`。每個 Full Sensor SDR 都以
offset `0`, `5`, `28`, `51` 分 4 次讀取: 5-byte header 加上 `23 + 23 + 13` bytes body。

handler 的註冊位置與實作:

- Get SEL Info -> [`ipmiStorageGetSelInfo()`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/storagehandler.cpp#L242)
- Get SEL Entry -> [`getSELEntry()`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/storagehandler.cpp#L288)
- Get Device ID -> [`ipmiAppGetDeviceId()`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/apphandler.cpp#L621)
- Get SDR Repository Info -> [`ipmiGetRepositoryInfo()`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/storagehandler.cpp#L841)
- Reserve SDR Repository -> [`ipmiSensorReserveSdr()`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/sensorhandler.cpp#L1093)
- Get SDR -> [`ipmiSensorGetSdr()`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/sensorhandler.cpp#L1342)

### service 內部做了什麼

service 端取得 SEL 的流程和 `sel list` 相同: `ipmiStorageGetSelInfo()` 從 `selCacheMap`
取得筆數, `getSELEntry()` 從同一份 cache 回傳 SEL record 與 next ID。

`sel elist` 另外在 ipmitool process 內維護一份 SDR cache；每次重新執行 ipmitool 時,
這份 cache 都會重新建立。查詢步驟如下:

1. 先在已讀取的 SDR cache 比對 `(owner ID, sensor number, sensor type)`。
2. cache 未命中時, 才從 SDR iterator 目前位置繼續送 `Get SDR`。
3. 每讀完一筆 SDR 就加入 cache；找到目標後暫停掃描並輸出目前 SEL。
4. 下一筆 SEL 先查既有 cache；仍未命中才從上次停止位置繼續, 不會從頭重掃。
5. iterator 到 `0xFFFF` 後, 後續 SEL 只查 cache, 不再送 `Get SDR`。

目前 IPMI response data 上限是 25 bytes；Get SDR response 的前 2 bytes 是 next record ID,
所以 ipmitool 每次最多要求 23 bytes 的 record data。Full Sensor SDR 的 body length 是 59
bytes, 因此每筆需要的 request 數是:

```text
1 次 5-byte header + ceil(59 / 23) 次 body = 1 + 3 = 4 次
```

_Ref: [IPMI Spec V2.0, 43. Sensor Data Record Formats](https://www.intel.com.tw/content/dam/www/public/us/en/documents/product-briefs/ipmi-second-gen-interface-spec-v2-rev1-1.pdf#page=547)_

目前 static YAML 有 5 筆 Full Sensor SDR, FRU YAML 有 5 筆 FRU Device Locator SDR；
本次 `ipmiGetRepositoryInfo()` 因此回報 10 筆 record。完整掃描與本次實際掃描的差異如下:

| SDR 類型               |   數量 | 每筆 request 數 | 本次讀取 |   本次小計 |
| ---------------------- | -----: | --------------: | -------: | ---------: |
| Full Sensor SDR        |      5 |               4 |        5 |         20 |
| FRU Device Locator SDR |      5 |               3 |        0 |          0 |
| **合計**               | **10** |                 |    **5** | **Q = 20** |

本次兩筆 SEL 對 SDR iterator 的影響如下:

| SEL record | Sensor Number | 目標 SDR                | 本次新讀取的 SDR record      | `Get SDR` 次數 |
| ---------- | ------------: | ----------------------- | ---------------------------- | -------------: |
| `0x0004`   |        `0x11` | `0x0011 / VirtualTemp2` | `0x0003`, `0x0010`, `0x0011` |             12 |
| `0x0006`   |        `0xA0` | `0x00A0 / TedSensor1`   | `0x0021`, `0x00A0`           |              8 |

第二筆 SEL 從 `0x0021` 繼續, 並在 `0x00A0` 找到 `TedSensor1`。雖然該 response 的
`nextRecordId` 是十進位 `256`（`0x0100`）, ipmitool 已找到目標, 所以沒有繼續讀 FRU SDR。

本次精確呼叫次數為:

| function                   |   次數 | 說明                            |
| -------------------------- | -----: | ------------------------------- |
| `ipmiStorageGetSelInfo()`  |      1 | 回報 2 筆 SEL                   |
| `getSELEntry()`            |      2 | 每筆 SEL 一次                   |
| `ipmiAppGetDeviceId()`     |      1 | 第一次 SDR lookup 時初始化      |
| `ipmiGetRepositoryInfo()`  |      1 | 回報 10 筆 SDR                  |
| `ipmiSensorReserveSdr()`   |      1 | 建立 SDR reservation            |
| `ipmiSensorGetSdr()`       |     20 | 5 筆 Full Sensor SDR, 每筆 4 次 |
| **`IPMISEL` handler 合計** | **26** | `1 + 2 + 1 + 1 + 1 + 20`        |

因此本次 `N = 2`, `Q = 20`, 套用 `N + Q + 4` 後總數是 `26`。

## `-v` / `-vvv` 的注意事項

目前的 ipmitool 1.8.13 在執行 `ipmitool sel elist` 時, 如果加上 `-v` or `-vvv` 參數的話是不會執行
`Get SDR` 的, 所以如果要追蹤 code 流程的話不要加上 `-v` or `-vvv`, 而是在 service 端加上 log 紀錄。

不確定有沒有更好的辦法, 目前先這樣。

## 相關程式碼

- static YAML build option: [`meson.options`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/meson.options#L154)
- static sensor code generator: [`scripts/meson.build`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/scripts/meson.build#L4)
- SEL cache 與 SEL handlers: [`storagehandler.cpp`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/storagehandler.cpp#L186)
- SEL logging object conversion: [`selutility.cpp`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/selutility.cpp#L334)
- static SDR handlers: [`sensorhandler.cpp`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/sensorhandler.cpp#L1093)
- Get Device ID handler: [`apphandler.cpp`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/apphandler.cpp#L621)
- 共用 request dispatcher: [`ipmid-new.cpp`](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/ipmid-new.cpp#L241)
- ipmitool `sel` client flow: [`ipmi_sel.c`（recipe SRCREV）](https://codeberg.org/ipmitool/ipmitool/src/commit/bf774149ae7f74c12164a5b021b23520c5ca4016/lib/ipmi_sel.c#L2256)
- ipmitool SDR iterator/cache: [`ipmi_sdr.c`（recipe SRCREV）](https://codeberg.org/ipmitool/ipmitool/src/commit/bf774149ae7f74c12164a5b021b23520c5ca4016/lib/ipmi_sdr.c#L2947)
