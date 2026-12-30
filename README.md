# proxy-rules

个人跨设备代理分流规则与小火箭在线同步配置仓库（**严格零凭证、零订阅链接、零私密 IP**）。

## 在线同步地址（`fastly.jsdelivr.net` 国内直连加速）

### 1. Shadowrocket（小火箭）在线配置
> 使用前请在小火箭「首页」添加订阅，保持默认名 **`HK-BEUP® ISP`** 与 **`良心云`** 即可（未匹配时末尾会回退到 `PROXY`）。

- **Jeff iPhone（含小火箭内置 `TAILSCALE` 规则，保留去广告模块）**：
  ```text
  https://fastly.jsdelivr.net/gh/JeffZhang-88/proxy-rules@main/shadowrocket/jeff-iphone.conf
  ```
- **Jade Mac / iPhone 通用版（纯 `BEUP` 主力 + `良心云` 自动容灾，无 Tailscale / 无 SNTP）**：
  ```text
  https://fastly.jsdelivr.net/gh/JeffZhang-88/proxy-rules@main/shadowrocket/jade.conf
  ```

### 2. Loon（iPhone / Mac）在线配置（主力推荐，支持原生 Tailscale + MCP 远程运维）
> - **Jeff iPhone**（`>= 3.5.4`）：在 Loon「节点 -> 订阅」添加 **`BEUP`** 与 **`良心云`**，点 `Tailscale` 网页授权入网，关闭官方 Tailscale App。
> - **Jeff Mac**（`>= 0.6.0`）：在 Loon「节点 -> 订阅」添加 **`BEUP`** 与 **`SNTP`**，保持官方 Tailscale App 开启、关闭 Clash 避免双 TUN 冲突。
> - **Jade Mac / iPhone**：在 Loon「节点 -> 订阅」添加 **`BEUP`** 与 **`良心云`**（不挂 SNTP），点 `Tailscale` 网页授权并开启 MCP，即可远程 AI 运维排障。

- **Jeff iPhone（原生 `tailscale` + 60 分钟省电测速 + 自动容灾）**：
  ```text
  https://fastly.jsdelivr.net/gh/JeffZhang-88/proxy-rules@main/loon/jeff-iphone.conf
  ```
- **Jeff Mac（放行官方 Tailscale + 办公内网直连 + BEUP 主力 / SNTP 容灾）**：
  ```text
  https://fastly.jsdelivr.net/gh/JeffZhang-88/proxy-rules@main/loon/jeff-mac.conf
  ```
- **Jade Mac / iPhone 通用版（原生 `tailscale` 入站运维 + BEUP 主力 / 良心云自动容灾）**：
  ```text
  https://fastly.jsdelivr.net/gh/JeffZhang-88/proxy-rules@main/loon/jade.conf
  ```

### 3. Mihomo / Clash 远程规则集（`rule-providers`）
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
