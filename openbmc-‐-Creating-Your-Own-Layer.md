## Summary
Openbmc 中有兩種方法可以 create 自己的 layer: 自己手動複製資料夾或 `bitbake-layers`, 兩者最終都只是是建立資料夾而已, 選自己喜歡用的即可, 這裡說明使用基於 `romulus` 建立自己的 layer.

```bash
cd openbmc
# create dir
mkdir meta-ted
# copy
cp -r meta-ibm/meta-romulus/conf meta-ted
```
![image](https://github.com/user-attachments/assets/a069976f-b025-441b-b9a0-544264391714)

接下來修改檔案:

1. 將 `meta-ted/conf/machine/romulus.conf` 內容修改成如下:
```bash
KMACHINE = "aspeed"
KERNEL_DEVICETREE = "aspeed/${KMACHINE}-bmc-opp-${MACHINE}.dtb"

require conf/machine/include/ast2500.inc
require conf/machine/include/obmc-bsp-common.inc
require conf/machine/include/openpower.inc
require conf/machine/include/p9.inc
```

2. 將 `meta-ted/conf/layer.conf` 內容修改成如下:
```bash
# We have a conf and classes directory, add to BBPATH
BBPATH .= ":${LAYERDIR}"

# We have recipes-* directories, add to BBFILES
BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
            ${LAYERDIR}/recipes-*/*/*.bbappend"

BBFILE_COLLECTIONS += "ted-layer"
BBFILE_PATTERN_ted-layer := "^${LAYERDIR}/"
BBFILE_PRIORITY_ted-layer = "10"
LAYERSERIES_COMPAT_ted-layer = "walnascar"
```

3. 將 `meta-tedd/conf/templates/default/bblayers.conf.sample` 修改成如下:
```bash
# LAYER_CONF_VERSION is increased each time build/conf/bblayers.conf
# changes incompatibly
LCONF_VERSION = "8"

BBPATH = "${TOPDIR}"
BBFILES ?= ""

BBLAYERS ?= " \
  ##OEROOT##/meta \
  ##OEROOT##/meta-openembedded/meta-oe \
  ##OEROOT##/meta-openembedded/meta-networking \
  ##OEROOT##/meta-openembedded/meta-perl \
  ##OEROOT##/meta-openembedded/meta-python \
  ##OEROOT##/meta-phosphor \
  ##OEROOT##/meta-aspeed \
  ##OEROOT##/meta-openpower \
  ##OEROOT##/meta-ibm/meta-romulus \
  ##OEROOT##/meta-ted \
  "
```
![image](https://github.com/user-attachments/assets/494e4e66-ce33-470d-a825-83a5ed107f59)

然後開始 build (要先將 `build` 資料夾刪掉, 重新 build)
```bash
export TEMPLATECONF=meta-ted/conf/templates/default/
source openbmc-env
bitbake obmc-phosphor-image
```

完成

![image](https://github.com/user-attachments/assets/522083d6-6c62-4338-93e4-ddf23207cb20)

## Troubleshooting
1. 如果出現 `.../x86_64-linux/qemu-system-native/10.0.0/build/qemu-system-arm: No such file or directory` 的話 cleanall 再重新 build 就好了
```bash
bitbake -c cleanall qemu-system-native
bitbake qemu-system-native
```
![image](https://github.com/user-attachments/assets/59166098-7cdb-4b3a-931a-ed1e8c6cea18)

## Reference
[Yocto Prject 3.1 Creating Your Own Layer](https://docs.yoctoproject.org/dev/dev-manual/layers.html)
