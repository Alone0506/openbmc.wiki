當呼叫 ipmitool sdr elist 時, ipmitool 會呼叫各種 ipmitool raw command 來取得 sdr information, 順序如下:

## 1. Spec: 33.9 Get SDR Repository Info

- IPMI NetFn: Storage (0x0A)
- IPMI CMD: cmdGetSdrRepositoryInfo (0x20)
- Code: [ipmiGetRepositoryInfo](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/storagehandler.cpp#L914)

[IPMI spec V2.0 Page.465](https://www.intel.com.tw/content/dam/www/public/us/en/documents/product-briefs/ipmi-second-gen-interface-spec-v2-rev1-1.pdf#page=465)  
<img width="792" height="558" alt="image" src="https://github.com/user-attachments/assets/2eafc69b-455f-4cd3-b099-c9fe6df7a298" />

## 2. Spec: 33.11 Reserve SDR Repository Command

- IPMI NetFn: Storage (0x0A)
- IPMI CMD: cmdReserveSdrRepository (0x22)
- Code: [ipmiSensorReserveSdr](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/sensorhandler.cpp#L1631)

[IPMI spec V2.0 Page.465](https://www.intel.com.tw/content/dam/www/public/us/en/documents/product-briefs/ipmi-second-gen-interface-spec-v2-rev1-1.pdf#page=467)  
<img width="787" height="163" alt="image" src="https://github.com/user-attachments/assets/8de2fc71-4fc3-4307-97ff-b29f1b0078fe" />

## 3. Spec: 33.12 Get SDR Command

- IPMI NetFn: Storage (0x0A)
- IPMI CMD: cmdGetSdr (0x23)
- Code: [ipmiSensorGetSdr](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/sensorhandler.cpp#L1651)

[IPMI spec V2.0 Page.465](https://www.intel.com.tw/content/dam/www/public/us/en/documents/product-briefs/ipmi-second-gen-interface-spec-v2-rev1-1.pdf#page=468)  
<img width="800" height="350" alt="image" src="https://github.com/user-attachments/assets/64ac0561-4e1b-4bfb-a398-ab6e9cda4dd1" />

## 4. Spec: 35.14 Get Sensor Reading Command

- IPMI NetFn: Sensor (0x04)
- IPMI CMD: cmdGetSensorReading (0x2D)
- Code: [ipmiSensorGetSensorReading](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/sensorhandler.cpp#L1626)

[IPMI spec V2.0 Page.465](https://www.intel.com.tw/content/dam/www/public/us/en/documents/product-briefs/ipmi-second-gen-interface-spec-v2-rev1-1.pdf#page=493)  
<img width="492" height="706" alt="image" src="https://github.com/user-attachments/assets/93e6fcb6-bd59-44e8-8a7c-87ccf1eb5fd0" />

## 5. Spec: 35.13 Get Sensor Event Status Command

- IPMI NetFn: Sensor (0x04)
- IPMI CMD: cmdGetSensorEventStatus (0x2b)
- Code: None (目前沒有實作)

[IPMI spec V2.0 Page.465](https://www.intel.com.tw/content/dam/www/public/us/en/documents/product-briefs/ipmi-second-gen-interface-spec-v2-rev1-1.pdf#page=489)  
<img width="921" height="485" alt="image" src="https://github.com/user-attachments/assets/3c34c379-0584-44d5-b3da-4ed3e0480092" />

## 6. Spec: 35.11 Get Sensor Event Enable Command

- IPMI NetFn: Sensor (0x04)
- IPMI CMD: cmdGetSensorEventEnable (0x29)
- Code: [ipmiSenGetSensorEventEnable](../meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/sensorhandler.cpp#L1656)

[IPMI spec V2.0 Page.465](https://www.intel.com.tw/content/dam/www/public/us/en/documents/product-briefs/ipmi-second-gen-interface-spec-v2-rev1-1.pdf#page=486)  
<img width="490" height="690" alt="image" src="https://github.com/user-attachments/assets/f00a6db4-f4fd-47d9-966b-7e60ea8c5d2a" />  
<img width="619" height="619" alt="image" src="https://github.com/user-attachments/assets/2001c655-b9a6-4f79-ad0c-f56bfeef6fd9" />

## 分析 ipmitool sdr elist -vvv

以下將 [sensor yaml](../meta-ted/recipes-phosphor/configuration/ted-yaml-config/ted-ipmi-sensors-static.yaml) 減到剩下一個 sensor 並將該 sensor 模擬成 75 度觸發 warning high後呼叫 `ipmitool sdr elist -vvv`.

```bash
root@evb-ast2600:~# ipmitool sdr elist -vvv
------------- 前置 probe -------------
ipmitool version 1.8.19

Loading IANA PEN Registry...
Running Get PICMG Properties my_addr 0x20, transit 0, target 0
Error response 0xc1 from Get PICMG Properties
Running Get VSO Capabilities my_addr 0x20, transit 0, target 0
Invalid completion code received: Invalid command
Acquire IPMB address
Discovered IPMB address 0x0
Interface address: my_addr 0x20 transit 0:0 target 0x20:0 ipmb_target 0

------------- step 1. 33.9 Get SDR Repository Info -------------
Querying SDR for sensor list
SDR free space: 65535
SDR records   : 6
------------- step 2. 33.11 Reserve SDR Repository Command -------------
SDR reservation ID 0001
------------- step 3. 33.12 Get SDR Command -------------
SDR record ID   : 0x0000
SDR record type : 0x01
SDR record next : 0x0100
SDR record bytes: 59
Getting 23 bytes from SDR at offset 5
Getting 23 bytes from SDR at offset 28
Getting 13 bytes from SDR at offset 51
SDR record ID   : 0x0020
Sensor ID              : TedSensor1 (0x20)
 Entity ID             : 55.1 (Air Inlet)
 Sensor Type (Threshold)  : Temperature (0x01)
------------- step 4. 35.14 Get Sensor Reading Command -------------
 Sensor Reading        : 74.800 (+/- 0) degrees C
 Status                : Upper Non-Critical
------------- step 3. 33.12 Get SDR Command -------------
 Positive Hysteresis   : Unspecified
 Negative Hysteresis   : Unspecified
 Minimum sensor range  : Unspecified
 Maximum sensor range  : Unspecified
 Event Message Control : Per-threshold
 Readable Thresholds   : No Thresholds
 Settable Thresholds   : No Thresholds
------------- step 5. 35.13 Get Sensor Event Status Command -------------
Error reading event status for sensor #20: Invalid command
------------- step 6. 35.11 Get Sensor Event Enable Command -------------
 Assertions Enabled    : unc- unc+ ucr- ucr+
 Deassertions Enabled  : unc- unc+ ucr- ucr+
```

分解後可以看到除了開頭是 `ipmitool` 前置的 probe 外, 其他都可以對應到 step 1. ~ step 6. 另外可以觀察到 step 3. 會呼叫多次來分段取得 sdr 資訊.
