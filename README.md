# SocialHub V2.1 — 南梁教主个人社交导航

一个纯静态、响应式的个人社交导航页。桌面端采用横向 Hero 与六列账号卡片；手机端采用纵向 Hero、双列账号卡片和双列社群卡片。视觉延续粉紫色、猫咪女仆插画与柔和二次元风格。

## 在线地址

- https://social.noahanna.online/

## 页面内容

- 首页 Hero：品牌标题、简介、账号和社群快捷入口。
- 社交账号：抖音主号、抖音小号、快手、Bilibili、小红书、X。
- 社群入口：QQ 交流群、微信群、Telegram 群。
- 页脚：SocialHub 品牌说明。

## 运行方式

- 本地预览：直接用浏览器打开 `index.html`。
- Linux 服务器：由 Nginx 直接提供静态文件。
- 不需要 Node.js、Python、数据库、后端服务或 CDN。
- 页面样式、脚本和 Hero 插画均内嵌在 `index.html` 中。

## Linux + Nginx 部署

网站目录：

```text
/var/www/socialhub/public/
└── index.html
```

Nginx 对应配置：

```nginx
root /var/www/socialhub/public;
index index.html;

location / {
    try_files $uri $uri/ =404;
}
```

首次部署（仅在目标目录尚不存在且为空时执行）：

```bash
sudo mkdir -p /var/www/socialhub/public
sudo git clone https://github.com/NooahAnna/ScoialWeb.git /var/www/socialhub/public
```

已有仓库时更新：

```bash
cd /var/www/socialhub/public
sudo git pull --ff-only
```

如果服务器目录已有手动修改，先检查 `git status --short` 并备份，再决定如何同步，不要使用强制覆盖命令。

Nginx 配置修改后：

```bash
sudo nginx -t && sudo systemctl reload nginx
```

## 修改账号与社群数据

V2.1 将卡片由 JavaScript 动态生成改为可直接抓取的静态 HTML。账号和社群卡片分别位于 index.html 的 account-list、community-list 容器中，每个 article 为一张独立卡片；增删时复制或删除整张卡片即可。

- 修改名称、平台、描述、ID 时，同步修改可见文字及复制按钮 data-copy。
- 有真实主页 URL 的账号使用 account-main 的 a 标签，保留 target="_blank"、rel="noopener noreferrer"；没有 URL 的账号使用 div，显示主页链接待补充。
- 社群二维码及加入链接位于 community-actions 中。
- 新增已确认的个人主页时，同步更新 JSON-LD Person.sameAs、llms.txt 中的主页链接及本 README；群邀请链接不属于 sameAs。
- 更新正文或重要入口后，同步修改 sitemap.xml 的 lastmod 为实际更新日期。
- 保留静态 HTML 为页面事实来源，不再维护重复的 JavaScript 数据数组。

## 当前账号数据

| 平台 | 名称 | ID / 用户名 | 主页状态 |
|---|---|---|---|
| 抖音主号 | 南梁教主 | NooahAnna | 待补真实主页链接 |
| 抖音小号 | 小七 | Seraphlet | 待补真实主页链接 |
| 快手 | 小七 | NooahAnna | 待补真实主页链接 |
| Bilibili | 南梁教主 | 309540226 | https://space.bilibili.com/309540226 |
| 小红书 | 小七 | Nooahanna | 待补真实主页链接 |
| X | Seraphlet | @NooahAnna | https://x.com/NooahAnna |

抖音搜索页不是个人主页，因此两个抖音主页地址继续留空，等待本人提供真实分享链接。

## 当前社群入口

| 社群 | 当前入口 |
|---|---|
| QQ 交流群 | 群号 973836844；复制群号；查看二维码：[Memos 二维码记录](https://memo.noahanna.online/memos/carzWxqFzTdyC44jypn9YM) |
| 微信群 | 查看二维码：[Memos 二维码记录](https://memo.noahanna.online/memos/jW7eZCgajS6NSbop3mEJSA) |
| Telegram 群 | [直接加入](https://t.me/+cfF5RNoq3LtkMDll) |

二维码按钮打开对应的 Memos 记录页面，不在网站中复制或缓存二维码图片。若 Memos 记录的访问权限或内容发生变化，需要同步检查导航页入口。

## 响应式布局

- 宽屏桌面：六列账号卡片、三列社群卡片。
- 中等屏幕：三列账号卡片。
- 手机：两列账号卡片、两列社群卡片；Hero 改为适合窄屏的纵向布局。
- 支持键盘焦点、复制状态提示和减少动态效果偏好。

## 安全与维护

- 只填写本人确认的公开主页和群组入口。
- 所有外部链接使用 HTTPS；新标签页链接使用 `rel="noopener noreferrer"`。
- 不把服务器密码、SSH 私钥、API Key 或其他凭证提交到仓库。
- 本仓库只保存公开静态网站文件。

## SEO / GEO（生成式搜索优化）

V2.1 保持原有主题和交互，新增 canonical、title、description、Open Graph、X 卡片基础元数据，以及 WebSite / ProfilePage / Person JSON-LD。正文加入可见的品牌介绍及常见问题；不依赖 JavaScript 即可读取账号与群组卡片。

| 文件 | 用途 |
|---|---|
| robots.txt | 公开页面抓取规则及 sitemap 入口；允许 OAI-SearchBot，拒绝 GPTBot、ClaudeBot 的抓取请求（遵循规则的爬虫才受约束） |
| sitemap.xml | 网站地图 |
| favicon.ico | 多尺寸网站图标（16/32/48/64 px） |
| favicon-96x96.png | PNG 网站图标，供搜索引擎及浏览器使用 |
| apple-touch-icon.png | Apple 设备桌面图标（180×180） |
| favicon.svg | 同款图标，兼容旧引用 |
| llms.txt | 可选的 AI 阅读摘要；不是主流搜索引擎保证采用的收录协议 |
| e3b06f21a7cd4e829f51b6a8c09d427f.txt | IndexNow 公共验证文件，不是私密凭证 |

### 部署后检查

~~~bash
cd /var/www/socialhub/public
sudo git pull --ff-only
curl -fsS https://social.noahanna.online/robots.txt
curl -fsS https://social.noahanna.online/sitemap.xml
curl -fsS https://social.noahanna.online/llms.txt
curl -fsS https://social.noahanna.online/e3b06f21a7cd4e829f51b6a8c09d427f.txt
~~~

无需修改或重载 Nginx（前提是现有静态文件配置正常）。在 Bing Webmaster Tools、Google Search Console 完成站点验证并提交 sitemap；可按平台支持情况提交首页 URL。百度收录以百度搜索资源平台的实际资格和验证情况为准。

确认 IndexNow 验证文件可从公网读取后，可执行：

~~~bash
curl -G 'https://api.indexnow.org/indexnow' \
  --data-urlencode 'url=https://social.noahanna.online/' \
  --data-urlencode 'key=e3b06f21a7cd4e829f51b6a8c09d427f'
~~~

IndexNow 只通知支持该协议的搜索引擎，不等于收录或排名保证。Google Search Console 需单独提交。AI 搜索抓取、收录与引用由服务决定，llms.txt 和结构化数据也不保证被采纳。

参考：
- https://developers.google.com/search/docs/appearance/ai-features
- https://developers.google.com/search/docs/appearance/structured-data/profile-page
- https://platform.openai.com/docs/bots
- https://www.indexnow.org/documentation
