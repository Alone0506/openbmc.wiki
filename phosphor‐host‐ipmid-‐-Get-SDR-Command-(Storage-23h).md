## Command 解析
```bash
root@evb-ast2600:~# ipmitool sdr elist
BootProgress     | 03h | ok  | 34.1 | 
OperatingSystemS | 05h | ok  | 35.1 | 
AttemptsLeft     | 07h | ok  | 34.2 | 
PowerSupplyRedun | 0Bh | ok  | 34.3 | State Asserted
cpu0_core0       | 12h | ns  | 208.1 | Disabled
cpu0_core1       | 15h | ns  | 208.2 | Disabled
...

root@evb-ast2600:~# ipmitool raw 0x0A 0x22     
 01 00

root@evb-ast2600:~# ipmitool raw 0x0A 0x23 0x01 0x00 0x03 0x00 0x00 0x00
 05 00
```
### Request Data
- byte 1:2: 透過 `Reserve SDR Repository Command` 取得 `Reservation ID`:`0x01 0x00`
- byte 3:4: Record ID of record to Get, `0x03 0x00` 代表取得 `0x0003` 的下一個 Record ID.
- byte 6: FFh 代表 read entire record.
```bash
root@evb-ast2600:~# ipmitool raw 0x0A 0x23 0x01 0x00 0x03 0x00 0x00 0xFF
 05 00 03 00 51 01 3b 20 00 03 22 01 80 00 0f 6f
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 cc 42 6f 6f 74 50 72 6f 67 72 65 73 73 00 00
 00 00
```

### Response Data
- byte 1:2: Record ID for next record, `05 00` 代表下一個 Record ID 是 `0005h`

## Source code 解析
[sensorhandler.cpp#L1319](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/sensorhandler.cpp#L1322)
```cpp
    // <Get SDR>
    ipmi::registerHandler(ipmi::prioOpenBmcBase, ipmi::netFnStorage,
                          ipmi::storage::cmdGetSdr, ipmi::Privilege::User,
                          ipmiSensorGetSdr);
```
- ipmi::netFnStorage = 0x0A [api-types.hpp#L351](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/include/ipmid/api-types.hpp#L351)
- ipmi::storage::cmdGetSdr = 0x23 [api-types.hpp#L226](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/include/ipmid/api-types.hpp#L226)

[ipmiSensorGetSdr](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/sensorhandler.cpp#L1319)
```cpp
auto sensor = ipmi::sensor::sensors.begin();
```
ipmi::sensor::sensors 來自 [sensor_gen.py](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/scripts/sensor_gen.py), 詳情看 [Get SDR Repository Info Command (Storage 20h)](https://github.com/Alone0506/openbmc/wiki/phosphor%E2%80%90host%E2%80%90ipmid-%E2%80%90-Get-SDR-Repository-Info-Command-(Storage-20h))

- 根據 `recordID` 判斷
  - 0 ~ 255: 尋找 ipmi::sensor::sensors 內是否有相同的 `recordID`
  - 256 ~ 511: FRU record
  - 511 ~: Entity Association record

---
*Note*

[meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/sensorhandler.cpp#L31](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/sensorhandler.cpp#L31)
```cpp
namespace ipmi
{
namespace sensor
{
extern const IdInfoMap sensors;
} // namespace sensor
} // namespace ipmi
```
[meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/include/ipmid/types.hpp#L192](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/include/ipmid/types.hpp#L192)
```cpp
// types.hpp#L192
using Id = uint8_t;
using IdInfoMap = std::map<Id, Info>;

...

// types.hpp#L161
struct Info
{
    EntityType entityType;
    EntityInst instance;
    Type sensorType;
    InstancePath sensorPath;
    DbusInterface sensorInterface;
    ReadingType sensorReadingType;
    Multiplier coefficientM;
    OffsetB coefficientB;
    Exponent exponentB;
    ScaledOffset scaledOffset;
    Exponent exponentR;
    bool hasScale;
    Scale scale;
    SensorUnits1 sensorUnits1;
    Unit unit;
    std::function<uint8_t(SetSensorReadingReq&, const Info&)> updateFunc;
#ifndef FEATURE_SENSORS_CACHE
    std::function<GetSensorResponse(const Info&)> getFunc;
#else
    std::function<std::optional<GetSensorResponse>(uint8_t, const Info&,
                                                   const ipmi::PropertyMap&)>
        getFunc;
#endif
    Mutability mutability;
    SensorName sensorName;
    std::function<SensorName(const Info&)> sensorNameFunc;
    DbusInterfaceMap propertyInterfaces;
};
```
---

最後 return `nextRecordId` & `sdrCacheMap[sensorId]`

## Reference
- [SDR常用命令和ipmitool sdr elist command](https://blog.csdn.net/m0_52755059/article/details/142028326)