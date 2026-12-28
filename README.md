# Clash Verge 链式代理配置静态住宅 IP（全局扩展覆写配置 Merge）

> 参考项目： -
> [mihomo-selen/Clash_Verge-Chained_Proxy](https://github.com/mihomo-selen/Clash_Verge-Chained_Proxy) -
> [imqixia/howtoisp](https://github.com/imqixia/howtoisp)
>
> 本文采用 Clash Verge Rev 的 **全局扩展覆写配置（Merge）**，通过 Mihomo
> 的 `dialer-proxy`，让机场节点作为前置代理、静态住宅 IP 作为最终出口。
>
> **重要：** 本文是基于 YAML Merge 的静态配置方案，不使用 JavaScript
> 全局扩展脚本。Merge 中直接写入 `proxy-groups` 或 `rules`
> 时，可能整体替换订阅中的同名列表。请先备份，并阅读「配置影响与注意事项」，不要未经检查就覆盖正在使用的订阅配置。

## 一、实现效果

目标网络路径：

``` text
电脑 / 手机
    │
    ▼
Clash Verge Rev（Mihomo）
    │
    ▼
机场自动选择组（前置节点）
    │
    ▼
静态住宅代理（最终出口）
    │
    ▼
目标网站
```

-   **机场节点**：负责第一跳，连接住宅代理服务器。
-   **静态住宅 IP**：负责最终访问目标网站。
-   **目标网站看到的出口**：正常情况下是静态住宅代理的 IP。

本方案利用机场已有的 `url-test`
自动选择组，不需要在住宅代理配置中逐个维护机场节点名称。只要该组仍然存在且名称不变，`dialer-proxy`
就可以继续引用它。

## 二、准备条件

开始前请确认：

1.  已安装并正常运行 Clash Verge Rev。
2.  机场订阅已导入，机场节点可以正常使用。
3.  机场配置中存在自动选择组。常见类型为 `url-test`，组名可能是
    `自动选择`、`♻️ 自动选择` 等。
4.  已取得静态住宅代理的连接参数：协议、服务器地址、端口、用户名和密码。
5.  已备份当前机场订阅配置，以便出现问题时恢复。

本文示例使用 SOCKS5。若服务商提供 HTTP 代理，请将节点的 `type` 改为
`http`，并按服务商给出的参数填写。

## 三、配置原理

### 1. `dialer-proxy`：指定前置代理

Mihomo 的 `dialer-proxy`
用于指定某个代理节点通过另一个代理或代理组建立连接。

例如：

``` yaml
proxies:
  - name: "住宅IP"
    type: socks5
    server: "住宅代理服务器地址"
    port: 443
    username: "用户名"
    password: "密码"
    udp: false
    dialer-proxy: "自动选择"
```

这里的 `dialer-proxy: "自动选择"`
表示：住宅代理节点连接其服务器时，先通过机场的「自动选择」组建立连接。访问目标网站时，最终出口是住宅代理。

### 2. `proxy-providers` 的 `inline` 类型：定义住宅代理节点

本方案使用 `inline` 类型的代理提供者，将住宅代理节点写在 `payload`
中，再通过 `override.dialer-proxy` 给该提供者中的节点统一指定前置代理。

### 3. 住宅出口组：让规则能够选择住宅节点

通过 `proxy-groups` 创建一个选择组，并使用 `provider1`
引入住宅代理节点。

## 四、获取机场自动选择组

1.  打开 Clash Verge Rev 左侧的「订阅」页面。
2.  找到正在使用的机场订阅卡片。
3.  右键该订阅，选择「编辑文件」。
4.  在配置中找到 `proxy-groups:`。
5.  找到机场已有的自动选择组，确认其类型为 `url-test`。
6.  复制该代理组的**完整配置项**，包括名称、类型、节点列表、测速地址、测速间隔等内容。

示例（仅用于说明格式，不能直接代替你的机场实际节点名单）：

``` yaml
- name: "自动选择"
  type: url-test
  proxies:
    - "香港节点 01"
    - "日本节点 01"
    - "新加坡节点 01"
  url: "https://www.gstatic.com/generate_204"
  interval: 300
  tolerance: 50
```

**不要照抄上面的示例节点名称。**
请复制自己机场文件中的真实自动选择组。如果机场没有名为 `自动选择`
的组，可以选择一个实际存在、包含可用机场节点的 `url-test`
组，并在后续配置中使用它的真实名称。

## 五、配置全局扩展覆写（Merge）

### 第一步：打开 Merge 编辑器

1.  打开 Clash Verge Rev 的「订阅」页面。
2.  找到页面下方的「全局扩展覆写配置」卡片（标识为 `Merge`）。
3.  右键卡片，选择「编辑文件」或打开编辑窗口。
4.  先备份原有内容；确认没有其他必须保留的覆写设置后，再编辑。

### 第二步：填写配置

将下面模板作为起点。请按注释修改住宅代理参数，并将示例中的机场自动选择组替换成你刚才从机场配置中复制的**完整配置项**。

``` yaml
# ==========================================
# Clash Verge 静态住宅 IP 链式代理
# 全局扩展覆写配置（Merge）
# ==========================================

profile:
  store-selected: true

# 代理组
proxy-groups:
  # 住宅出口组：通过 provider1 引入住宅代理节点
  - name: "住宅出口"
    type: select
    use:
      - provider1

  # 将下面这一项替换为你机场配置中复制的完整 url-test 组
  # 注意：名称必须与 dialer-proxy 中引用的名称完全一致
  - name: "自动选择"
    type: url-test
    proxies:
      - "替换成机场真实节点名称 01"
      - "替换成机场真实节点名称 02"
    url: "https://www.gstatic.com/generate_204"
    interval: 300
    tolerance: 50

# 内嵌住宅代理提供者
proxy-providers:
  provider1:
    type: inline
    override:
      dialer-proxy: "自动选择"
    payload:
      - name: "日本静态住宅IP"
        type: socks5
        server: "填写住宅代理服务器地址"
        port: 443
        username: "填写住宅代理用户名"
        password: "填写住宅代理密码"
        udp: false

# 规则
rules:
  # 私有网络与中国大陆流量直连
  - GEOSITE,private,DIRECT
  - GEOIP,private,DIRECT,no-resolve
  - GEOSITE,cn,DIRECT
  - GEOIP,CN,DIRECT

  # 其余流量统一从住宅出口访问
  - MATCH,住宅出口
```

如果直接从机场订阅中复制过来的，也可写成以下格式：

  proxies:
      ['剩余流量：999.54 GB', 套餐到期：长期有效, 🇭🇰香港高速01|BGP|CMCU, 🇭🇰香港高速02|BGP|CMCU, 🇭🇰香港高速03|BGP|CMCU, 🇭🇰香港高速04|BGP|CMCU, 🇸🇬新加坡高速01|BGP|CTCUCM, 🇸🇬新加坡高速02|BGP|CTCUCM, 🇸🇬新加坡高速03|BGP|CTCUCM, 🇸🇬新加坡高速04|BGP|CTCUCM, 🇸🇬新加坡高速05|BGP|CTCU, 🇸🇬新加坡高速06|BGP|CTCU, 🇯🇵日本高速01|BGP|CTCUCM, 🇯🇵日本高速02|BGP|CTCUCM, 🇯🇵日本高速03|BGP|CTCUCM, 🇯🇵日本高速04|BGP|CTCUCM, 🇺🇸美国高速01|CTCU|0.1x, 🇺🇸美国高速02|CTCU|0.1x, 🇬🇧英国伦敦01|CTCU|0.1x, 🇬🇧英国伦敦02|CTCU|0.1x, 🇨🇳台湾高速02|BGP|流媒体]

### 第三步：修改参数

需要修改的内容：

  配置项       修改方法
  ------------ ----------------------------------------------
  `自动选择`   改成机场实际自动选择组名称
  `proxies`    用机场配置中复制的完整 `url-test` 组替换示例
  `server`     填写住宅代理服务器地址
  `port`       填写服务商提供的实际端口
  `username`   填写住宅代理用户名
  `password`   填写住宅代理密码
  `type`       SOCKS5 使用 `socks5`；HTTP 使用 `http`
  `udp`        初次配置建议 `false`

如果机场组的真实名称是
`自动选择`，那么这两处都必须使用完全相同的名称：

``` yaml
# 机场代理组 name
- name: "自动选择"

# provider 的前置代理引用
override:
  dialer-proxy: "自动选择"
```

### 第四步：保存并重新加载

1.  保存全局扩展覆写配置。
2.  关闭编辑窗口。
3.  按当前版本的操作方式重新启用或刷新配置。若修改后没有生效，可先禁用再启用
    Merge 配置，然后刷新主订阅。
4.  查看日志，确认配置没有 YAML 语法错误或找不到代理组的报错。

## 六、非常重要：Merge 覆写的影响范围

全局扩展覆写配置不是 JavaScript
脚本。它不会自动遍历机场节点，也不会自动把新增代理组追加到原有
`proxy-groups` 列表。

在 Clash Verge Rev 的扩展配置合并规则中，列表类字段（例如
`proxy-groups`、`rules`、`proxies`）写入后按整体替换处理；未写出的字段通常保留原配置。请以当前版本文档为准。

因此，上面的简化模板有两个影响：

1.  **`proxy-groups`：**
    模板写入了住宅出口组和自动选择组。如果直接使用，可能替换机场原来的整个代理组列表，机场原有的其他分组可能不再显示。
2.  **`rules`：**
    模板写入了自己的规则列表，可能替换机场原有全部规则。原来的
    AI、流媒体、游戏等分流规则不会自动保留。

### 如果需要保留机场原有分组和规则

请先评估以下方式：

-   将机场原有 `proxy-groups` 全部复制到 Merge 的 `proxy-groups`
    中，再加入住宅出口组；但这会使分组内容成为静态副本，机场以后调整分组时需要同步更新。
-   将机场原有 `rules` 全部复制到 Merge 的 `rules`
    中，并把需要走住宅出口的规则指向 `住宅出口`；注意 `MATCH`
    必须放在规则最后。
-   如果不希望维护整份分组和规则，优先考虑订阅级可视化编辑功能或扩展脚本。不要误以为全局扩展覆写配置会像脚本一样自动读取并追加原列表。

**本方案的简化模板适合愿意使用一套精简代理组和规则的场景。若你的机场配置有大量自定义分组和分流规则，不建议直接用简化模板覆盖。**

## 七、UDP 设置说明

示例中默认：

``` yaml
udp: false
```

这是为了先验证 TCP 链路稳定性。住宅 SOCKS5 服务支持
TCP，并不代表它一定支持 UDP 转发。

关闭 UDP 可能影响依赖 UDP
的应用，例如部分游戏、实时语音和视频通信。确认住宅代理服务商支持 SOCKS5
UDP，并完成链路测试后，再考虑开启。

## 八、验证是否成功

### 1. 检查代理组

进入「代理」页面，确认可以看到：

-   `住宅出口`
-   `自动选择`（或你设置的实际机场组名称）

进入「住宅出口」，确认住宅代理节点可以被选择。

### 2. 检查最终出口 IP

打开以下网站检查公网出口：

-   [ipinfo.io](https://ipinfo.io/)
-   [ping0.cc](https://ping0.cc/)

显示的出口 IP 应与住宅代理服务商分配的静态 IP 一致。如果显示机场
IP，说明流量没有按预期经过住宅出口。

### 3. 检查连接链路

在 Clash Verge Rev
的「连接」页面查看实际连接详情，确认住宅节点通过机场自动选择组建立连接。

### 4. 检查国内网站

访问常用国内网站，确认国内流量按预期直连。

### 5. TUN 模式

如果希望不遵循系统代理设置的应用也进入 Clash，可按需启用 TUN。TUN
是否开启不会改变 `dialer-proxy` 的链式关系，但仍需正确配置
DNS、路由和系统权限。

## 九、常见问题

  ----------------------------------------------------------------------------------------------------------------------
  现象                     可能原因                                       排查方法
  ------------------------ ---------------------------------------------- ----------------------------------------------
  配置加载失败             YAML 缩进或字段格式错误                        检查缩进、引号和日志报错

  住宅出口组没有出现       Merge 未生效，或 `proxy-groups` 被其他配置覆盖 检查启用状态及扩展执行顺序

  自动选择组报找不到节点   复制的节点名称与当前订阅不一致                 重新复制机场当前配置中的完整组

  住宅代理连接超时         前置节点无法连接住宅服务器，或认证参数不正确   检查住宅代理地址、端口、协议、账号和前置节点

  出口仍显示机场 IP        规则没有命中住宅出口，或实际选择的不是住宅组   检查规则顺序和代理选择

  机场原有分组消失         Merge 中的 `proxy-groups` 整体替换了订阅原列表 恢复备份，合并原有分组后再启用

  机场原有分流失效         Merge 中的 `rules` 整体替换了订阅原规则        恢复原规则并重新整理规则顺序
  ----------------------------------------------------------------------------------------------------------------------

提醒：机场 `url-test`
测速通常测量机场节点到测速地址的延迟，不代表该机场节点到住宅代理服务器的链路一定可用。若自动选择的节点无法连接住宅代理，可以暂时换一个机场节点进行排查。

## 十、总结

本方案的核心是：

**机场自动选择组 + inline 住宅代理提供者 + `override.dialer-proxy`。**

机场自动选择组作为前置代理，静态住宅代理作为最终出口。通过 `inline` 和
`override`，可以把住宅代理节点放进 Merge
配置中，而不需要在住宅节点上逐个填写机场节点。

但要特别记住：**YAML 全局扩展覆写配置不等于动态脚本。** 直接写入
`proxy-groups` 和 `rules`
可能整体替换原列表。想保留机场全部原有分组和规则，必须先合并原配置，或者采用更适合动态追加的扩展脚本方式。

## 参考资料

-   原教程（链式代理脚本思路）：[mihomo-selen/Clash_Verge-Chained_Proxy](https://github.com/mihomo-selen/Clash_Verge-Chained_Proxy)
-   YAML Merge 静态住宅 IP
    示例：[imqixia/howtoisp](https://github.com/imqixia/howtoisp)
-   Mihomo `dialer-proxy`
    文档：<https://wiki.metacubex.one/en/config/proxies/dialer-proxy/>
-   Clash Verge Rev Merge
    配置文档：<https://clashvergerev.com/guide/merge>
-   Clash Verge Rev
    扩展配置合并规则：<https://github.com/clash-verge-rev/clash-verge-rev.github.io/blob/main/docs/guide/extend.md>

------------------------------------------------------------------------

**免责声明：**
本文仅用于网络配置与技术学习。请遵守所在地法律法规、代理服务商规定及目标网站服务条款。静态住宅
IP 不保证账号安全、平台推荐或免于风控。

---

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
