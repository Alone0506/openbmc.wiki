## Summary
一開始系統中其實沒有 `sensor.yaml` 這個檔案, 這檔案的前世為 `config.yaml` 投胎而來. 下面說明投胎轉世的過程.

## phosphor-ipmi-host.bbclass
首先變量定義
```bbclass
# meta-phosphor/classes/phosphor-ipmi-host.bbclass
sensor_datadir = "${datadir}/phosphor-ipmi-host/sensor"
sensor_yamldir = "${datadir}/phosphor-ipmi-host/sensor-yamls"
hostfw_datadir = "${datadir}/phosphor-ipmi-fru/hostfw"
config_datadir = "${datadir}/phosphor-ipmi-host/config"
```

## phosphor-ipmi-sensor-inventory-mrw-config-native.bb
接者加入 `config.yaml`
```bb
# meta-phosphor/recipes-phosphor/ipmi/phosphor-ipmi-sensor-inventory-mrw-config-native.bb
SRC_URI += "file://config.yaml"

S = "${WORKDIR}/sources"
UNPACKDIR = "${S}"

inherit phosphor-ipmi-host
inherit native

do_install() {
        DEST=${D}${sensor_yamldir}
        install -d ${DEST}
        install config.yaml ${DEST}/config.yaml
}
```