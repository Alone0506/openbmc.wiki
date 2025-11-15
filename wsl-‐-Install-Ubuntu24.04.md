## Summary
Install Ubuntu 24.04 on Windows using WSL

## Install WSL
Open cmd with admin rights.
```bash
wsl --install
```

## 檢查可以安裝的 Ubuntu 版本
```bash
wsl --list --online
```
```bash
PS C:\WINDOWS\system32> wsl --list --online
下列是可安裝的有效發佈清單。
使用 'wsl.exe --install <Distro>' 安裝.

NAME                            FRIENDLY NAME
AlmaLinux-8                     AlmaLinux OS 8
AlmaLinux-9                     AlmaLinux OS 9
AlmaLinux-Kitten-10             AlmaLinux OS Kitten 10
AlmaLinux-10                    AlmaLinux OS 10
Debian                          Debian GNU/Linux
FedoraLinux-43                  Fedora Linux 43
FedoraLinux-42                  Fedora Linux 42
SUSE-Linux-Enterprise-15-SP7    SUSE Linux Enterprise 15 SP7
SUSE-Linux-Enterprise-16.0      SUSE Linux Enterprise 16.0
Ubuntu                          Ubuntu
Ubuntu-24.04                    Ubuntu 24.04 LTS
archlinux                       Arch Linux
kali-linux                      Kali Linux Rolling
openSUSE-Tumbleweed             openSUSE Tumbleweed
openSUSE-Leap-16.0              openSUSE Leap 16.0
Ubuntu-20.04                    Ubuntu 20.04 LTS
Ubuntu-22.04                    Ubuntu 22.04 LTS
OracleLinux_7_9                 Oracle Linux 7.9
OracleLinux_8_10                Oracle Linux 8.10
OracleLinux_9_5                 Oracle Linux 9.5
openSUSE-Leap-15.6              openSUSE Leap 15.6
SUSE-Linux-Enterprise-15-SP6    SUSE Linux Enterprise 15 SP6
```

## Install Ubuntu-24.04
```bash
wsl --install Ubuntu-24.04
```
```bash
PS C:\WINDOWS\system32> wsl --install Ubuntu-24.04
正在下載: Ubuntu 24.04 LTS
正在安裝: Ubuntu 24.04 LTS
已成功安裝發佈。可以透過 『wsl.exe -d Ubuntu-24.04' 啟動
正在啟動 Ubuntu-24.04...
Provisioning the new WSL instance Ubuntu-24.04
This might take a while...
Create a default Unix user account: ted
New password:
Retype new password:
passwd: password updated successfully
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.
```

## Verify
```bash
wsl -l -v
```
```bash
C:\Windows\System32>wsl -l -v
  NAME            STATE           VERSION
* Ubuntu-24.04    Running         2
```

## Run Ubuntu
```bash
wsl -d Ubuntu-24.04
```
```bash
PS C:\WINDOWS\system32> wsl -d Ubuntu-24.04
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

ted@TedLaptop:/mnt/c/WINDOWS/system32$
```

## Unistall Ubuntu24.04
```bash
wsl --unregister Ubuntu-24.04
```
```bash
C:\Windows\System32>wsl --unregister Ubuntu-24.04
取消註冊中。
操作順利完成。


C:\Windows\System32>wsl -l -v
Windows 子系統 Linux 版 沒有已安裝的發佈。
您可以使用下列指示安裝發佈以解決此問題：

使用 『wsl.exe --list --online' 列出可用的發佈
和 『wsl.exe --install <Distro>』 來安裝。
```

## 整理
### Install
```bash
wsl --install
wsl --install Ubuntu-24.04
```
### Unistall
```bash
wsl --unregister Ubuntu-24.04
```

## Reference
[Microsoft: 如何使用 WSL 在 Windows 上安裝 Linux](https://learn.microsoft.com/zh-tw/windows/wsl/install)