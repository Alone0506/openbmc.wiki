devtool modify qemu-system-native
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