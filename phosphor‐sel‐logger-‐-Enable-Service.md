## Summary
根據 Openbmc 的 bb file 所述, 這個 service 預設是 `disable` 的, 需要 define 一些變數來啟用

## 1. Create phosphor-sel-logger_%.bbappend
create phosphor-sel-logger_%.bbappend on `meta-ted/recipes-phosphor/sel-logger/phosphor-sel-logger_%.bbappend`.
內容:
```bbappend
# enable xyz.openbmc_project.Logging.IPMI.service
PACKAGECONFIG:append = " log-threshold log-pulse log-watchdog log-alarm log-host send-to-logger sel-delete"
```
## 2. Edit obmc-phosphor-image.bbappend
Edit `obmc-phosphor-image.bbappend` in `meta-ted/recipes-phosphor/image/obmc-phosphor-image.bbappend`
```bbappend
OBMC_IMAGE_EXTRA_INSTALL:append:romulus = " phosphor-sel-logger"
```

![image](https://github.com/user-attachments/assets/6be69dd8-a142-419a-87c5-2b1d6bfb4a5a)

## Verify
Disable (Default):

![image](https://github.com/user-attachments/assets/5e0840bc-149e-484d-bbde-3f66baf50b0f)

Enable:

![image](https://github.com/user-attachments/assets/d7f28aa2-553a-471b-b6be-038ae73ace07)

## Reference
- https://www.cnblogs.com/zl-yang/p/18243892
- [參數描述(log-threshold, send-to-logger...)](https://github.com/openbmc/phosphor-sel-logger/blob/master/meson.options)