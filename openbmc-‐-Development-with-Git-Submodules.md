## Summary

使用 `git submodule` 來進行開發, 這樣就不用一個 repo 開一個 vscode 視窗了

## Add submodule

```bash
git submodule add https://github.com/Alone0506/phosphor-host-ipmid.git
```

![image](https://github.com/user-attachments/assets/37cd3280-9b6c-488f-845d-7f5465e711bf)

## Delete submodule

```bash
git submodule deinit -f meta-ted/recipes-phosphor/sensors/phosphor-ted-sensor-monitor
rm -rf .git/modules/meta-ted/recipes-phosphor/sensors/phosphor-ted-sensor-monitor
git rm -f meta-ted/recipes-phosphor/sensors/phosphor-ted-sensor-monitor
git commit
git push
```

## Clone repo.

```bash
git clone https://github.com/Alone0506/openbmc.git
cd openbmc
git submodule update --init
```

## Note

把每個 submodule 更新到它們對應的 repo 的最新 commit

```bash
git submodule update --remote --merge
git pull
```

## Reference

- [Git 進階應用 Submodule 與 Subtree，使用它們來拆分專案](https://blog.puckwang.com/posts/2020/git-submodule-vs-subtree/)
