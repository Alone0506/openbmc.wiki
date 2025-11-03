## Summary
說明如何將 `BitBake recipe` 中的 `SRC_URL` 指定為 private github / gitlab repo.

### 生成 ssh-key
依照 [How to Generate an SSH Key Pair](https://linuxiac.com/generate-ssh-key-pair/) 生成 ssh key, 生成後的檔案在 `~/.ssh` 中, 會有以下兩個檔案:
- id_ed25519 --> 私鑰
- id_ed25519.pub --> 公鑰

### 建立 ssh-key
依照 [Gitlab: Add an SSH key to your GitLab account](https://docs.gitlab.com/user/ssh/#add-an-ssh-key-to-your-gitlab-account) 說明, 複製公鑰的內容然後 `add key` 就可以了
<img width="1879" height="773" alt="image" src="https://github.com/user-attachments/assets/71346fca-ecda-4e65-a2de-67a07ff9fdd9" />

github的話也差不多:
<img width="1319" height="510" alt="image" src="https://github.com/user-attachments/assets/63b8c840-5dba-4eeb-b6dd-1234476356be" />

### 修改 bb file - 讀取 gitlab 上的 repo
加入 ssh key 後, build openbmc 時就可以用 ssh 存取 private repo 了. 接著修改 bb file 來指定到自己 private repo.

這裡用 bmcweb 舉例:
修改 `bmcweb_get.bb`:
- SRC_URI = "git://github.com/openbmc/bmcweb.git;branch=master;protocol=https" --> SRC_URI = "git://git@gitlab.com:/alone0506/bmcweb.git;branch=master;protocol=ssh"

這樣就會去 pull `commit SHA` 為 `4e8d8a1ce8941a47f0531f2af565c56a5d604119` 的內容了, 如果要自動 pull 最新的 commit 的話:
- SRCREV = "4e8d8a1ce8941a47f0531f2af565c56a5d604119" --> SRCREV = "${AUTOREV}"

<img width="1484" height="561" alt="image" src="https://github.com/user-attachments/assets/b56a942a-048d-42ea-bd51-76f03a4bcfee" />

如果要驗證是否跑最新的 code 的話可以 build 一次看看, build 過程中用到的檔案會放在:
`build/tmp/work/arm1176jzs-openbmc-linux-gnueabi/bmcweb/1.0+git/git/` 中, 
測試結果如下:
隨便 commit 一行:

<img width="1452" height="767" alt="image" src="https://github.com/user-attachments/assets/33e7fefb-21f7-417b-ad88-ad95d99af28f" />

build 後 commit 的內容有出現, 代表有抓到
<img width="973" height="677" alt="image" src="https://github.com/user-attachments/assets/1cc7acd2-5c2c-4ca0-8f3e-6ee5403b7c6f" />

如果要用本機 source code build 的話, 可以參考: [Using External Source with Yocto Recipe](OpenBMC/Using-External-Source-with-Yocto-Recipe)

### Reference
- [yocto wiki](https://docs.yoctoproject.org/ref-manual/variables.html)
- [How to clone a private git repo from within a BitBake recipe?](https://stackoverflow.com/questions/34596774/how-to-clone-a-private-git-repo-from-within-a-bitbake-recipe#comment108287570_36651213)