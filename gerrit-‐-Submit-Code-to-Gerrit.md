## Summary
使用 summit code to Gerrit.

❗❗使用 Gerrit 前, 先去向 lfprojects.org 提交 Individual CLA, 他們把你加入開發群組之後才會觸發 OpenBmc CI, 大約一個星期後可以收到回覆. 詳細流程見 [docs/CONTRIBUTING.md](https://github.com/openbmc/docs/blob/master/CONTRIBUTING.md#formatting-commit-messages)

## 環境設定
1. 設定ssh金鑰(官網)
```bash
# ssh test
PS C:\Users\wii03\Desktop> ssh -p 29418 Alone0506@gerrit.openbmc.org         

  ****    Welcome to Gerrit Code Review    ****

  Hi Alone0506, you have successfully connected over SSH.

  Unfortunately, interactive shells are disabled.
  To clone a hosted Git repository, use:

  git clone ssh://Alone0506@gerrit.openbmc.org:29418/REPOSITORY_NAME.git

Connection to gerrit.openbmc.org closed.
```

2. 設定 email address: https://gerrit.openbmc.org/settings/#EmailAddresses

## Submit 流程
```bash
# clone
git clone ssh://Alone0506@gerrit.openbmc.org:29418/openbmc/phosphor-sel-logger
# cd
cd phosphor-sel-logger
# create new branch
git checkout -b Correct_send-to-logger_option_description
# editing code...
# git add
git add .
# git commit
# ⚠️ 必須使用 -s, 這是 Gerrit 和 OpenBMC 要求的簽署 (Signed-off-by) 格式.
git commit -s
```
![image](https://github.com/user-attachments/assets/a7b0b8cd-a019-4ae5-a992-3fbb23100e50)

### Edit COMMIT_EDITMSG

![image](https://github.com/user-attachments/assets/db5ea641-5607-4fa9-a902-1ecb61ab78e3)

### Close COMMIT_EDITMSG

![image](https://github.com/user-attachments/assets/c3c26235-701a-4b00-ba51-fa1b9feca6ea)

```bash
# git push
# HEAD 表示你目前的 commit.
# refs/for/master 表示提交一個「review 請求」到 master 分支, Gerrit 不會直接合併, 而是創建一個 Change 供 code review 使用.
git push origin HEAD:refs/for/master
```

成功

<img width="1094" height="308" alt="image" src="https://github.com/user-attachments/assets/4c88dca1-ffd4-4793-86e7-74a9955a93da" />

## Troubleshooting
### 1. 如果出現下列訊息, 去驗證 email

![image](https://github.com/user-attachments/assets/36c60416-a28d-4661-a8ac-2759163633ba)

### 2. 如果出現下列訊息, 代表沒有提供 changeId

![image](https://github.com/user-attachments/assets/1c48670a-0047-492b-826e-f5b16e8c7dd5)

解決方法 (Windows)
```bash
# 用 gitbash 開啟
gitdir=$(git rev-parse --git-dir); scp -O -p -P 29418 Alone0506@gerrit.openbmc.org:hooks/commit-msg ${gitdir}/hooks/
git commit --amend
```
![image](https://github.com/user-attachments/assets/8769f3e3-6814-449a-93a0-fab4f053ba2b)
![image](https://github.com/user-attachments/assets/1d18e216-6190-408b-80a6-773d1d8d365a)

## Note
還是不太了解怎麼設定 `Subject` 跟 `COMMIT_EDITMSG` 內容, 目前先把兩個都設定成 subject, 再去網頁 edit `COMMIT_EDITMSG`.
*p.s.: 設定 `COMMIT_EDITMSG` 好像是 `git commit --amend`, 但怎麼設定 subject? 不知道 :(

這次提交的 change: https://gerrit.openbmc.org/c/openbmc/phosphor-sel-logger/+/85206.

## Reference
[Gerrit工作流程及使用手册](https://lipeng1667.github.io/2017/01/18/gerrit-guide/)
[Contributing to OpenBMC (寫得很詳細)](https://github.com/openbmc/docs/blob/master/CONTRIBUTING.md)