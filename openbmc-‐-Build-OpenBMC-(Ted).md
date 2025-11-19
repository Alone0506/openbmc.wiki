## Summary
build meta-ted

## 1. Install qemu
因為 Openbmc 中需要安裝 qemu, 先編譯一次 qemu 確認 library 沒少.
[openbmc ‐ Build QEMU](https://github.com/Alone0506/openbmc/wiki/openbmc-%E2%80%90-Build-QEMU)

## 2. Install run bitbake所需的library
```bash
sudo apt install chrpath cpio diffstat lz4 zstd
```

## 3. git clone
```bash
git clone https://github.com/Alone0506/openbmc.git
cd openbmc
(download & checkout submodule source code) git submodule update --init
```

## 4. Setting env. parameter
```bash
export TEMPLATECONF=meta-ted/conf/templates/default/
source openbmc-env
```

## 5. bitbake
```bash
time bitbake obmc-phosphor-image
```
成功

![image](https://github.com/user-attachments/assets/0ab63178-e67a-4f2f-a055-7ca3a2c85df9)

## 🔧Troubleshooting
### 1. 系統資源不足
如果資源不足(通常是跑到一半當機)的話在 `build/conf/local.conf` 中加上
```
BB_NUMBER_THREADS = '8'
PARALLEL_MAKE = '-j 8'
```
- BB_NUMBER_THREADS: 同時工作的最大任務數，一般給CPU核心數的兩倍，假設CPU核心數是2，故設定為4.
- PARALLEL_MAKE: 每個任務使用的執行緒數，如果希望8個執行緒一起運行，則設定為"-j 4".
*Note: 如果用虛擬機的話, 都設為 8 仍有可能出錯, 建議降低為 4 比較保險.*

### 系統資源建議
我的系統:
```bash
# System Details Report
---

## Report details
- **Date generated:**                              2025-10-29 15:52:25

## Hardware Information:
- **Hardware Model:**                              Micro-Star International Co., Ltd. MS-7D73
- **Memory:**                                      128.0 GiB
- **Processor:**                                   AMD Ryzen™ 9 7900X × 24
- **Graphics:**                                    AMD Radeon™ Graphics
- **Disk Capacity:**                               2.5 TB

## Software Information:
- **Firmware Version:**                            1.J0
- **OS Name:**                                     Ubuntu 24.04.3 LTS
- **OS Build:**                                    (null)
- **OS Type:**                                     64-bit
- **GNOME Version:**                               46
- **Windowing System:**                            Wayland
- **Kernel Version:**                              Linux 6.14.0-33-generic
```
*Note: 不管 build 任何系統, 不限制最大任務與執行緒數, memory 最高吃到 60G 左右.*

### Build Error 排除
- qemu build error: 編譯一次 qemu 後再試看看, build qemu 可以參考: [Build QEMU](OpenBMC/Build-QEMU)
- do_fetch error: 有可能是網路不穩造成抓 source code 時連線超時, 假設 recipe 名為 `obmc-phosphor-image` 執行
```bash
# 清除
bitbake -c cleanall obmc-phosphor-image
# 重新 build
bitbake obmc-phosphor-image
```

### 語言問題：需使用英文語系
若語系不是 en, bitbake 可能報錯:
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