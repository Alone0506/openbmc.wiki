## Command 解析
```bash
root@evb-ast2600:~# ipmitool sdr info
SDR Version                         : 0x51
Record Count                        : 76
Free Space                          : unspecified
Most recent Addition                : NA
Most recent Erase                   : NA
SDR overflow                        : no
SDR Repository Update Support       : unspecified
Delete SDR supported                : no
Partial Add SDR supported           : no
Reserve SDR repository supported    : no
SDR Repository Alloc info supported : no

root@evb-ast2600:~# ipmitool raw 0x0A 0x20
 51 4c 00 ff ff 00 00 00 00 00 00 00 00 00
```
根據 IPMI v2.0 `Table 33-3, Get SDR Repository Info Command`
![image](https://github.com/user-attachments/assets/f93271dc-29c1-4185-9412-ad7cc61174f0)

Note:
- byte 2: SDR Version, 固定為 `51h`, Based on IPMI Spec v2.0 rev 1.1
- byte 3:4: 有幾筆 sdr 資料, `4c 00` 代表有 `0x4c (76)` 個
- byte 7:10: 最新添加的時間, `00 00 00 00` 代表 `NA`
- byte 11:14: 最新移除的時間 `00 00 00 00` 代表 `NA`

## Source Code 解析
Command register: [storagehandler.cpp#L914](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/storagehandler.cpp#L914)
```cpp
// <Get Repository Info>
ipmi::registerHandler(ipmi::prioOpenBmcBase, ipmi::netFnStorage,
                        ipmi::storage::cmdGetSdrRepositoryInfo,
                        ipmi::Privilege::User, ipmiGetRepositoryInfo);
```
- netFnStorage = 0x0A [api-types.hpp@L351](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/include/ipmid/api-types.hpp@L351)
- cmdGetSdrRepositoryInfo = 0x20 [api-types.hpp#L223](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/include/ipmid/api-types.hpp#L223)

Command function: [ipmiGetRepositoryInfo](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/storagehandler.cpp#L835)
其中 SDR count:
```cpp
    // Get SDR count. This returns the total number of SDRs in the device.
    const auto& entityRecords =
        ipmi::sensor::EntityInfoMapContainer::getContainer()
            ->getIpmiEntityRecords();
    uint16_t records =
        ipmi::sensor::sensors.size() + frus.size() + entityRecords.size();
```
目前
```bash
Nov 19 06:35:49 evb-ast2600 ipmid[402]: SDR Record count: 76
Nov 19 06:35:49 evb-ast2600 ipmid[402]: ipmi::sensor::sensors size: 71
Nov 19 06:35:49 evb-ast2600 ipmid[402]: frus size: 5
Nov 19 06:35:49 evb-ast2600 ipmid[402]: entityRecords size: 0
```
#### ipmi::sensor::sensors
ipmi::sensor::sensors 來源於

搜尋
```bash
ted@TedPC:/media/g2/openbmc$ find ./build -name "sensor-gen.cpp"
...
./build/tmp/work/armv7ahf-vfpv4d16-openbmc-linux-gnueabi/phosphor-ipmi-host/1.0+git/build/scripts/sensor-gen.cpp
...
```
`sensor-gen.cpp` 有全部的 sensor 定義. 或直接看 [phosphor‐host‐ipmid ‐ Add SDR (external sensor)](https://github.com/Alone0506/openbmc/wiki/phosphor%E2%80%90host%E2%80%90ipmid-%E2%80%90-Add-SDR-(external-sensor)#phosphor-host-ipmidmesonbuild) 內有 `sensor-gen.cpp` 的實際例子.

- frus: TODO
- entityRecords: 不知道 ╮(╯_╰)╭

## Reference
- [SDR常用命令和ipmitool sdr elist command](https://blog.csdn.net/m0_52755059/article/details/142028326)