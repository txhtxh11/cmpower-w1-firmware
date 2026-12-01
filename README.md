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

- Flash：**752,596 B / 72.1%**
- 静态 RAM：**43,476 B / 53.1%**

## 功能

- HomeKit（配对码 `111-22-333`）
- 巴法云 MQTT：UID 和两个主题默认都为空，由网页填写
- 主题数按开关数生成：CMPOWER W1 为总控/分控 2 个
- 网页「巴法云」分组顺序：**UID → 主题提示 → 总控主题 → 分控主题 → MAC 建议 → 命名说明**
- 主题默认建议值：MAC 后 6 位 + `1`/`2` + `006`，例如 `26F7A01006` / `26F7A02006`
- 设备网页（web_server v3 内嵌，不依赖外部 JS）
- API / OTA / logger / captive_portal
- HomeKit 名称：`MAC6M总` / `MAC6S分`，例如 `27013DM总` / `27013DS分`
- 关闭 ESPHome mDNS、保留 HomeKit HAP 的 mDNS 广播
- 首次启动两路 ON；之后重启/断电恢复上次状态（分路依赖总路供电，先总后分）
- 空 UID 时 `mqtt.enable_on_boot: false`，不会拿空私钥去连巴法云
- 主题保存后自动重连 MQTT，不需要再手动重启
- 巴法云分组内提供「巴法云重连 (MQTT Reconnect)」按钮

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
- UID 填好后，还需要填两个主题，MQTT 才会订阅上线。

### 4. 填主题名

网页里有两个主题字段，初始为空：

- **巴法云总控主题 (Master)**
- **巴法云分控主题 (Slave)**

网页会按芯片 MAC 后 6 位给出建议值：

- 总控：`<MAC6>1006`，例如 `26F7A01006`
- 分控：`<MAC6>2006`，例如 `26F7A02006`

也可以自己命名，但必须以 `006` 结尾（006 = 开关），且只能字母/数字/下划线。

修改后：

1. 先在巴法云控制台建好新主题（例如 `cmpw5006` / `cmpw6006`），否则订阅会被拒绝。
2. 在网页填新主题名，保存。
3. 点「系统重启」让新订阅生效。

CMPOWER W1 固定有两个开关主题，所以这里生成两个字段；主题数量按设备代码中的开关主题数生成。

## 多台设备注意

固件不再内置固定主题，两台默认建议值会按各自 MAC 不同：

```text
<MAC6>1006   总控
<MAC6>2006   分控
```

- 同一个巴法 UID 可以带多台设备，只要主题名不同，不会冲突。
- 只有同一 UID + 同一主题才会互相抢；共用账号时给每台填不同主题即可，不必单独申请账号。
- 新主题必须先在巴法云控制台创建，否则订阅会被拒绝。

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
