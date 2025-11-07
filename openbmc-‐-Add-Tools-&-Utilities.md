## Summary
romulus 中原本沒有 `ipmitool` 等工具, 這裡說明怎麼加入

*Note: 承接 [Creating Your Own Layer](https://github.com/Alone0506/openbmc/wiki/openbmc-%E2%80%90-Creating-Your-Own-Layer)*
## Create Folder
```bash
cd openbmc/meta-ted
# create folder
mkdir -p recipes-phosphor/image
# create file
touch recipes-phosphor/image/obmc-phosphor-image.bbappend
```

## Write File
寫入
```bash
OBMC_IMAGE_EXTRA_INSTALL:append:romulus = " ipmitool"
```

## Build
```bash
bitbake -c cleanall obmc-phosphor-image
bitbake obmc-phosphor-image
```

## Verify
![image](https://github.com/user-attachments/assets/217521ac-cae8-4f1c-ac21-106817c4cbe1)

## Reference
- code path: meta-fii/meta-mori/recipes-phosphor/image/obmc-phosphor-image.bbappend