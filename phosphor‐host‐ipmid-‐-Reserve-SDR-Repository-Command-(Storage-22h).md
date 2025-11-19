## Command 解析
```bash
root@evb-ast2600:~# ipmitool raw 0x04 0x022
 01 00
```
根據 [IPMI v2.0](https://www.intel.la/content/dam/www/public/us/en/documents/specification-updates/ipmi-intelligent-platform-mgt-interface-spec-2nd-gen-v2-0-spec-update.pdf) `Table 33-5, Reserve SDR Repository Command`
![image](https://github.com/user-attachments/assets/f861d402-c1ba-485d-b576-614ebf9eaae8)

Note:
- byte 2:3: Reservation ID, 固定為 `1`.

## Source Code 解析
Command register: [storagehandler.cpp#L919](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/storagehandler.cpp#L919)
```cpp
// <Get Repository Info>
    // <Reserve SDR Repository>
    ipmi::registerHandler(ipmi::prioOpenBmcBase, ipmi::netFnStorage,
                          ipmi::storage::cmdReserveSdrRepository,
                          ipmi::Privilege::User, ipmiSensorReserveSdr);
```
- netFnStorage = 0x0A [api-types.hpp@L351](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/include/ipmid/api-types.hpp@L351)
- cmdReserveSdrRepository = 0x22; [api-types.hpp#L225](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/include/ipmid/api-types.hpp#L225)

定義在 [sensorhandler.hpp#L81](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/sensorhandler.hpp), 實作在 [sensorhandler.cpp#L1069](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/sensorhandler.cpp#L1069)
```cpp
/** @brief implements the reserve SDR command
 *  @returns IPMI completion code plus response data
 *   - reservationID - reservation ID
 */
ipmi::RspType<uint16_t> ipmiSensorReserveSdr()
{
    // A constant reservation ID is okay until we implement add/remove SDR.
    constexpr uint16_t reservationID = 1;

    return ipmi::responseSuccess(reservationID);
}
```
就返回 `1` 而已

- [SDR常用命令和ipmitool sdr elist command](https://blog.csdn.net/m0_52755059/article/details/142028326)