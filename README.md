# NetScope · 网络实验室

[打开网络实验室](https://tangmusuoya7.github.io/network-lab/)

点击「一键检测」查看当前出口 IP 与网络响应时间。也可以用「查 IP」单独查询 IPv4 或 IPv6 地址。

## 如何看结果

- **公网 IP**　显示出口地址、估算位置、运营商和 ASN。代理分流时，不同站点可能看到不同的出口。
- **IP 纯净度**　显示 [IPQuery 风险分](https://ipquery.io/glossary/risk-score) 和 VPN、代理、Tor、数据中心标记。分数越高风险越高，暂无评分与 0 分含义不同。
- **延迟测试**　优先检测 Cloudflare，单次超时 8 秒。首个请求失败或采样中连续失败 3 次时，改测本站 GitHub Pages 并重新计数。备用目标连续失败 3 次会提前停止。每轮仅对界面标明的目标采样，最多 10 次，统计平均响应时间、抖动和失败次数。Google、GitHub、百度和哔哩哔哩各测 3 次。指定 IP 查询不会改变测速目标。

## 数据与隐私

查询时浏览器直接访问 IPQuery，失败时可能使用 ipapi.is、ipapi.co 或 ipify。手动输入的地址会提交给 IPQuery，失败时由 ipapi.is 补查。测速站点可见请求的来源 IP。

最近 30 条出口检测记录保存在当前浏览器，可在「历史记录」中清空。网页不会把检测记录写入 GitHub 仓库。

## 部署

纯 HTML、CSS 和 JavaScript，无需构建。GitHub Pages 从 main 分支根目录发布 index.html。
