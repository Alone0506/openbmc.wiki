## Summary
因為 wsl 安裝的 Ubuntu 預設在 C 槽, 有可能空間會不夠, 需要移到其他硬碟上.

## 說明
在 Windows 10/11 中，WSL 的預設安裝位置是在：
```
C:\Users\<你的使用者>\AppData\Local\Packages\
```
如果想把 WSL distro（例如 Ubuntu-24.04）移到 **D 槽或其他磁碟**，可以用官方支援的方式 **export → unregister → import**。

假設你要把 Ubuntu-24.04 移到 `D:\wsl\Ubuntu-24.04`。

## Stop WSL
以系統管理員開啟 CMD：
```bash
wsl --shutdown
```

## Export WSL distro
```bash
wsl --export Ubuntu-24.04 D:\wsl\Ubuntu-24.04.tar
```
```bash
C:\Windows\System32>wsl --export Ubuntu-24.04 D:\wsl\Ubuntu-24.04.tar
匯出進行中，這可能需要幾分鐘的時間。 (1158 MB)

操作順利完成。
```
如果你的 distro 名稱不確定可查：
```bash
wsl --list
```

## Unregister WSL distro（不會刪備份)
```bash
wsl --unregister Ubuntu-24.04
```
```bash
C:\Windows\System32>wsl --unregister Ubuntu-24.04
取消註冊中。
操作順利完成。
```
這會刪除原本安裝在 C 槽的整個 WSL 實體。

## Import WSL distro
```bash
wsl --import Ubuntu-24.04 D:\wsl\Ubuntu-24.04 D:\wsl\Ubuntu-24.04.tar
```
```bash
C:\Windows\System32>wsl -l -v
Windows 子系統 Linux 版 沒有已安裝的發佈。
您可以使用下列指示安裝發佈以解決此問題：

使用 『wsl.exe --list --online' 列出可用的發佈
和 『wsl.exe --install <Distro>』 來安裝。

C:\Windows\System32>wsl --import Ubuntu-24.04 D:\wsl\Ubuntu-24.04 D:\wsl\Ubuntu-24.04.tar
操作順利完成。
```

語法說明：
```text
wsl --import <名稱> <新資料夾位置> <tar備份檔>
```

## 📌 設定為預設發行版(可選)
```bash
wsl --set-default Ubuntu-24.04
```
```bash
C:\Windows\System32>wsl --set-default Ubuntu-24.04
操作順利完成。
```

## Run Ubuntu
```bash
wsl -d Ubuntu-24.04
```
```bash
C:\Windows\System32>wsl -d Ubuntu-24.04
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

ted@TedLaptop:/mnt/c/Windows/System32$
```

🎉🎉完成！現在 WSL 已經移到 D 槽了。

*完成後若已確認可以正常開啟可以刪除 .tar 檔*
```bash
del "D:\wsl\Ubuntu-24.04.tar"
```

---

## 🧩 **常見問題（FAQ）**
### **❓ 匯入後發現體積變大？**
`ext4.vhdx` 可手動壓縮：
```powershell
Optimize-VHD -Path D:\wsl\Ubuntu-24.04\ext4.vhdx -Mode Full
```

## 整理
```bash
wsl --shutdown
wsl --export Ubuntu-24.04 D:\wsl\Ubuntu-24.04.tar
wsl --unregister Ubuntu-24.04
wsl --import Ubuntu-24.04 D:\wsl\Ubuntu-24.04 D:\wsl\Ubuntu-24.04.tar
del "D:\wsl\Ubuntu-24.04.tar"
(可選) wsl --set-default Ubuntu-24.04
wsl -d Ubuntu-24.04
```

## Reference
- [將 WSL 的檔案移到別顆硬碟](https://viml.nchc.org.tw/archive_blog_836/)
