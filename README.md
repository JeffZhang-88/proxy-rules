# proxy-rules

个人跨设备代理分流规则与小火箭在线同步配置仓库（**严格零凭证、零订阅链接、零私密 IP**）。

## 在线同步地址（`fastly.jsdelivr.net` 国内直连加速）

### 1. Shadowrocket（小火箭）在线配置
> 使用前请在小火箭「首页」添加订阅，并将备注分别命名为 **`BEUP`** 与 **`良心云`**（未命名也会自动回退到当前选中的 `PROXY` 节点）。

- **Jeff iPhone（含小火箭内置 `TAILSCALE` 规则，保留 iCloud 去广告模块）**：
  ```text
  https://fastly.jsdelivr.net/gh/JeffZhang-88/proxy-rules@main/shadowrocket/jeff-iphone.conf
  ```
- **Jade Mac / iPhone 通用版（纯 `BEUP` 主力 + `良心云` 兜底，无 Tailscale / 无 SNTP）**：
  ```text
  https://fastly.jsdelivr.net/gh/JeffZhang-88/proxy-rules@main/shadowrocket/jade.conf
  ```

### 2. Mihomo / Clash 远程规则集（`rule-providers`）
- **AI 规则集**：
  ```text
  https://fastly.jsdelivr.net/gh/JeffZhang-88/proxy-rules@main/rules/mihomo/ai.yaml
  ```
- **直连规则集**：
  ```text
  https://fastly.jsdelivr.net/gh/JeffZhang-88/proxy-rules@main/rules/mihomo/direct.yaml
  ```

## 维护方式
所有自定义规则统一编辑 `sources.yaml`，运行 `python3 build.py` 自动生成并执行安全审计。

（当前由 24×7 主控端自动生成、安全审计并推送发布。）
