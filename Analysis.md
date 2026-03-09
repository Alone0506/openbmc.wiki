當我使用class TedSensor : public TedIface的時候, busctl 上看的到我的dbus資訊, 當我呼叫Value::value(50)的時候dbus上的value會被改成50, 當我使用busctl set-property修改時 Value::value()也會回傳set-property設定的值, 請問phosphor-dbus-interfaces是如何跟dbus同步讓我不管是Value::value()或Value::value(50)都可以跟dbus上一致? 仔細思考後回答我

---

核心答案是：**C++ 物件的成員變數 `_value` 本身就是唯一的真實資料來源 (single source of truth)**，D-Bus 上並沒有另一份獨立的資料副本。同步是透過 sd-bus 的 **vtable callback 機制** 實現的。以下是完整的運作原理：

---

## 架構總覽

```
你的 TedSensor
    └── 繼承 object_t<ValueIface, ...>
            └── 繼承 Value (generated server class)
                    ├── 成員: double _value          ← 唯一的資料儲存
                    ├── 成員: interface_t _xyz_..._interface  ← 在建構時向 sd-bus 註冊 vtable
                    └── 靜態: _vtable[]              ← get/set callback 函式表
```

## 1. 註冊階段：建構時綁定 vtable

在 server.hpp 中，`Value` 的建構子：

```cpp
Value(bus_t& bus, const char* path) :
    _xyz_openbmc_project_sensor_Value_interface(
        bus, path, interface, _vtable, this),  // ← 關鍵！
    _sdbusplus_bus(bus) {}
```

這裡的 `_vtable` 和 `this` 傳給了 `sdbusplus::server::interface_t`。在 interface.cpp 中，interface_t 的建構子最終呼叫：

```cpp
intf->sd_bus_add_object_vtable(bus, &slot, path, interf, vtable, context);
```

這是 systemd 的 C API，它把你的 **vtable（包含 get/set callback 函式指標）** 和 **context（即 `this` 指標）** 註冊到 sd-bus daemon 上。從此刻起，D-Bus 知道：「當有人讀寫這個 path/interface 的 property 時，要呼叫這些 callback」。

## 2. 讀取路徑：`busctl get-property` 或 `Value::value()`

### 從 D-Bus 讀 (`busctl get-property`)

sd-bus 收到外部請求後，呼叫 vtable 中註冊的 `_callback_get_Value`，在 server.cpp 中：

```cpp
static int _callback_get_Value(..., void* context, ...) {
    auto o = static_cast<Value*>(context);   // context 就是建構時傳的 this
    // 呼叫 o->value()，回傳 _value 的值
    return sdbusplus::sdbuspp::property_callback(
        reply, ...,
        std::function([=]() { return o->value(); }));
}
```

它把 `context` 轉回 `Value*`，然後呼叫 `o->value()`，而 `value()` 就是直接回傳成員變數 `_value`：

```cpp
auto Value::value() const -> double {
    return _value;
}
```

### 從 C++ 讀 (`Value::value()`)

同樣直接回傳 `_value`。**兩者讀的是同一個變數**。

## 3. 寫入路徑：`Value::value(50)` 或 `busctl set-property`

### 從 C++ 寫 (`Value::value(50)`)

在 server.cpp 中：

```cpp
auto Value::value(double value, bool skipSignal) -> double {
    if (_value != value) {
        _value = value;                                          // ① 更新成員變數
        if (!skipSignal) {
            _xyz_..._interface.property_changed("Value");        // ② 通知 D-Bus
        }
    }
    return _value;
}
```

- **步驟 ①**：直接修改 `_value` 成員變數
- **步驟 ②**：新舊value不一樣的話呼叫 `property_changed("Value")`，這最終呼叫 sd-bus 的 `sd_bus_emit_properties_changed_strv()`（見 interface.cpp）。這**不是**去更新 D-Bus 上的另一份資料，而是發送一個 `PropertiesChanged` signal，告訴所有監聽者「Value 變了」。當有人透過 D-Bus 讀取時，sd-bus 會再呼叫 `_callback_get_Value` → `o->value()` → 回傳已更新的 `_value`。

⚠️這裡要注意到當新舊value都是nan時, nan != nan => true, 導致明明value沒有變化, 但會發送 `PropertiesChanged` signal, 所以實作自己的service的時候要注意這種情形.

### 從 D-Bus 寫 (`busctl set-property`)

sd-bus 呼叫 vtable 中的 `_callback_set_Value`，在 server.cpp 中：

```cpp
static int _callback_set_Value(..., sd_bus_message* value, void* context, ...) {
    auto o = static_cast<Value*>(context);
    return sdbusplus::sdbuspp::property_callback(
        value, ...,
        std::function([=](double&& arg) {
            o->value(std::move(arg));          // 呼叫同樣的 setter
        }));
}
```

它從 D-Bus message 中解出新值，然後呼叫 `o->value(新值)`——**跟你在 C++ 中呼叫 `value(50)` 走的是完全相同的程式碼路徑**。所以 `_value` 被更新，之後 C++ 端呼叫 `value()` 自然拿到新值。

## 4. vtable 的註冊結構

在 server.cpp：

```cpp
const vtable_t Value::_vtable[] = {
    vtable::start(),
    vtable::property("Value",
                     details::Value::_property_Value.data(),  // 型別簽名 "d" (double)
                     _callback_get_Value,                      // Get callback
                     _callback_set_Value,                      // Set callback
                     vtable::property_::emits_change),         // PropertiesChanged 行為
    // ... MaxValue, MinValue, Unit ...
    vtable::end()
};
```

`emits_change` 標記告訴 sd-bus 這個 property 會發送 `PropertiesChanged` signal。

## 總結

```
┌─────────────────────────────────────────────────────────────┐
│               C++ 物件 (Value class)                        │
│                                                             │
│   _value (double) ← 唯一的資料儲存                          │
│                                                             │
│   value()         → 直接回傳 _value                         │
│   value(50)       → _value = 50 + emit PropertiesChanged    │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│           sd-bus vtable (建構時註冊)                          │
│                                                             │
│   GET request  → _callback_get_Value → o->value() → _value │
│   SET request  → _callback_set_Value → o->value(arg)       │
│                  → _value = arg + emit PropertiesChanged    │
└─────────────────────────────────────────────────────────────┘
```

**D-Bus 上沒有獨立的資料副本。** sd-bus 只是持有你的 vtable callback 和 `this` 指標。每次外部讀寫 property 時，sd-bus 都透過 callback 直接操作你的 C++ 物件成員變數。這就是為什麼不管從哪一端操作，資料永遠一致——因為根本就只有一份資料。
