## Summary
Add sensor to SDR.

## 結論
先講結論, 加入 SDR 的話只要在 `meta-ted/recipes-phosphor/configuration/ted-yaml-config/ted-ipmi-sensors-static.yaml` 中加入就可以了, 格式可以參考, [sensor-example.yaml](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/scripts/sensor-example.yaml), 下面說明 Openbmc 的編譯過程.

## ted-yaml-config.bb
將 `ted-ipmi-sensors-static.yaml` 改名為 `ipmi-sensors-static.yaml` 並放到指定位置.
```bb
...
SRC_URI = " file://ted-ipmi-sensors-static.yaml"

...

do_install() {
    install -m 0644 -D ted-ipmi-sensors-static.yaml \
        ${D}${datadir}/${BPN}/ipmi-sensors-static.yaml
}
...
```

## phosphor-ipmi-host_%.bbappend
[phosphor-ipmi-host_%.bbappend](meta-ted/recipes-phosphor/ipmi/phosphor-ipmi-host_%.bbappend) 中指定 sensor-yaml-gen 參數.
```bb
...
DEPENDS:append = " ted-yaml-config"

EXTRA_OEMESON = " -Dsensor-yaml-gen=${STAGING_DIR_HOST}${datadir}/ted-yaml-config/ipmi-sensors-static.yaml"
...
```

## phosphor-host-ipmid/meson.build
[phosphor-host-ipmid/meson.build](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/meson.build), 不需要 meson.options 中的任何參數就會執行 scripts 內的 meson build, 也就是說不管怎樣都會執行 script.
```bash
...
generated_src = []

# Subfolders
...
subdir('scripts')
...
```
[scripts/meson.build](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/scripts/meson.build) 執行 sensor_gen.py 腳本, 將 `sensor-yaml-gen` 參數的檔案透過 `sensor_gen.py` 轉換成 `ipmi::sensors::sensor`
```build
...
sensor_gen = custom_target(
    'sensor-gen',
    output: 'sensor-gen.cpp',
    input: ['sensor_gen.py', get_option('sensor-yaml-gen')],
    command: [
        python_exe,
        '@INPUT0@',
        '-i',
        '@INPUT1@',
        '-o',
        meson.current_build_dir(),
        'generate-cpp',
    ],
)
generated_src += sensor_gen
...
```
[scripts/sensor_gen.py](meta-ted/recipes-phosphor/ipmi/phosphor-host-ipmid/scripts/sensor_gen.py) 會使用模板將 yaml 檔案轉成 `sensor-gen.cpp`, .cpp 檔案內容為定義 `ipmi::sensor` 中的 `sensors` 變數.
```py
def generate_cpp(sensor_yaml, output_dir):
        ...

        t = Template(filename=os.path.join(script_dir, "writesensor.cpp.mako"))

        output_cpp = os.path.join(output_dir, "sensor-gen.cpp")
        ...

def main():
    valid_commands = {"generate-cpp": generate_cpp}
    ...

    parser.add_argument(
        "-i",
        "--sensor_yaml",
        dest="sensor_yaml",
        default="example.yaml",
        help="input sensor yaml file to parse",
    )
...
```
假設 `ted-ipmi-sensors-static.yaml` 內容如下:
```yaml
0x02:
  entityID: 55
  entityInstance: 1
  sensorType: 0x01
  multiplierM: 4
  mutability: Mutability::Read
  path: /xyz/openbmc_project/sensors/temperature/TedTemp
  bExp: 0
  offsetB: 0
  rExp: -1
  readingType: readingData
  scale: 0
  sensorNamePattern: nameLeaf
  sensorReadingType: 1
  serviceInterface: org.freedesktop.DBus.Properties
  unit: xyz.openbmc_project.Sensor.Value.Unit.DegreesC
  interfaces:
    xyz.openbmc_project.Sensor.Value:
      Value:
        Offsets:
          255:
            type: double
```
那產生的 `sensor-gen.cpp` 內容就會是
```cpp
// !!! WARNING: This is a GENERATED Code..Please do NOT Edit !!!

#include "sensordatahandler.hpp"

#include <ipmid/types.hpp>

namespace ipmi {
namespace sensor {

extern const IdInfoMap __attribute__((init_priority(101))) sensors = {
{2,{

        .entityType = 55,
        .instance = 1,
        .sensorType = 1,
        .sensorPath = "/xyz/openbmc_project/sensors/temperature/TedTemp",
        .sensorInterface = "xyz.openbmc_project.Sensor.Value",
        .sensorReadingType = 1,
        .coefficientM = 4,
        .coefficientB = 0,
        .exponentB = 0,
        .scaledOffset = 0,
        .exponentR = -1,
        .hasScale = true,
        .scale = 0,
        .sensorUnits1 = 0,
        .unit = "xyz.openbmc_project.Sensor.Value.Unit.DegreesC",
        .updateFunc = set::readingData<double>,
        .getFunc = get::readingData<double>,
        .mutability = Mutability(Mutability::Read),
        .sensorName = "",
        .sensorNameFunc = get::nameLeaf,
        .propertyInterfaces = {
            {"xyz.openbmc_project.Sensor.Value",{
                    {"Value",{
                    {
                    },
                    {
                        { 255,{
                                }},
                    }}},
            }},
     },
}},
};

} // namespace sensor
} // namespace ipmi
```
ipmitool sdr elist:
```bash
root@evb-ast2600:~# ipmitool sdr elist
TedTemp          | 02h | ns  | 55.1 | No Reading
```
一開始會是 `No Reading`, 因為這時候 TedTemp 的 Value 還是 nan
```bash
root@evb-ast2600:~# busctl get-property xyz.openbmc_project.ExternalSensor /xyz/openbmc_project/sensors/temperature/TedTemp xyz.openbmc_project.Sensor.Value Value
d nan
```
重新 set-property 就好了
```bash
root@evb-ast2600:~# busctl set-property xyz.openbmc_project.ExternalSensor /xyz/openbmc_project/sensors/temperature/TedTemp xyz.openbmc_project.Sensor.Value Value d 50.4

root@evb-ast2600:~# ipmitool sdr elist
TedTemp          | 02h | ok  | 55.1 | 50.40 degrees C
```
但經過一段時間後 (定義在 [entity-manger: ted.json](meta-ted/recipes-phosphor/configuration/entity-manager/configurations/ted/ted.json) 的 `Timeout` (unit: sec)), 會重新變回 `No reading` (Value = nan).