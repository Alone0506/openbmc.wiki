## Install
```bash
sudo apt install clang-format
sudo apt install clang-tidy
```

## Download
Download the `.clang-format` file & `.clang-tidy` file from Openbmc doc repo
- https://github.com/openbmc/docs/blob/master/style/cpp/.clang-format
- https://github.com/openbmc/docs/blob/master/style/cpp/.clang-tidy

## Setting
- Put the files under the folder
Example:
```bash
ted@TedPC:/media/g2/openbmc/meta-ted/recipes-phosphor/sel-logger/phosphor-sel-logger$ tree -a -L 1
.
├── .clang-format
├── .clang-tidy
├── .git
├── .gitignore
...
├── src
└── subprojects
```

## Verify
- clang-format
```
Right-click -> Format Document
```
- clang-tidy
```bash
ted@TedPC:/media/g2/openbmc/meta-ted/recipes-phosphor/sel-logger/phosphor-sel-logger$ clang-tidy -list-checks
Enabled checks:
    bugprone-unchecked-optional-access
    readability-identifier-naming
```

## Note
Specifies the `.clang-format`:
- Open VScode
- Search `C_Cpp.clang_format_style` in `Settings`
- Specifies a `.clang-format` file path`, like:
```bash
file:/media/g2/openbmc/.clang-format
```

Specifies the `.clang-tidy`:
- Open VScode
- Search `C_Cpp.codeAnalysis.clangTidy.config` in `Settings`
- Specifies a `.clang-tidy file path`, like:
```bash
/media/g2/openbmc/.clang-tidy
```

*❗If you don’t specify a .clang-tidy file, VScode will start from the folder of the current file and search upward, until the project’s root directory.*