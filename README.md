> [!WARNING]
> **仓库已迁移并归档**：本项目已与 `clash-rules-cn` 合并升级为全新统一仓库 👉 **[mcxiaochenn/net-rules-cn](https://github.com/mcxiaochenn/net-rules-cn)**。
>
> - 覆写脚本新地址：
>   - 稳定版 CDN：`https://cdn.jsdelivr.net/gh/mcxiaochenn/net-rules-cn@main/build/latest/mihomo-cn-override-latest.js`
>   - 每日版 CDN：`https://cdn.jsdelivr.net/gh/mcxiaochenn/net-rules-cn@main/build/daily/mihomo-cn-override-daily.js`
> - 新仓库同步聚合多端规则集（`.yaml` / `.list` / `loon/*.lsr`）、脱敏客户端配置模板（Loon / mihomo）与覆写脚本。

# Clash Override Script For CN / 适合中国宝宝体质的 Clash 覆写脚本

基于 [mcxiaochenn/clash-rules-cn](https://github.com/mcxiaochenn/clash-rules-cn) 的 mihomo (Clash Meta) 覆写脚本，适用于 [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev)。

## 功能特性

- 基于 mcxiaochenn/clash-rules-cn 聚合规则集（CDN 加速）
- 按地区自动分组：香港、日本、美国、韩国、台湾、新加坡、英国、德国、法国、印度、澳门、马来西亚、荷兰、立陶宛
- AI 服务单独分组（OpenAI、Anthropic、Google Gemini 等，默认走美国节点）
- 广告过滤默认关闭（`DIRECT`，可手动切换为 `REJECT` 开启；也可切换为 `节点选择`，由主选择组的当前出口转发）
- Google Play、reCAPTCHA（`recaptcha.net` / `gstatic.com`）等易被直连或广告列表误伤的核心域名已前置代理兜底
- 兼容 MiHub 等订阅的 `🌐 DNS 出口`：覆写后保留同名隐藏 DNS 代理组，避免 DNS 引用悬空导致解析失败
- 支持用户自定义直连 IP/域名（Tailscale、WireGuard 等）
- GeoIP 数据源统一使用 clash-rules-cn（Country.mmdb / Country-asn.mmdb）
- 空节点组自动回退 DIRECT，不会报错

## 版本说明

| 类型 | 版本格式 | 说明 | 更新频率 |
|------|----------|------|----------|
| 稳定版 | `vYYYY.MM.DD.NB` | 经过验证的正式版本（Latest） | 手动发布 |
| 每日版 | `vYYYY.MM.DD.NB` | 包含最新功能的自动构建版（Pre-release） | 每日北京时间 8:00 |

> `NB` 为当日第几次发布，从 01 开始递增，新的一天重置。使用 Asia/Shanghai 时区。命名格式统一，仅 Latest / Pre-release 标签不同。

## 使用方式

### 方式一：自动更新（推荐）

在 Clash Verge Rev 的覆写脚本配置中使用以下 URL，可自动获取最新版本，无需手动更新：

**稳定版（推荐）：**

GitHub：
```
https://github.com/mcxiaochenn/Clash_Override_Script_For_CN/releases/latest/download/mihomo-cn-override.js
```

CDN（国内推荐）：
```
https://cdn.jsdelivr.net/gh/mcxiaochenn/Clash_Override_Script_For_CN@latest/build/latest/mihomo-cn-override-latest.js
```

**每日版：**

GitHub：前往 [Releases](https://github.com/mcxiaochenn/Clash_Override_Script_For_CN/releases) 页面下载 Pre-release 版本

CDN（国内推荐）：
```
https://cdn.jsdelivr.net/gh/mcxiaochenn/Clash_Override_Script_For_CN@latest/build/daily/mihomo-cn-override-daily.js
```

> GitHub 稳定版 URL 始终指向 Latest 标记的版本；CDN URL 有缓存延迟。

### 方式二：手动下载

前往 [Releases](https://github.com/mcxiaochenn/Clash_Override_Script_For_CN/releases) 页面下载对应版本：

- **稳定版**（Latest 标记）：经过验证的正式版本
- **每日版**（Pre-release 标记）：每日自动构建，包含最新功能

### 方式三：手动导入

1. 下载 `mihomo-cn-override.js` 文件
2. 打开 Clash Verge Rev → 设置 → 覆写脚本
3. 导入下载的脚本文件

## 自定义配置

编辑 `mihomo-cn-override.js` 顶部的用户自定义区域：

### 添加直连 IP

```javascript
const directIPs = [
  "192.168.1.0/24",          // 局域网段
  "100.64.0.0/10",           // Tailscale 虚拟网络
  // 在这里添加你的 IP...
];
```

### 添加直连域名

```javascript
const directDomains = [
  "+.local",                 // mDNS 本地域名
  "+.lan",                   // 局域网域名
  // 在这里添加你的域名...
];
```

### CIDR 格式速查

| 格式 | 覆盖范围 | 适用场景 |
|------|----------|----------|
| `192.168.1.1/32` | 仅 1 个 IP | 单台设备 |
| `192.168.1.0/24` | 256 个 IP | 一个子网 |
| `10.0.0.0/8` | 1677 万个 IP | 整个 A 类内网 |

## 代理组结构

```
节点选择（手动选择）
├── 🇭🇰 香港（自动选择，隐藏）
├── 🇯🇵 日本（自动选择，隐藏）
├── 🇺🇸 美国（自动选择，隐藏）
├── 🇰🇷 韩国（自动选择，隐藏）
├── 🇨🇳 台湾（自动选择，隐藏）
├── 🇸🇬 新加坡（自动选择，隐藏）
├── 🇬🇧 英国（自动选择，隐藏）
├── 🇩🇪 德国（自动选择，隐藏）
├── 🇫🇷 法国（自动选择，隐藏）
├── 🇮🇳 印度（自动选择，隐藏）
├── 🇲🇴 澳门（自动选择，隐藏）
├── 🇲🇾 马来西亚（自动选择，隐藏）
├── 🇳🇱 荷兰（自动选择，隐藏）
├── 🇱🇹 立陶宛（自动选择，隐藏）
├── 其它地区（自动选择，隐藏）
└── 全部节点（自动选择，隐藏）

AI（默认美国）
电报消息
苹果服务
广告过滤（默认 DIRECT；可选 REJECT 拦截 / 节点选择 委托主组）
全局直连
漏网之鱼
```

> 未被前置规则（自定义直连、`forceProxyDomains` 等）命中的广告规则（`reject-domain`）流量，由「广告过滤」组决定出口：`DIRECT` 为关闭过滤，`REJECT` 为拦截，`节点选择` 为交给主选择组按当前选择转发。若遇到规则误判导致直连打不开，把「广告过滤」切到 `节点选择`，并确认主「节点选择」当前选中的是可用代理或代理组（不是 `DIRECT`，所选组也不要为空回退到 `DIRECT`）；否则仍会直连。

## 许可证

[MIT](LICENSE) © [辰渊尘(ChenDusk)](https://blog.mcxiaochen.top)
