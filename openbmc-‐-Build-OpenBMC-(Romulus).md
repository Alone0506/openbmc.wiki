```bash
# git clone
git clone https://gitlab.com/wii03903975/openbmc.git
# cd
cd openbmc
# setting parameter
export TEMPLATECONF=meta-ibm/meta-romulus/conf/templates/default/
# run script
source openbmc-env
# bitbake
bitbake obmc-phosphor-image
```
<img width="762" height="443" alt="image" src="https://github.com/user-attachments/assets/e8d4ce31-f1ee-41e0-b813-413b2cf241b7" />

## Troubleshooting
### 系統資源不足
如果資源不足的話在 `build/conf/local.conf` 中加上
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

### Build Error
- 如果是 build qemu error 的話, 額外編譯一次 qemu 後再試看看, build qemu 可以參考: [Build QEMU](OpenBMC/Build-QEMU)
- 如果是 do_fetch error 的話, 有可能是網路不穩造成抓 source code 連線超時, 假設 recipe 名為 `obmc-phosphor-image` 執行
```bash
# 清除
bitbake -c cleanall obmc-phosphor-image
# 重新 build
bitbake obmc-phosphor-image
```