## Summary
Openbmc 中有兩種方法可以 create 自己的 layer: 自己手動複製資料夾或 `bitbake-layers`, 兩者最終都只是是建立資料夾而已, 選自己喜歡用的即可, 這裡說明怎麼手動複製資料夾

```bash
cd openbmc
# create dir
mkdir meta-ted
# copy
cp -r meta-ibm/meta-romulus/conf meta-ted
```
![image](https://github.com/user-attachments/assets/a069976f-b025-441b-b9a0-544264391714)

接下來修改檔案:

1. rename `meta-ted/conf/machine/romulus.conf` to `meta-ted/conf/machine/ted.conf`.

2. 將 ted.conf 中的: `KERNEL_DEVICETREE = "aspeed/${KMACHINE}-bmc-opp-${MACHINE}.dtb"` 改為 `KERNEL_DEVICETREE = "aspeed/${KMACHINE}-bmc-opp-romulus.dtb"`

3. 在 `meta-ted/conf/templates/default/bblayers.conf.sample` 內的 `BBLAYERS` 中加上 `##OEROOT##/meta-ted \`

4. `meta-ted/conf/templates/default/local.conf.sample` 中的 `MACHINE ??= "romulus"` 改為 `MACHINE ??= "ted"`

5. 將`meta-ted/conf/layer.conf` 改成
```conf
# We have a conf and classes directory, add to BBPATH
BBPATH .= ":${LAYERDIR}"

# We have recipes-* directories, add to BBFILES
BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
            ${LAYERDIR}/recipes-*/*/*.bbappend"

BBFILE_COLLECTIONS += "ted-layer"
BBFILE_PATTERN_ted-layer := "^${LAYERDIR}/"
LAYERSERIES_COMPAT_ted-layer = "whinlatter walnascar"
```

![image](https://github.com/user-attachments/assets/7a74a7cf-4e60-4fb9-b5c9-a5024640d878)

![image](https://github.com/user-attachments/assets/905f619b-fd34-4982-89b0-e3dd8b3c9099)

然後開始 build (要先將 `build` 資料夾刪掉, 重新 build)
```bash
export TEMPLATECONF=meta-ted/conf/templates/default/
source openbmc-env
bitbake obmc-phosphor-image
```

完成
