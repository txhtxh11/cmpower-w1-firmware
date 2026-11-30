# CMPOWER W1 — 空巴法 UID / 无预置 WiFi 固件

适用于 **CMPOWER W1 智能插排（ESP8266 4MB，SY7T609 计量）** 的通用固件。

这份仓库里的文件已经清理过隐私信息：

- 不包含巴法云 UID / 用户名 / 密码 / client_id
- 不包含 WiFi SSID / 密码
- 不包含任何个人路径或密钥
- 只保留 `CMPOWER-W1` 热点配网入口

## 文件

| 文件 | 说明 |
|---|---|
| `cmpower-w1.yaml` | ESPHome 配置，空巴法 UID，无 WiFi 预置 |
| `firmware.ota.bin` | OTA 固件（网页 OTA / ESPHome OTA） |
| `firmware.factory.bin` | factory 镜像（串口/首次刷机用） |
| `SHA256SUMS` | 校验值 |

编译环境：ESPHome 2026.11.x，ESP8266 4MB。

- Flash：**750,932 B / 71.9%**
- 静态 RAM：**42,588 B / 52.0%**

## 功能

- HomeKit（配对码 `111-22-333`）
- 巴法云 MQTT（主题固定 `cmpw1006` 总控 / `cmpw2006` 分控）
- 设备网页（web_server v3 内嵌，不依赖外部 JS）
- API / OTA / logger / captive_portal
- 网页里可填「巴法云私钥 UID」，填完立即写 NVS 并启用 MQTT
- 空 UID 时 `mqtt.enable_on_boot: false`，不会拿空私钥去连巴法云

## 首次使用

### 1. 刷入

优先用 OTA：

- 设备网页 `http://设备IP/` 的 OTA Update
- 或 `esphome upload --device 设备IP --file firmware.ota.bin`

`firmware.factory.bin` 用于串口/首次刷机。

### 2. 配网

配置里没有写 WiFi SSID/密码：

- 设备 NVS 里没有已保存 WiFi 时，会开热点：
  - SSID：`CMPOWER-W1`
  - 密码：空
- 连上热点后打开 `http://192.168.4.1`，在 captive portal 里选择 WiFi 并输入密码。
- 如果目标设备 NVS 里已经有 WiFi，ESPHome 会复用已保存的 WiFi（OTA 通用固件通常就是这种情况）。

### 3. 填巴法云 UID

打开 `http://设备IP/`，在「巴法云」分组里填写该插排对应巴法账号的 UID，保存。

- 保存时立即 `global_preferences->sync()` 写 NVS，填完马上断电也不会丢。
- 清空 UID 会立即禁用 MQTT 并写 NVS，重启后仍保持为空。
- 填好后 `cmpw1006` / `cmpw2006` 会自动上线。

### 4. 改主题名

网页里还有两个主题字段：

- **巴法云总控主题 (Master)**，默认 `cmpw1006`
- **巴法云分控主题 (Slave)**，默认 `cmpw2006`

修改后：

1. 先在巴法云控制台建好新主题（例如 `cmpw5006` / `cmpw6006`），否则订阅会被拒绝。
2. 在网页填新主题名，保存。
3. 点「系统重启」让新订阅生效。

CMPOWER W1 固定有两个开关主题，所以这里生成两个字段；主题数量按设备代码中的开关主题数生成。

## 多台设备注意

固件主题固定为：

```text
cmpw1006   总控
cmpw2006   分控
```

- **每台插排使用不同的巴法云账号/UID** 时，主题名相同没有问题，账号之间互相隔离。
- 如果多台共用同一个巴法账号，它们会抢同一组主题；需要每台改主题，或每台单独申请账号。

## 编译

```bash
esphome compile cmpower-w1.yaml
```

> 实际文件名是 `cmpower-w1.yaml`。

外部组件来自公开仓库：

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/txhtxh11/homekit
      path: homekit-esp8266
    components: [homekit, sy7t609]
    refresh: 0s
```

## 说明

这是一份通用底包，不包含任何人的巴法云账号或 WiFi 信息。  
首次使用请在设备网页填写自己的 UID；WiFi 通过热点配网或复用设备已有配置。
