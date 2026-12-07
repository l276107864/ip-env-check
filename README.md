# IP 环境检查

一个纯前端的网页，检查你的网络和浏览器在网站眼里像不像 IP 所在地的本地用户。10 项共 100 分，哪项不合格就告诉你怎么改。

所有检测都在浏览器里完成，没有后端，不收集任何数据。直接打开 `index.html`，或部署到任意静态托管（GitHub Pages、Vercel、Cloudflare Pages）即可。

## 检查项

| 项目 | 分值 | 怎么查 |
|---|---|---|
| DNS 没有泄露 | 12 | ip-api.com 的 EDNS 接口，看 DNS 服务器是否在中国大陆 |
| WebRTC 没有泄露真实 IP | 12 | 浏览器 WebRTC + Google STUN，读到的公网地址是否都是出口 |
| IPv6 没有绕过代理 | 6 | ipify 的 IPv6 接口 |
| ChatGPT、Claude 看到同一个出口 | 14 | 两个网站自己的 `/cdn-cgi/trace` |
| 出口是家庭宽带 | 14 | ipapi.is 的运营商 / ASN，按名称判断家宽还是机房 |
| IP 没有被标记为代理 | 8 | Shodan InternetDB 的标签 |
| 时区和 IP 所在地一致 | 14 | 浏览器时区 vs IP 时区（同一时差也算通过） |
| 首选语言和 IP 所在地一致 | 12 | `navigator.language` vs IP 国家常用语言 |
| 浏览器语言列表里没有中文 | 4 | `navigator.languages` |
| 网页拿不到你的真实位置 | 4 | Permissions API；可点「测试定位」实际取一次位置，和 IP 所在地比距离 |

查不到结果的项不计入总分。

页面顶部会汇总网页能拿到的真实 IP：分流时国内网站（ip.cn、腾讯的查 IP 接口）看到的国内 IP、WebRTC 泄露的公网地址、绕过代理的国内 IPv6。

另外会推断出口是「疑似 VPN」（多人共用、经常变）还是「固定 IP」：看运营商是机房还是家宽、有没有 VPN 标记、这次各网站看到的出口是否一致，以及这台设备最近 3 天测到过几个不同出口（只存在浏览器本地）。这是推断，不计分。另外会显示国内网站（ip.cn）看到的 IP，用来确认分流是否正常。

## 用到的公开接口

api.ipapi.is、chatgpt.com/cdn-cgi/trace、claude.ai/cdn-cgi/trace、my.ip.cn、r.inews.qq.com、vv.video.qq.com、edns.ip-api.com、api6.ipify.org、internetdb.shodan.io、stun.l.google.com。

## 许可

MIT
