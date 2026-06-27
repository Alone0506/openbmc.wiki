# 用 QEMU 建立 SMBus / AT24 EEPROM，並讓 OpenBMC FruDevice 解析 FRU

這次的目標是在 QEMU 的 `ast2600-evb` machine 上，於 I2C bus 6 模擬兩顆 EEPROM

- `0x50`: QEMU `smbus-eeprom`
- `0x54`: QEMU `at24c-eeprom`，模擬 Atmel `24C64`

最後讓 `FruDevice` 可以解析 EEPROM 中的 FRU 資訊：

相關 patch：

- [QEMU EEPROM patch](/media/g2/openbmc/meta-ted/recipes-devtools/qemu/qemu/0002-add-EEPROM-support-for-smbus-and-at24c-on-bus-6.patch)
- [DTS AT24 patch](/media/g2/openbmc/meta-ted/recipes-kernel/linux/linux-aspeed/0002-add-EEPROM-support-for-Atmel-24C64-on-I2C6.patch)

## QEMU

QEMU patch 在 `hw/arm/aspeed_ast2600_evb.c` 裡加入 FRU binary：

```c
static const uint8_t ted_bmc_fruid[] = {
    0x01, 0x00, 0x00, 0x00, 0x01, 0x00, 0x00, 0xFE,
    0x01, 0x05, 0x00,
    0xC3, 0x54, 0x65, 0x64,
    0xCB, 0x4D, 0x79, 0x20, 0x50, 0x72, 0x65, 0x63, 0x69, 0x6F, 0x75, 0x73,
    ...
};
```

這段 FRU 內容會被 FruDevice 解析成：

```text
PRODUCT_MANUFACTURER  = Ted
PRODUCT_PRODUCT_NAME  = My Precious
PRODUCT_VERSION       = 1.0
PRODUCT_SERIAL_NUMBER = TASK
PRODUCT_LANGUAGE_CODE = 0
```

FRU 格式可以參照 [Platform Management FRU Information
Storage Definition v1.0](https://www.intel.com/content/dam/www/public/us/en/documents/specification-updates/ipmi-platform-mgt-fru-info-storage-def-v1-0-rev-1-3-spec-update.pdf)

FRU 介紹: [[BMC][IPMI] 快速理解 FRU 和 VPD](https://iris123321.blogspot.com/2020/03/bmcipmi-fru-format.html)

QEMU 建立 EEPROM 的核心程式碼如下：

```c
uint8_t *eeprom_buf = g_malloc0(256);
memcpy(eeprom_buf, ted_bmc_fruid, ted_bmc_fruid_len);

smbus_eeprom_init_one(aspeed_i2c_get_bus(&soc->i2c, 6), 0x50,
                      eeprom_buf);

at24c_eeprom_init_rom(aspeed_i2c_get_bus(&soc->i2c, 6), 0x54, 8 * KiB,
                      ted_bmc_fruid, ted_bmc_fruid_len);
```

參數意思：

- `aspeed_i2c_get_bus(&soc->i2c, 6)`: 取得 AST2600 的 I2C bus 6。
- `0x50`: 第一顆 SMBus EEPROM 的 I2C slave address。
- `eeprom_buf`: SMBus EEPROM 的初始資料。QEMU `smbus-eeprom` 固定是 256 bytes，所以 patch 用 `g_malloc0(256)`。
- `0x54`: 第二顆 AT24C EEPROM 的 I2C slave address。
- `8 * KiB`: AT24C EEPROM 大小。`24C64` 是 64 Kbit，也就是 8192 bytes。
- `ted_bmc_fruid`: 寫入 EEPROM 起始位置的 FRU binary。
- `ted_bmc_fruid_len`: FRU binary 長度。

啟動 QEMU 後，bus 6 可以看到兩個 address：

```sh
root@evb-ast2600:~# i2cdetect -y 6
50: 50 -- -- -- 54 -- -- -- -- -- -- -- -- -- -- --
```

注意：`i2cdetect` 顯示的是十六進位 address，但 D-Bus property 顯示十進位，所以：

```text
0x50 = 80
0x54 = 84
```

若只在 QEMU 建立 `at24c-eeprom`，但沒有在 DTS 宣告 `at24` driver，Linux 只知道 bus 上有裝置回應，卻不會 bind kernel `at24` driver，也就不會產生 sysfs EEPROM 檔案：

```text
/sys/bus/i2c/devices/6-0054/eeprom   不存在
```

這時 FruDevice 看到的狀態會像這樣：

```sh
busctl tree xyz.openbmc_project.FruDevice

/xyz/openbmc_project/FruDevice
  |- /xyz/openbmc_project/FruDevice/6_80
  |- /xyz/openbmc_project/FruDevice/6_84
  `- /xyz/openbmc_project/FruDevice/My_Precious
```

`6_84` 只有 generic I2C device interface：

```text
xyz.openbmc_project.Inventory.Item.I2CDevice
.Bus     = 6
.Address = 84
```

也就是說，FruDevice 知道 bus 6 address 0x54 有東西，但沒有成功把它解析成 `xyz.openbmc_project.FruDevice`，所以不會看到 `PRODUCT_MANUFACTURER`、`PRODUCT_PRODUCT_NAME` 等 FRU 欄位。

## DTS

要讓 0x54 這顆 AT24 被 kernel driver 管理，需要在 DTS 的 `&i2c6` 加上 EEPROM node：

```dts
&i2c6 {
    status = "okay";

    eeprom@54 {
        compatible = "atmel,24c64";
        reg = <0x54>;
        pagesize = <32>;
    };
};
```

參數意思：

- `eeprom@54`: device tree node 名稱，`54` 對應 I2C address。
- `compatible = "atmel,24c64"`: 告訴 kernel 使用 AT24 family driver，容量是 24C64，也就是 8 KiB。
- `reg = <0x54>`: 實際 I2C slave address。
- `pagesize = <32>`: EEPROM write page size。AT24 binding 說這會影響寫入分頁，設錯可能導致寫入資料錯亂。

加上 DTS 後，kernel 會 bind `at24` driver，sysfs 會出現：

```sh
root@evb-ast2600:~# ls -l /sys/bus/i2c/devices/6-0054/eeprom
-rw------- 1 root root 8192 ... /sys/bus/i2c/devices/6-0054/eeprom
```

hexdump 可以看到 QEMU 塞進去的 FRU：

```sh
hexdump -C /sys/bus/i2c/devices/6-0054/eeprom
00000000  01 00 00 00 01 00 00 fe  01 05 00 c3 54 65 64 cb  |............Ted.|
00000010  4d 79 20 50 72 65 63 69  6f 75 73 c0 c3 31 2e 30  |My Precious..1.0|
00000020  c4 54 41 53 4b c0 c0 c1  00 00 00 00 00 00 00 00  |.TASK...........|
00000030  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00002000
```

這時 FruDevice 會多解析出 0x54 的 FRU：

```sh
busctl tree xyz.openbmc_project.FruDevice

/xyz/openbmc_project/FruDevice
  |- /xyz/openbmc_project/FruDevice/6_80
  |- /xyz/openbmc_project/FruDevice/My_Precious
  `- /xyz/openbmc_project/FruDevice/My_Precious_0
```

`My_Precious_0` 對應 bus 6 address 0x54：

```text
xyz.openbmc_project.FruDevice
.ADDRESS                 = 84
.BUS                     = 6
.PRODUCT_MANUFACTURER    = "Ted"
.PRODUCT_PRODUCT_NAME    = "My Precious"
.PRODUCT_SERIAL_NUMBER   = "TASK"
.PRODUCT_VERSION         = "1.0"
```

`My_Precious_0` 會加 `_0` 是因為 0x50 和 0x54 裡面放了同一份 FRU，product name 都是 `My Precious`。FruDevice 用 FRU 內容裡的 product name 建 D-Bus object path，遇到同名時就自動加 suffix。

至於為什麼在 DTS bind `at24` 後 `6_84` 就不見了，只剩下 `6_80` 呢?
```text
busctl tree xyz.openbmc_project.FruDevice

/xyz/openbmc_project/FruDevice
  |- /xyz/openbmc_project/FruDevice/6_80
  |- /xyz/openbmc_project/FruDevice/My_Precious
  `- /xyz/openbmc_project/FruDevice/My_Precious_0
```
是因為 FruDevice 會先從:
```text
/sys/bus/i2c/devices/6-0054/eeprom
```
讀它，並把 `0x54` 放進 skip list，後面的 raw I2C probe 就不會再建立 `6_84`。  
所以可以理解成:
```text
6_80          = bus 6 addr 0x50 的 I2C probe object
My_Precious   = bus 6 addr 0x50 解析成功的 FRU object
My_Precious_0 = bus 6 addr 0x54 解析成功的 FRU object
```

## 結論

總結來說，QEMU patch 負責「在 bus 6 上放兩顆會回應的 EEPROM」，DTS patch 負責「讓 Linux 把 0x54 這顆 AT24C64 bind 到 `at24` driver」。沒有 DTS 時，FruDevice 只能看到 `/6_84` 這種 generic I2CDevice；加了 DTS 後，`/sys/bus/i2c/devices/6-0054/eeprom` 出現，FruDevice 才能穩定讀出並解析成完整 FRU object。
