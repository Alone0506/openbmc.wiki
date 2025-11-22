## 1. Add External Sensor
參考內容: [ted.json](meta-ted/recipes-phosphor/configuration/entity-manager/configurations/ted/ted.json), 可配合底下的 `Reference` 看.
```json
{
    "Exposes": [
        {
            "Name": "TedTemp",
            "Units": "DegreesC",
            "MinValue": -16.0,
            "MaxValue": 111.5,
            "Timeout": 4.0,
            "Thresholds": [
                {
                    "Direction": "greater than",
                    "Name": "upper critical",
                    "Severity": 1,
                    "Value": 100
                },
                {
                    "Direction": "greater than",
                    "Name": "upper non critical",
                    "Severity": 0,
                    "Value": 95
                },
                {
                    "Direction": "less than",
                    "Name": "lower non critical",
                    "Severity": 0,
                    "Value": 5
                },
                {
                    "Direction": "less than",
                    "Name": "lower critical",
                    "Severity": 1,
                    "Value": 0
                }
            ],
            "Type": "ExternalSensor"
        }
    ],
    "Name": "Ted",
    "Probe": "TRUE",
    "Type": "Board"
}
```

## 2. Run sh
```bash
cd meta-ted/recipes-phosphor/configuration/entity-manager
sh ./scripts/generate_config_list.sh
```
like
```bash
ted@TedHomePC:~/openbmc/meta-ted/recipes-phosphor/configuration/entity-manager$ sh ./scripts/generate_config_list.sh
```
then meson build in `configurations` folder will be edited automatically.

## Result
```bash
root@evb-ast2600:~# busctl tree xyz.openbmc_project.EntityManager
`- /xyz
  `- /xyz/openbmc_project
    |- /xyz/openbmc_project/EntityManager
    `- /xyz/openbmc_project/inventory
      `- /xyz/openbmc_project/inventory/system
        `- /xyz/openbmc_project/inventory/system/board
          `- /xyz/openbmc_project/inventory/system/board/Ted_Board
            `- /xyz/openbmc_project/inventory/system/board/Ted_Board/TedTemp

root@evb-ast2600:~# busctl introspect xyz.openbmc_project.EntityManager /xyz/openbmc_project/inventory/system/board/Ted_Board/TedTemp
NAME                                                         TYPE      SIGNATURE RESULT/VALUE         FLAGS
org.freedesktop.DBus.Introspectable                          interface -         -                    -
.Introspect                                                  method    -         s                    -
org.freedesktop.DBus.Peer                                    interface -         -                    -
.GetMachineId                                                method    -         s                    -
.Ping                                                        method    -         -                    -
org.freedesktop.DBus.Properties                              interface -         -                    -
.Get                                                         method    ss        v                    -
.GetAll                                                      method    s         a{sv}                -
.Set                                                         method    ssv       -                    -
.PropertiesChanged                                           signal    sa{sv}as  -                    -
xyz.openbmc_project.Configuration.ExternalSensor             interface -         -                    -
.MaxValue                                                    property  d         111.5                emits-change
.MinValue                                                    property  d         -16                  emits-change
.Name                                                        property  s         "TedTemp"            emits-change
.Timeout                                                     property  d         4                    emits-change
.Type                                                        property  s         "ExternalSensor"     emits-change
.Units                                                       property  s         "DegreesC"           emits-change
xyz.openbmc_project.Configuration.ExternalSensor.Thresholds0 interface -         -                    -
.Delete                                                      method    -         -                    -
.Direction                                                   property  s         "greater than"       emits-change
.Name                                                        property  s         "upper critical"     emits-change
.Severity                                                    property  d         1                    emits-change
.Value                                                       property  d         100                  emits-change
xyz.openbmc_project.Configuration.ExternalSensor.Thresholds1 interface -         -                    -
.Delete                                                      method    -         -                    -
.Direction                                                   property  s         "greater than"       emits-change
.Name                                                        property  s         "upper non critical" emits-change
.Severity                                                    property  d         0                    emits-change
.Value                                                       property  d         95                   emits-change
xyz.openbmc_project.Configuration.ExternalSensor.Thresholds2 interface -         -                    -
.Delete                                                      method    -         -                    -
.Direction                                                   property  s         "less than"          emits-change
.Name                                                        property  s         "lower non critical" emits-change
.Severity                                                    property  d         0                    emits-change
.Value                                                       property  d         5                    emits-change
xyz.openbmc_project.Configuration.ExternalSensor.Thresholds3 interface -         -                    -
.Delete                                                      method    -         -                    -
.Direction                                                   property  s         "less than"          emits-change
.Name                                                        property  s         "lower critical"     emits-change
.Severity                                                    property  d         1                    emits-change
.Value                                                       property  d         0                    emits-change
root@evb-ast2600:~# busctl | grep external
:1.51                                                  385 externalsensor  root             :1.51         xyz.openbmc_project.externalsensor.service          -       -
xyz.openbmc_project.ExternalSensor                     385 externalsensor  root             :1.51         xyz.openbmc_project.externalsensor.service          -       -

root@evb-ast2600:~# busctl tree xyz.openbmc_project.ExternalSensor
`- /xyz
  `- /xyz/openbmc_project
    `- /xyz/openbmc_project/sensors
      `- /xyz/openbmc_project/sensors/temperature
        `- /xyz/openbmc_project/sensors/temperature/TedTemp

root@evb-ast2600:~# busctl introspect xyz.openbmc_project.ExternalSensor /xyz/openbmc_project/sensors/temperature/TedTemp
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
.Associations                                         property  a(sss)    1 "chassis" "all_sensors" "/xyz/openb... emits-change
xyz.openbmc_project.Sensor.Threshold.Critical         interface -         -                                        -
.CriticalAlarmHigh                                    property  b         false                                    emits-change
.CriticalAlarmLow                                     property  b         false                                    emits-change
.CriticalHigh                                         property  d         100                                      emits-change writable
.CriticalLow                                          property  d         0                                        emits-change writable
xyz.openbmc_project.Sensor.Threshold.Warning          interface -         -                                        -
.WarningAlarmHigh                                     property  b         false                                    emits-change
.WarningAlarmLow                                      property  b         false                                    emits-change
.WarningHigh                                          property  d         95                                       emits-change writable
.WarningLow                                           property  d         5                                        emits-change writable
xyz.openbmc_project.Sensor.Value                      interface -         -                                        -
.MaxValue                                             property  d         111.5                                    emits-change
.MinValue                                             property  d         -16                                      emits-change
.Unit                                                 property  s         "DegreesC"                               emits-change
.Value                                                property  d         nan                                      emits-change writable
xyz.openbmc_project.Sensor.ValueMutability            interface -         -                                        -
.Mutable                                              property  b         true                                     emits-change
xyz.openbmc_project.State.Decorator.Availability      interface -         -                                        -
.Available                                            property  b         true                                     emits-change writable
xyz.openbmc_project.State.Decorator.OperationalStatus interface -         -                                        -
.Functional                                           property  b         true                                     emits-change
```
但這時候 `ipmitool sdr elist` 不會出現自定義的 `sensor`, 需要自己加入.

## Reference
- [openbmc 之 entity-manager 是如何工作的](https://blog.xzr.moe/archives/489/)
- [ExternalSensor in dbus-sensors](https://github.com/openbmc/docs/blob/master/designs/external-sensor.md)