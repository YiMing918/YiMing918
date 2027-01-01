# 你好，我是 YiMing918

个人开发者，喜欢把日常用的小工具做成能长期自己转下去的系统：自动更新、自动探活、自动修复，不靠人天天盯着。下面这些项目全部开源：网站类跑在 Cloudflare 免费额度里，规则与配置类由 GitHub Actions 自动更新、经 jsDelivr 永久链接分发。

## 直接用（打开就能用）

换手机、没人帮忙时，从这里找链接：

- **各站在线演示**：下面「我的项目」每一行末尾的演示链接，浏览器打开就能看（演示站只放示例数据）。
- **TVBox / 影视仓配置**（填到软件的「配置地址」）：`https://raw.githubusercontent.com/YiMing918/ym-tvbox/main/peter_tvbox_pro.json`
- **FlClash 规则**（FlClash → 覆写 → 通过 URL 导入）：`https://cdn.jsdelivr.net/gh/YiMing918/proxy-app-rules@main/mihomo/FlClash_override.js`
- **Bettbox 规则**（Bettbox 专用版，导入法见 proxy-app-rules 仓说明）：`https://cdn.jsdelivr.net/gh/YiMing918/proxy-app-rules@main/mihomo/Bettbox_override.js`
- **Via 主页图库**（选套后把网址填进 Via → 设置 → 通用 → 主页）：https://yiming918.github.io/via-home/套装库/图库.html

## 我的项目

- **[ym-blog](https://github.com/YiMing918/ym-blog)** — 个人博客系统：文章、说说、评论、后台管理，带自动探活与备份。（演示：https://blog.ymblog.cc.cd）
- **[ym-cf-panel](https://github.com/YiMing918/ym-cf-panel)** — Cloudflare 多账号面板：名下各账号的站点、用量、到期情况一处看清。（[在线演示](https://panel.ymblog.cc.cd)）
- **[ym-cfip](https://github.com/YiMing918/ym-cfip)** — Cloudflare 优选 IP：自动聚合、测速、按实测地区生成订阅链接。（[在线演示](https://cfip.ymblog.cc.cd)）
- **[ym-dash](https://github.com/YiMing918/ym-dash)** — 站点总览看板：所有站点每 30 分钟自动探活，状态一屏看清。（演示：https://dash.ymblog.cc.cd）
- **[ym-ip](https://github.com/YiMing918/ym-ip)** — IP 体检站：查 IP 的纯净度、风险和泄露情况。（演示：https://ip.ymblog.cc.cd）
- **[ym-mail](https://github.com/YiMing918/ym-mail)** — 免费域名邮箱：收发、别名、邀请码，全建在 Cloudflare 上。（演示：https://mail.ymblog.cc.cd）
- **[ym-nav](https://github.com/YiMing918/ym-nav)** — 个人导航站：收藏分类管理，带私密分类和链接测活。（演示：https://nav.ymblog.cc.cd）
- **[ym-pan](https://github.com/YiMing918/ym-pan)** — 网盘解析站：多家网盘的分享链接解析出直链，凭证只存自己的保险箱。（演示：https://pan.ymblog.cc.cd）
- **[ym-radar](https://github.com/YiMing918/ym-radar)** — 免费资源雷达：13 个栏目、4400+ 条，每 6 小时自动采集、验活、清理过期内容。（[在线演示](https://radar.ymblog.cc.cd)）
- **[ym-transfer](https://github.com/YiMing918/ym-transfer)** — 临时文件传输：文件传完 24 小时自动销毁，每个链接最多下载 3 次。（演示：https://transfer.ymblog.cc.cd）
- **[ym-tvbox](https://github.com/YiMing918/ym-tvbox)** — TVBox 配置管线：每日自动合并、验活、分类，总和版约 299 站/22 解析/12 直播，产出可直接导入的配置。
- **[via-home](https://github.com/YiMing918/via-home)** — Via 浏览器美化套装：主页主题与用户脚本多套可选，书签全部可自编。（演示：https://yiming918.github.io/via-home/）
- **[proxy-app-rules](https://github.com/YiMing918/proxy-app-rules)** — 代理客户端分流规则集：覆盖 11 个家族、39 个软件，AI 约 190 家走美国，738 款净化模块八平台默认装、核心 176 可选。

## 技术栈

主要折腾 Cloudflare（Pages / Workers / KV / D1 / R2 / Email Routing）＋ GitHub Actions 自动化，原则是：系统建好之后，没有人管它，它也能长期自己跑下去。
