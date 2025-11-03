## Summary
開發的過程中很常需要修改 recipe 後 build 看看結果, 如果每次 build 前都要 commit 後再去 gitlab do_fetch, 這方法感覺超爛, 這裡提供可以用本地的 source code 來 build, build 確認後再 commit 即可.

以下介紹兩種方式, 兩種方式都需要在 bb file 中加上 `inherit externalsrc`

![image](https://github.com/user-attachments/assets/a3c59ec6-1c8d-4ede-80f2-acfddbc956fb)

### 1. 修改 bb file (用 `bmcweb` 舉例)
可以修改 bb file 或新增一個 bbappend file 都可以, 在裡面加上:
```bash
EXTERNALSRC = "<source path>"
```
ex:
```bash
EXTERNALSRC = "/media/g2/openbmc/bmcweb"
```

![image](https://github.com/user-attachments/assets/9ddfa599-968a-45b7-99c6-645324c6203f)

### 2. 修改 `local.conf`
在 local.conf 加上
```bash
INHERIT += "externalsrc"
EXTERNALSRC:pn-<recipe name> = "<source path>"
```
ex:
```bash
INHERIT += "externalsrc"
EXTERNALSRC:pn-bmcweb = "/media/g2/openbmc/bmcweb"
```

![image](https://github.com/user-attachments/assets/0dd8b473-be6c-44ed-b79a-729236c114b2)

### Build
```bash
bitbake -c clean <recipe name>
bitbake <recipe name>
```
ex:
```bash
bitbake -c clean bmcweb
bitbake bmcweb
```

結果:

![image](https://github.com/user-attachments/assets/aef1861d-6334-4e1a-a1da-7f8ef4f8893c)

![image](https://github.com/user-attachments/assets/2f6c3ea6-a31c-46a4-8feb-0410de31b522)

## Note
開發時建議第二種方法, 因為每個人的 recipe path 不同, 放在 `local.conf` 中的話也可以一直保存不會因為 `git pull`而被刪掉.

## Reference
- [yocto recipe : (3) 使用 External Source 來編譯軟體](https://yi-jyun.blogspot.com/2018/05/yocto-4-external-source.html)
- [yocto wiki: Building Software from an External Source](https://docs.yoctoproject.org/dev-manual/building.html#building-software-from-an-external-source)