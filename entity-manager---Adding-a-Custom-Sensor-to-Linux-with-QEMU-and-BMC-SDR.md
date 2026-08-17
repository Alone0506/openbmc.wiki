這篇文說明如何寫 linux kernel sensor driver 來定義一個叫做 `c8763` 的溫度 sensor 並透過 QEMU 模擬讀取狀態, 最後顯示於 BMC 的 SDR

`c8763` 溫度 sensor 規格如下:

- 全名: Kirito C8763 I2C temperature sensor
- 讀取唯一的 register: 0x02 來取得溫度
- 溫度資料為 2 bytes, MSB first, Q8.8 format (類似 tmp105)
- 只能讀取 register, 不能設定 register

Linux 設定如下:

- 在 bus: 9, address: 0x22, 新增一個 `c8763` 溫度 sensor

BMC 設定如下:

- 新增名為 `C8763_Temp` 的 `C8763` 類型的溫度 sensor
- `C8763_Temp` 設定:
  - Bus: 9
  - Address: 0x22
  - Max Value: 127
  - Min Value: -128
  - PollRate: 0.5
  - Threshold:
    - Warning High: 70
    - Critical High: 85
  - Type: C8763
- Sensor ID: 0x30

code: [commit: 4cb960f](https://github.com/Alone0506/openbmc/commit/4cb960f19341e2e1f74fec7575cfa9a646be12d2)

## 1. Linux kernel (OS 底層)

code: [0003-add-Kirito-C8763-temperature-sensor-driver-and-devic.patch](../meta-ted/recipes-kernel/linux/linux-aspeed/0003-add-Kirito-C8763-temperature-sensor-driver-and-devic.patch)

在用 QEMU 進行模擬之前, 需要先宣告新的溫度 sensor, 寫完 driver 後 QEMU 的模擬比較好寫.

新增一個新的溫度 sensor, 需要修改/新增以下檔案:

- Documentation/devicetree/bindings/hwmon/kirito,c8763.yaml  
  描述這顆 sensor 的規格, 包含全名、可使用的 register、register 使用方式、dts example...等
- Documentation/devicetree/bindings/vendor-prefixes.yaml  
  新增支援廠商(Kirito)
- MAINTAINERS  
  新增 maintainers (維護者的email、維護的檔案...等)
- drivers/hwmon/Kconfig  
  建立 `CONFIG_SENSORS_C8763` 選項, 讓使用者自由選擇是否編譯 `c8763` 溫度 sensor.
- drivers/hwmon/Makefile  
  根據 `CONFIG_SENSORS_C8763` 選項的結果, 決定是否編譯 `c8763.c` 成 `c8763.o` 放入 kernel
- drivers/hwmon/c8763.c  
  定義了 sensor 怎麼讀、溫度計算方式與回傳格式 (例如回傳到 sysfs 中單位需要轉成 mili-celsus, 所以結果要乘上1000).
- arch/arm/boot/dts/aspeed/aspeed-ast2600-evb.dts  
  在 bus: 9, address: 0x22, 新增一個 `c8763` 溫度 sensor

`c8763` kernel driver source code 參考了 `tmp105` 使用了 `regmap` 來宣告讀取模式.  
`regmap` reference:

- https://hackerbikepacker.com/linux-drivers-regmap
- https://wiki.lckfb.com/zh-hans/linux-docs/linux-driver-related-subsystems/i2c-subsystem/regmap.html
- https://www.51cto.com/article/839180.html

## 2. QEMU (硬體)

code: [0003-add-C8763-temperature-sensor-support.patch](../meta-ted/recipes-devtools/qemu/qemu-system-native/0003-add-C8763-temperature-sensor-support.patch)

為了讓 QEMU 支援這個新的 sensor, 需要修改/新增以下檔案:

- hw/arm/Kconfig  
  在 aspeed 平台中新增 `C8763` 選項
- hw/sensor/Kconfig  
  新增 `CONFIG_C8763` 選項
- hw/sensor/meson.build
  依 `CONFIG_C8763` 選項決定是否編譯 `c8763.c`
- hw/arm/aspeed_ast2600_evb.c  
  跟著 linux dts 中的設定, 在 bus: 9, address: 0x22 中新增 `c8763.h` 定義的 `TYPE_C8763`
  sensor, 並模擬輸出為 `42500` (42.5度)
- hw/sensor/c8763.c
  模擬 `c8763` 的硬體行為, 這裡 Linux 為 i2c master, qemu 為 i2c slave, qemu 會接收 Linux 的指
  令, 根據這檔案的內容回傳對應的資料, 例如在 `hw/arm/aspeed_ast2600_evb.c` 中將輸出定為 42.5 度,
  那 `c8763.c` 就會回傳 0x2A80 (42.5 x 1000 / 256), 讓 Linux 讀回去後可以轉
  成 42500 (0x2A80 / 256 x 1000, 42.5 度) 後顯示於 sysfs 中.
- include/hw/sensor/c8763.h
  定義 `TYPE_C8763` 讓 `hw/arm/aspeed_ast2600_evb.c` 使用

c8763.c function 解讀

- C8763 怎麼被 QEMU 認識的

```mermaid
flowchart TD

    A[QEMU 啟動]
    --> B["type_init(c8763_register_types)"]

    B --> C[c8763_register_types]

    C --> D["type_register_static(&c8763_info)"]

    D --> E["QEMU 註冊 TYPE_C8763"]

    E --> F[c8763_class_init]

    E --> G[c8763_initfn]

    F --> H["設定 I2C callback"]

    H --> H1["event = c8763_event"]
    H --> H2["recv = c8763_rx"]
    H --> H3["send = c8763_tx"]
    H --> H4["realize = c8763_realize"]
    H --> H5["vmsd = vmstate_c8763"]

    G --> I["建立 temperature QOM property"]
```

- Linux 發送要讀取哪個 register

```text
Linux
  │
  │ Write 0x02
  ▼
QEMU I2C
  │
  ▼
c8763_tx()
```

- Linux 讀取 register 資料

```text
c8763_event()
       │
       │ 發現 Linux 準備 Read
       ▼
c8763_read()
       │
       │ 先準備資料
       ▼
s->buf[]
       │
       │ Linux 真正讀 byte
       ▼
c8763_rx()
```

- QEMU 設定初始溫度

```c
aspeed_ast2600_evb.c 中設定初始溫度時:
dev = DEVICE(i2c_slave_create_simple(aspeed_i2c_get_bus(&soc->i2c, 9),
                                      TYPE_C8763, 0x22));
object_property_set_int(OBJECT(dev), "temperature", 42500, &error_abort);
```

會呼叫

```text
c8763_set_temperature()
```

<img width="1024" height="1536" alt="c8763 diagram" src="https://github.com/user-attachments/assets/13495267-e92f-4328-b7b3-13c2f677f202" />

## 3. BMC (OS 上層)

### 3.1 linux_aspeed

- meta-ted/recipes-kernel/linux/linux-aspeed/c8763.cfg
  定義 `CONFIG_SENSORS_C8763=y` 讓 c8763 這個 driver 加入 kernel

### 3.2 entity-manager

- meta-ted/recipes-phosphor/configuration/entity-manager/configurations/ted/ted.json  
  根據上文提到的設定新增 `C8763_Temp`
- meta-ted/recipes-phosphor/configuration/entity-manager/schemas/legacy.json  
  新增 `C8763` Type

### 3.3 dbus-sensors (hwmontempsensor)

- meta-ted/recipes-phosphor/sensors/dbus-sensors/src/hwmon-temp/HwmonTempMain.cpp  
  新增 `C8763` 的 i2c sensor

### 3.4 phosphor-ipmi-host (yaml file)

- meta-ted/recipes-phosphor/configuration/ted-yaml-config/ted-ipmi-sensors-static.yaml  
  新增 `C8763_Temp` sensor, sensor ID: 0x30
