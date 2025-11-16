## Summary
build meta-ted

## Install qemu
因為 Openbmc 中需要安裝 qemu, 先編譯一次 qemu 確認 library 沒少.
[openbmc ‐ Build QEMU](https://github.com/Alone0506/openbmc/wiki/openbmc-%E2%80%90-Build-QEMU)

## Install run bitbake所需的library
```bash
sudo apt install chrpath cpio diffstat lz4 zstd
```

## 切換語言
如果原本的語言不是en的話, 可能會報錯.
```bash
sudo locale-gen en_US.UTF-8
sudo update-locale
locale -a | grep en_US
```
```bash
ted@TedLaptop:~/openbmc$ sudo locale-gen en_US.UTF-8
[sudo] password for ted: 
Generating locales (this might take a while)...
  en_US.UTF-8... done
Generation complete.
ted@TedLaptop:~/openbmc$ sudo update-locale
ted@TedLaptop:~/openbmc$ locale -a | grep en_US
en_US.utf8
```

## git clone
```bash
git clone https://github.com/Alone0506/openbmc.git
cd openbmc
(download submodule source code)(可選) git submodule update --init
```

## setting env. parameter
```bash
export TEMPLATECONF=meta-ted/conf/templates/default/
source openbmc-env
```

## bitbake
time bitbake obmc-phosphor-image