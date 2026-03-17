Reference:
- [Associations (關聯)](https://github.com/Alone0506/openbmc/wiki/Associations-(%E9%97%9C%E8%81%AF))
- [docs/architecture/object-mapper.md](https://github.com/openbmc/docs/blob/master/architecture/object-mapper.md)
- [采采的生活隨筆 openBMC 的 D-Bus & Object Mapper](https://iris123321.blogspot.com/2022/04/openbmc-dbus.html)

---

如果sensor在建立的時候有建立類似的 Associations:

```bash
"Associations": [
    [
        "chassis",
        "all_sensors",
        "/xyz/openbmc_project/inventory/system/board/Ted_Board"
    ]
]
```
([ted_sensor_config.json](https://github.com/Alone0506/phosphor-ted-sensor/blob/main/ted_sensor_config.json))

則在 `/xyz/openbmc_project/inventory/system/board/Ted_Board` 中會包含 `all_sensors` 屬性.

---
### 1. Get object path

bmcweb 一開始會檢查指定的 subtree (/xyz/openbmc_project/inventory/)中實現
- xyz.openbmc_project.Inventory.Item.Board
- xyz.openbmc_project.Inventory.Item.Chassis

這兩項 interface 的 Object path.
```bash
root@evb-ast2600:~# busctl call xyz.openbmc_project.ObjectMapper /xyz/openbmc_project/object_mapper xyz.openbmc_project.ObjectMapper GetSubTreePaths sias "/xyz/openbmc_project/inventory/" 0 2 xyz.openbmc_project.Inventory.Item.Board xyz.openbmc_project.Inventory.Item.Chassis
as 1 "/xyz/openbmc_project/inventory/system/board/Ted_Board"
```
send:
- s (string): "/xyz/openbmc_project/inventory/"
- i (int32): 0
- as (array[string]): 2 xyz.openbmc_project.Inventory.Item.Board xyz.openbmc_project.Inventory.Item.Chassis

return:
- as (array[string]): 1 "/xyz/openbmc_project/inventory/system/board/Ted_Board"

這裡稱呼取得的 object paths 為 `chassisPaths`, 之後檢查 `chassisPaths` 中的 `chassisPath` 是否包含 web ui 要求的 `chassisId` (ex: Ted_Board), 有的話就檢查這個 `chassisPath` 的 endpoints property (all_sensors):
```bash
root@evb-ast2600:~# busctl get-property xyz.openbmc_project.ObjectMapper /xyz/openbmc_project/inventory/system/board/Ted_Board/all_sensors xyz.openbmc_project.Association endpoints -j
{
        "type" : "as",
        "data" : [
                "/xyz/openbmc_project/sensors/temperature/TedSensor2",
                "/xyz/openbmc_project/sensors/temperature/VirtualTemp2",
                "/xyz/openbmc_project/sensors/temperature/VirtualTemp1",
                "/xyz/openbmc_project/sensors/temperature/ExternalTemp1",
                "/xyz/openbmc_project/sensors/temperature/ExternalTemp2"
        ]
}
```
之後整理後回傳 json file
```bash
ted@TedPC:/media/g2/openbmc$ curl -X GET -sk -u "root:0penBmc" https://localhost:2443/redfish/v1/Chassis/Ted_Board/Sensors | jq
{
  "@odata.id": "/redfish/v1/Chassis/Ted_Board/Sensors",
  "@odata.type": "#SensorCollection.SensorCollection",
  "Description": "Collection of Sensors for this Chassis",
  "Members": [
    {
      "@odata.id": "/redfish/v1/Chassis/Ted_Board/Sensors/temperature_ExternalTemp1"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/Ted_Board/Sensors/temperature_ExternalTemp2"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/Ted_Board/Sensors/temperature_TedSensor2"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/Ted_Board/Sensors/temperature_VirtualTemp1"
    },
    {
      "@odata.id": "/redfish/v1/Chassis/Ted_Board/Sensors/temperature_VirtualTemp2"
    }
  ],
  "Members@odata.count": 5,
  "Name": "Sensors"
}
```

---

### 2. Get sensor information
之後 bmcweb 會針對取得的 object path 發出 Dbus 訊息取得 value 與其他資訊, 然後顯示在 web ui 上.

假設前端發來了 `redfish/v1/Chassis/Ted_Board/Sensors/temperature_TedSensor2` 訊息, 則會分解成:
- chassisId: Ted_Board
- type: temperature
- name: TedSensor2
並組合成 `sensor path: /xyz/openbmc_project/sensors/temperature/TedSensor2`

之後尋找所有包含 "xyz.openbmc_project.Sensor.Value" 這個 interface 的 service name
```bash
root@evb-ast2600:~# busctl call xyz.openbmc_project.ObjectMapper /xyz/openbmc_project/object_mapper xyz.openbmc_project.ObjectMapper GetObject sas /xyz/openbmc_project/sensors/temperature/TedSensor2 1 xyz.openbmc_project.Sensor.Value -j
{
        "type" : "a{sas}",
        "data" : [
                {
                        "xyz.openbmc_project.TedSensor" : [
                                "org.freedesktop.DBus.Introspectable",
                                "org.freedesktop.DBus.Peer",
                                "org.freedesktop.DBus.Properties",
                                "xyz.openbmc_project.Association.Definitions",
                                "xyz.openbmc_project.Sensor.Threshold.Critical",
                                "xyz.openbmc_project.Sensor.Threshold.Warning",
                                "xyz.openbmc_project.Sensor.Value",
                                "xyz.openbmc_project.State.Decorator.Availability"
                        ]
                }
        ]
}
```
找到了 service name: `xyz.openbmc_project.TedSensor`, 之後再次根據 service name & sensor path 呼叫 Dbus 取得所有的 property
```bash
busctl call xyz.openbmc_project.TedSensor /xyz/openbmc_project/sensors/temperature/TedSensor2 org.freedesktop.DBus.Properties GetAll s "" -j
{
        "type" : "a{sv}",
        "data" : [
                {
                        "Associations" : {
                                "type" : "a(sss)",
                                "data" : [
                                        [
                                                "chassis",
                                                "all_sensors",
                                                "/xyz/openbmc_project/inventory/system/board/Ted_Board"
                                        ]
                                ]
                        },
                        "Available" : {
                                "type" : "b",
                                "data" : true
                        },
                        "WarningHigh" : {
                                "type" : "d",
                                "data" : 6.00000000000000000e+01
                        },
                        "WarningLow" : {
                                "type" : "d",
                                "data" : 1.00000000000000000e+01
                        },
                        "WarningAlarmHigh" : {
                                "type" : "b",
                                "data" : false
                        },
                        "WarningAlarmLow" : {
                                "type" : "b",
                                "data" : false
                        },
                        "CriticalHigh" : {
                                "type" : "d",
                                "data" : 8.00000000000000000e+01
                        },
                        "CriticalLow" : {
                                "type" : "d",
                                "data" : 0.00000000000000000e+00
                        },
                        "CriticalAlarmHigh" : {
                                "type" : "b",
                                "data" : false
                        },
                        "CriticalAlarmLow" : {
                                "type" : "b",
                                "data" : false
                        },
                        "Value" : {
                                "type" : "d",
                                "data" : null
                        },
                        "MaxValue" : {
                                "type" : "d",
                                "data" : 1.27000000000000000e+02
                        },
                        "MinValue" : {
                                "type" : "d",
                                "data" : -1.28000000000000000e+02
                        },
                        "Unit" : {
                                "type" : "s",
                                "data" : "xyz.openbmc_project.Sensor.Value.Unit.DegreesC"
                        }
                }
        ]
}
```
之後透過這些資料填 json 然後回傳
```bash
ted@TedPC:/media/g2/openbmc$ curl -X GET -sk -u "root:0penBmc" https://localhost:2443/redfish/v1/Chassis/Ted_Board/Sensors/temperature_TedSensor2 | jq
{
  "@odata.id": "/redfish/v1/Chassis/Ted_Board/Sensors/temperature_TedSensor2",
  "@odata.type": "#Sensor.v1_11_1.Sensor",
  "Id": "temperature_TedSensor2",
  "Name": "TedSensor2",
  "Reading": null,
  "ReadingRangeMax": 127.0,
  "ReadingRangeMin": -128.0,
  "ReadingType": "Temperature",
  "ReadingUnits": "Cel",
  "Status": {
    "Health": "OK",
    "State": "Enabled"
  },
  "Thresholds": {
    "LowerCaution": {
      "Reading": 10.0
    },
    "LowerCritical": {
      "Reading": 0.0
    },
    "UpperCaution": {
      "Reading": 60.0
    },
    "UpperCritical": {
      "Reading": 80.0
    }
  }
}
```
最後顯示於 web ui 上.













```bash
ted@TedPC:/media/g2/openbmc$ curl -X GET -sk -u "root:0penBmc" https://localhost:2443/redfish/v1/Chassis/Ted_Board/Sensors/temperature_TedSensor2 | jq
{
  "@odata.id": "/redfish/v1/Chassis/Ted_Board/Sensors/temperature_TedSensor2",
  "@odata.type": "#Sensor.v1_11_1.Sensor",
  "Id": "temperature_TedSensor2",
  "Name": "TedSensor2",
  "Reading": null,
  "ReadingRangeMax": 127.0,
  "ReadingRangeMin": -128.0,
  "ReadingType": "Temperature",
  "ReadingUnits": "Cel",
  "Status": {
    "Health": "OK",
    "State": "Enabled"
  },
  "Thresholds": {
    "LowerCaution": {
      "Reading": 10.0
    },
    "LowerCritical": {
      "Reading": 0.0
    },
    "UpperCaution": {
      "Reading": 60.0
    },
    "UpperCritical": {
      "Reading": 80.0
    }
  }
}
```