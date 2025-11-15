## Summary
因為 wsl 安裝的 Ubuntu 預設在 C 槽, 有可能空間會不夠, 需要移到其他硬碟上.

在 Windows 10/11 中，WSL 的預設安裝位置是在：

```
C:\Users\<你的使用者>\AppData\Local\Packages\
```

如果你想把 WSL distro（例如 Ubuntu-24.04）移到 **D 槽或其他磁碟**，可以用官方支援的方式 **export → unregister → import**。

以下是完整、安全的方法。

---

# ✅ **變更 WSL 安裝位置（官方推薦方式）**

假設你要把 Ubuntu-24.04 移到 `D:\WSL\Ubuntu-24.04`。

---

# **📌 步驟 1：停止 WSL**

以系統管理員開啟 PowerShell：

```powershell
wsl --shutdown
```

---

# **📌 步驟 2：導出目前的 Ubuntu 系統**

```powershell
wsl --export Ubuntu-24.04 D:\WSL\Ubuntu-24.04.tar
```

> 如果你的 distro 名稱不確定可查：
>
> ```powershell
> wsl --list
> ```

---

# **📌 步驟 3：移除原本的 WSL distro（不會刪備份）**

```powershell
wsl --unregister Ubuntu-24.04
```

這會刪除原本安裝在 C 槽的整個 WSL 實體。

---

# **📌 步驟 4：匯入到新的位置**

```powershell
wsl --import Ubuntu-24.04 D:\WSL\Ubuntu-24.04 D:\WSL\Ubuntu-24.04.tar
```

語法說明：

```
wsl --import <名稱> <新資料夾位置> <tar備份檔>
```

---

# **📌 步驟 5：設定為預設發行版（可選）**

```powershell
wsl --set-default Ubuntu-24.04
```

---

# **📌 步驟 6：啟動 Ubuntu**

```powershell
wsl -d Ubuntu-24.04
```

完成！現在你的 WSL 已經移到 D 槽了。

---

# 🎉 **完成後你可以刪除 .tar 檔**

若已確認可以正常開啟，可刪除：

```
D:\WSL\Ubuntu-24.04.tar
```

---

# 🧩 **常見問題（FAQ）**

### **❓ 匯入後變成 root？沒有原本的使用者？**

匯入方式會重設預設登入用戶（變成 root）。

你可以切換：

```bash
nano /etc/wsl.conf
```

加入：

```
[user]
default=<你的原使用者名稱>
```

然後重啟：

```powershell
wsl --shutdown
```

---

### **❓ 匯入後發現體積變大？**

`ext4.vhdx` 可手動壓縮：

```powershell
Optimize-VHD -Path D:\WSL\Ubuntu-24.04\ext4.vhdx -Mode Full
```

---

### **❓ 可以不用刪除 distro，直接改路徑嗎？**

❌ 不行
WSL 的官方架構不支援直接更改資料夾位置，
唯一方法就是 **export → import**。

---

如果你願意，我也可以幫你：

* 💠 生成可直接執行的搬移腳本（PowerShell）
* 💠 選擇最佳儲存區（SSD／HDD）
* 💠 多個 WSL 的結構規劃方式（例如 D 槽統一管理）

需要嗎？
