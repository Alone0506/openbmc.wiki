Reference: https://github.com/openbmc/docs/blob/master/architecture/object-mapper.md#associations

# **關聯（Associations）**

關聯是由 **mapper** 建立的一種特殊 **D-Bus 物件**, 用來把兩個物件彼此關聯起來 (方便搜尋, 降低 Dbus 負擔)。
要實現這個功能，service 必須實作 `xyz.openbmc_project.Association.Definitions` 介面, 並填入相關的設定。

---

## Associations 屬性格式

`Associations` 是一個 **tuple 陣列**，每個 tuple 的格式如下：

```
[forward, reverse, object path]
```

* **forward**：正向關聯物件名稱 (自己)
* **reverse**：反向關聯物件名稱 (別人)
* **object path**：要關聯的另一個物件路徑 (別人的路徑)

---

## 關聯建立的過程

假設有一個物件，其 object path 為：

```
pathA
```

並設定以下 association：

```
["foo", "bar", "pathB"]
```

mapper 會建立 **兩個新的物件**：

```
pathA/foo
pathB/bar
```

在這兩個物件上都會實作 `xyz.openbmc_project.Association` 介面，該介面包含一個 `endpoints` 屬性.

這是一個 **object path 陣列**，用來儲存關聯另一端的物件路徑。

因此：

* `pathA/foo -> endpoints` 會包含 `pathB`
* `pathB/bar -> endpoints` 會包含 `pathA`

---

## 多個物件關聯的情況

如果另一個物件 **pathC** 也關聯到 **pathB**：

那麼 **pathB/bar 的 endpoints** 會新增一個項目：

```
[pathA, pathC]
```

---

## 生命週期（Lifecycle）

這些新建立的 association 物件，其生命週期會與被關聯的物件一致：

### 1️⃣ 如果 `pathA` 被刪除

* `pathA/foo` 也會被刪除
* `pathA` 會從 `pathB/bar` 的 `endpoints` 中移除

如果 `endpoints` 變成空：

* `pathB/bar` 也會被刪除

---

### 2️⃣ 如果 endpoint 從 D-Bus 消失

例如：

```
pathB
```

從 D-Bus 上消失時：

* mapper 會移除這兩個 association path 直到 `pathB` 再次出現時才會重新建立

---

## 注意事項

這個 association 定義介面的**舊名稱**是：

```
org.openbmc.Associations
```

目前 mapper 仍然支援此舊介面，但**新的程式碼應使用**：

```
xyz.openbmc_project.Association.Definitions
```

---

## Example Use Case

1. Associate an error log with the inventory item that caused it.

```bash
# Error log
"/xyz/openbmc_project/logging/entry/3": {
...
 "associations": [
   [
     "callout",
     "fault",
     "/xyz/openbmc_project/inventory/system/chassis/motherboard/powersupply0"
   ]
 ]
}

# Newly created forward association object
"/xyz/openbmc_project/logging/entry/3/callout": {
    "endpoints": [
    "/xyz/openbmc_project/inventory/system/chassis/motherboard/powersupply0"
    ]
}

# Newly created reverse association object
"/xyz/openbmc_project/inventory/system/chassis/motherboard/powersupply0/fault": {
    "endpoints": [
    "/xyz/openbmc_project/logging/entry/3"
    ]
}
```

2. `bmcweb servcie` get all sensors

如果sensor在建立的時候有建立類似的 Associations:

```bash
"Associations": [
    [
        "chassis",
        "all_sensors",
        "/xyz/openbmc_project/inventory/system/board/Ted_Board"
    ]
]
```
(Ref.: [ted_sensor_config.json](https://github.com/Alone0506/phosphor-ted-sensor/blob/main/ted_sensor_config.json))

則在 `/xyz/openbmc_project/inventory/system/board/Ted_Board` 中會包含 `all_sensors` 屬性, bmcweb 就是透過這個 `all_sensors` 反向取得 sensor path (), 之後會針對取得的 sensor path 發出 Dbus 訊息取得 value 與其他資訊, 然後顯示在 web ui 上.
