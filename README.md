# Clash Verge 链式代理配置静态住宅 IP（YAML Merge 合并配置版）

> 本文参考
> [mihomo-selen/Clash_Verge-Chained_Proxy](https://github.com/mihomo-selen/Clash_Verge-Chained_Proxy)，介绍如何使用
> Clash Verge Rev 与 Mihomo，通过 `dialer-proxy`
> 将机场节点作为前置代理，并让静态住宅 IP 成为最终出口。
>
> **重要说明：** 本文使用的是 Clash Verge Rev 的 YAML
> Merge（合并配置）机制，不是「全局扩展覆写配置」编辑框，也不是
> JavaScript
> 全局扩展脚本。不同版本的界面入口可能略有差异，请先确认当前版本支持
> Merge 配置及相应字段。

## 一、方案介绍

链式代理的目标是让网络流量先经过机场节点，再通过静态住宅代理访问目标网站。

``` text
你的电脑
   ↓
Clash Verge Rev（TUN 模式）
   ↓
机场自动选择组（前置代理）
   ↓
静态住宅 IP（最终出口）
   ↓
目标网站
```

各部分职责：

-   **机场节点：**
    负责第一跳连接，利用机场已有的自动选择组挑选前置节点。
-   **静态住宅 IP：** 负责最终出口。
-   **目标网站：** 正常情况下看到的是住宅代理出口 IP，而不是机场节点
    IP。

本方案直接引用机场现有的「自动选择」代理组，不需要在覆写配置中逐个列出机场节点。机场新增或更新节点时，只要原有自动选择组仍然存在且名称不变，住宅代理就可以继续引用它。

## 二、准备工作

开始前请确认：

1.  已安装并正常运行 Clash Verge Rev。
2.  已导入机场订阅，机场节点和原有分组可以正常使用。
3.  机场订阅中存在一个可用的自动选择组，例如 `自动选择`。
4.  已取得静态住宅代理的连接参数。

需要准备的住宅代理参数：

  参数         填写内容
  ------------ ----------------------------------------
  协议         SOCKS5 或 HTTP，以服务商提供的信息为准
  服务器地址   住宅代理服务器地址
  端口         服务商提供的端口
  用户名       住宅代理用户名
  密码         住宅代理密码

本文示例使用 SOCKS5。若服务商提供的是 HTTP 代理，需要按 Mihomo
对应协议格式调整节点类型。

## 三、工作原理：dialer-proxy

Mihomo 的 `dialer-proxy`
可以指定一个代理节点通过另一个代理或代理组建立连接。

例如：

``` yaml
proxies:
  - name: "日本静态住宅IP"
    type: socks5
    server: "住宅代理服务器地址"
    port: 443
    username: "你的用户名"
    password: "你的密码"
    udp: false
    dialer-proxy: "自动选择"
```

其中：

``` yaml
dialer-proxy: "自动选择"
```

表示住宅代理节点的连接先通过名为 `自动选择`
的机场代理组建立，再由住宅代理访问最终目标。

注意：`自动选择`
必须与机场配置中实际存在的代理组名称完全一致，包括空格、符号和大小写。

## 四、添加 YAML Merge 合并配置

### 重要：不要把下面内容直接粘贴到「全局扩展覆写配置」

全局扩展覆写、JavaScript 全局扩展脚本和 YAML Merge
是不同机制。本文示例使用 YAML Merge
的追加字段，目的是在原配置基础上增加住宅代理节点和代理组，尽量避免覆盖机场原有节点及分组。

请先在当前 Clash Verge Rev 版本中找到并启用 YAML Merge /
合并配置功能。如果你的版本或配置入口没有提供该功能，请不要把这份内容直接放进其他类型的配置编辑框。

### 第一步：确认机场自动选择组名称

打开 Clash Verge Rev 的代理页面，找到机场已有的自动选择组。

本文示例使用：

``` yaml
自动选择
```

如果实际名称是 `♻️ 自动选择`、`🚀 自动选择` 或其他名称，后面
`dialer-proxy` 的值必须同步修改。

### 第二步：创建或编辑 YAML Merge 配置

在 Clash Verge Rev 的配置管理中创建一个 YAML
Merge（合并）配置，并将以下内容作为合并配置内容。

### 第三步：填写配置

``` yaml
# ==========================================
# Clash Verge 日本静态住宅 IP 链式代理
# YAML Merge 合并配置
# ==========================================

# 1. 追加日本静态住宅代理节点
append-proxies:
  - name: "🇯🇵 日本静态住宅IP"
    type: socks5
    server: "填写Cliproxy服务器地址"
    port: 443
    username: "填写Cliproxy用户名"
    password: "填写Cliproxy密码"
    udp: false
    dialer-proxy: "自动选择"

# 2. 追加住宅出口选择组
append-proxy-groups:
  - name: "🏠 日本住宅出口"
    type: select
    proxies:
      - "🇯🇵 日本静态住宅IP"

# 3. 将最终兜底规则放在规则列表前面
# 注意：此示例会让国内及局域网流量直连，其余流量走住宅出口
prepend-rules:
  - GEOSITE,private,DIRECT
  - GEOIP,private,DIRECT,no-resolve
  - GEOSITE,cn,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,🏠 日本住宅出口
```

### 第四步：修改住宅代理参数

根据服务商实际提供的信息修改：

-   `server`：住宅代理服务器地址。
-   `port`：住宅代理端口。
-   `username`：住宅代理用户名。
-   `password`：住宅代理密码。
-   `type`：服务商提供 SOCKS5 时使用 `socks5`；提供 HTTP 时应改成
    `http`。

不要照搬示例中的端口，必须使用服务商实际提供的端口。

### 第五步：检查机场组名称

如果机场自动选择组不叫 `自动选择`，例如实际名称为
`♻️ 自动选择`，则修改：

``` yaml
dialer-proxy: "♻️ 自动选择"
```

名称必须完全匹配。

保存并启用 Merge 配置后，重新加载订阅或配置。确认 Mihomo
配置检查通过，再开始测试。

## 五、规则模式说明

上面的示例使用：

``` yaml
- MATCH,🏠 日本住宅出口
```

这是一条兜底规则。它会接管排在它之前规则未匹配到的流量。因此，**不要在它前面放置会把流量分配到其他代理组的规则**，否则那些流量不会经过住宅出口。

如果你的目标是让国内和局域网直连、其他流量统一使用住宅出口，这种规则结构比较直接。

如果你希望保留机场原来的 AI、流媒体、游戏或其他分流规则，就不能简单地把
`MATCH` 放在最前面。应根据原规则逐项调整，把需要走住宅出口的规则指向
`🏠 日本住宅出口`，并保留其余规则。请先备份原配置，再进行调整。

## 六、验证是否成功

### 1. 检查代理分组

在 Clash Verge Rev 的代理页面确认出现：

-   `🇯🇵 日本静态住宅IP`
-   `🏠 日本住宅出口`

同时确认机场原来的节点和代理组仍然存在。

### 2. 检查最终出口 IP

访问以下网站查看公网出口：

-   [ipinfo.io](https://ipinfo.io/)
-   [ping0.cc](https://ping0.cc/)

显示的出口 IP 应与住宅代理服务商分配给你的 IP 一致。若显示机场
IP，说明流量没有按预期经过住宅代理，需要继续检查规则命中情况和链路。

### 3. 检查连接链路

在 Clash Verge Rev
的连接页面查看目标连接实际使用的代理链，确认住宅节点通过机场自动选择组建立连接。

### 4. 检查国内访问

访问常用国内网站，确认国内流量仍按预期直连。

## 七、UDP 为什么默认关闭？

本示例使用：

``` yaml
udp: false
```

这是偏稳妥的初始设置。住宅 SOCKS5 服务支持 TCP 代理，不代表一定支持 UDP
转发。未确认服务商支持 UDP 前，不建议贸然开启。

关闭 UDP 可能影响依赖 UDP
的应用或协议，例如部分游戏、实时语音和视频通信。浏览器访问网站时，部分基于
QUIC 的连接可能回退到 TCP。

只有在服务商明确支持 SOCKS5 UDP，并且完成实际测试后，才考虑将其改为
`true`。还要注意：节点的 UDP 能力、机场前置链路的 UDP 能力以及目标应用的
UDP 使用情况需要分别确认。

## 八、常见问题排查

  ---------------------------------------------------------------------------------------------------------------
  现象                    可能原因                                   检查方向
  ----------------------- ------------------------------------------ --------------------------------------------
  配置加载失败            Merge 字段或 YAML 缩进不正确               检查 YAML 语法、当前版本支持的 Merge 字段

  找不到住宅出口组        合并配置未启用或未成功加载                 查看配置日志并重新加载

  住宅节点连接超时        前置节点无法连接住宅代理                   检查机场节点、住宅代理地址、端口和认证信息

  出口仍然是机场 IP       规则没有命中住宅出口，或链路未按预期建立   检查规则顺序、连接详情及 `dialer-proxy`

  机场更新后链路失效      自动选择组被改名或删除                     检查代理组名称是否仍然一致

  部分应用无法联网        UDP、DNS、规则或应用代理行为不兼容         分别检查 UDP、DNS、TUN 和规则命中情况
  ---------------------------------------------------------------------------------------------------------------

特别注意：机场自动选择组的测速通常测量的是机场节点自身到测速地址的表现，并不等于该节点到住宅代理服务器的链路一定可用。若自动选择出的节点无法连接住宅代理，可以在机场原有组中手动切换其他节点进行排查。

## 九、使用前的重要提醒

1.  修改前备份机场原始配置。
2.  确认当前 Clash Verge Rev 版本支持本文使用的 YAML Merge 字段。
3.  确认机场自动选择组名称准确无误。
4.  不要把 Merge 配置误放进全局扩展覆写或订阅脚本编辑器。
5.  本文规则示例会改变最终流量出口；如果需要保留原有分流规则，应先按实际需求合并规则。
6.  住宅 IP
    只改变网络出口，不保证账号安全、平台推荐、账号注册或风控结果。
7.  请遵守所在地法律法规、代理服务商规定及目标网站服务条款。

## 十、总结

本方案的核心结构是：

**机场自动选择组 + 静态住宅代理 + `dialer-proxy`。**

机场继续管理自己的节点和自动选择逻辑；住宅代理通过机场组建立连接，并作为最终网络出口。只要机场原有自动选择组名称保持不变，就不需要在本方案中逐个维护机场节点名单。

本方案采用 YAML Merge
思路追加节点和代理组，适合希望减少手动维护、保留机场原有节点管理方式的用户。

## 参考资料

-   原教程：[mihomo-selen/Clash_Verge-Chained_Proxy](https://github.com/mihomo-selen/Clash_Verge-Chained_Proxy)
-   Mihomo `dialer-proxy`
    文档：<https://wiki.metacubex.one/en/config/proxies/dialer-proxy/>
-   Clash Verge
    Rev：<https://github.com/clash-verge-rev/clash-verge-rev>
-   Clash Verge Rev 配置文档：<https://www.clashverge.dev/>

------------------------------------------------------------------------

**免责声明：**
本文仅用于网络配置与技术学习。请确保你的使用行为符合当地法律法规及相关服务条款。

# 🚀 AIR Kxsw
### NETWORK & AI SOLUTIONS

**让网络连接更简单，让 AI 应用触手可及。**

提供代理客户端、稳定机场订阅、纯净 ISP 住宅 IP，以及 Claude、ChatGPT、Sora、Grok 等 AI 应用一站式安装配置服务。

[![Telegram 频道](https://img.shields.io/badge/Telegram-频道公告-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Air_Kxsw)
![免费代理客户端](https://img.shields.io/badge/Proxy-免费客户端-6366F1?style=for-the-badge)
![ISP Residential IP](https://img.shields.io/badge/ISP-Residential%20IP-16A085?style=for-the-badge)
![AI Solutions](https://img.shields.io/badge/AI-One%20Stop%20Service-8B5CF6?style=for-the-badge)

---

## 🌐 OUR SERVICES · 服务项目

| 🌐 网络代理服务 | 🏠 ISP 住宅 IP |
|:---|:---|
| 提供常用网络代理工具及相关服务。 | 提供纯净 ISP 静态住宅 IP 相关服务。 |
| - 🆓 免费代理客户端 | - 🏡 原生 ISP 住宅 IP |
| - ⚡ 稳定机场订阅 | - 📍 日本静态住宅 IP |
| - 🌍 多地区网络线路 | - 🔒 固定 IP 接入 |
| - 🔧 客户端安装与配置 | - 🔗 代理链路搭建 |
| - 🛠️ 节点调试与故障排查 | - 🔍 IP 质量与网络检测 |

| 🤖 AI 应用服务 | ⚙️ 技术支持服务 |
|:---|:---|
| 主流 AI 应用安装、配置及使用指导。 | 从入门安装到进阶环境搭建。 |
| - Claude | - 💻 代理客户端安装 |
| - ChatGPT | - 🔧 机场订阅配置 |
| - Sora | - 🌐 网络环境搭建 |
| - Grok | - 🔗 代理链路优化 |
| - 更多 AI 应用持续更新 | - 🤝 一对一技术支持 |

---

## 📢 CONTACT US · 联系我们

<p align="center">
  欢迎联系 AIR Kxsw，获取服务信息与技术支持。
</p>

<table align="center">
<tr>
<td align="center" width="50%">

**💬 微信联系**

<img src="./assets/wechat-qr.webp" width="110" alt="微信二维码">

<sub>扫码添加 · 一对一咨询</sub>

</td>
<td align="center" width="50%">

**✈️ Telegram 频道**

<a href="https://t.me/Air_Kxsw">
<img src="https://img.shields.io/badge/Join_Telegram-立即加入-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="加入 Telegram 频道">
</a>

<sub>公告 · 更新 · 技术分享</sub>

[https://t.me/Air_Kxsw](https://t.me/Air_Kxsw)

</td>
</tr>
</table>

---

<p align="center">
  <b>AIR Kxsw</b><br>
  NETWORK · RESIDENTIAL IP · AI SOLUTIONS<br>
  <sub>网络代理 · ISP 住宅 IP · AI 应用一站式服务</sub><br>
  <sub>请遵守所在地法律法规及相关平台服务条款。</sub>
</p>

---
