在 build openbmc 時極有可能在 build qemu 時出現 error, 可以額外 build qemu 來檢查環境是否有缺少的 library.

### Reference
https://wiki.qemu.org/Hosts/Linux

###
```bash
sudo apt-get update
# 照著 Reference 的內容安裝
sudo apt-get install git libglib2.0-dev libfdt-dev libpixman-1-dev zlib1g-dev ninja-build

# 照著 Reference 的內容安裝
sudo apt-get install git-email
sudo apt-get install libaio-dev libbluetooth-dev libcapstone-dev libbrlapi-dev libbz2-dev
sudo apt-get install libcap-ng-dev libcurl4-gnutls-dev libgtk-3-dev
sudo apt-get install libibverbs-dev libjpeg8-dev libncurses5-dev libnuma-dev
sudo apt-get install librbd-dev librdmacm-dev
sudo apt-get install libsasl2-dev libsdl2-dev libseccomp-dev libsnappy-dev libssh-dev
sudo apt-get install libvde-dev libvdeplug-dev libvte-2.91-dev libxen-dev liblzo2-dev
sudo apt-get install valgrind xfslibs-dev

# 照著 Reference 的內容安裝
sudo apt-get install libnfs-dev libiscsi-dev

# Reference 沒提到但可能少的 library
sudo apt install build-essential
sudo apt install python3-venv python3-pip python3-setuptools
sudo apt install flex bison
sudo apt install python3-sphinx python3-sphinx-rtd-theme
```
安裝
```
git clone https://github.com/qemu/qemu.git
cd qemu
# 切換到 openbmc 的 qemu 版本(10.0.0)
git checkout tags/v10.0.0

# build, 中間提示缺甚麼就裝甚麼
mkdir build
cd build
../configure --enable-slirp --target-list=arm-softmmu
make
```
![image](https://github.com/user-attachments/assets/17146480-c9c3-471c-ac2a-77dc55390b8c)

make 完成後就 ok 了, 繼續回去 build OpenBMC.