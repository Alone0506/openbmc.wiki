## Summary
Use devtool to create patch

## Start
```bash
devtool modify qemu-system-native
```
```bash
ted@TedPC:/media/g2/openbmc/build/workspace$ tree -L 2
.
├── appends
│   └── qemu-system-native_10.0.0.bbappend
├── conf
│   └── layer.conf
├── README
└── sources
    └── qemu-system-native
```


edit...
devtool build qemu-system-native
git add .
git commit -m "My custom qemu patch"
cd /media/g2/openbmc/build
devtool finish qemu-system-native meta-ted
devtool reset qeme-system-native
刪除

romulus_bmc_i2c_init

devtool reset qeme-system-native

i2cdetect -y 11