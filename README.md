# SocialHub V2 — 南梁教主个人社交导航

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

当前是单文件静态版。编辑 `index.html` 底部脚本中的两个数组：

- `const accounts = [...]`
- `const communities = [...]`

### 账号字段

| 字段 | 说明 |
|---|---|
| `platform` | 平台名称 |
| `name` | 卡片显示名称 |
| `description` | 简短介绍 |
| `id` | 平台账号 ID，用于显示和复制 |
| `url` | 真实主页 HTTPS 链接；未确认时留空 |
| `icon` / `iconClass` | 卡片图标与样式 |

主页链接为空时，卡片显示“主页链接待补充”，不会生成猜测链接。已有有效主页链接的卡片可整卡点击，并在新标签页打开；复制 ID 按钮独立工作。

### 社群字段

| 字段 | 说明 |
|---|---|
| `name` | 社群名称 |
| `subtitle` | 群号或入口说明 |
| `description` | 社群简介 |
| `id` | 可复制的群号（如 QQ 群号） |
| `url` | 直接加入链接（如 Telegram 邀请链接） |
| `qrUrl` | 二维码说明/查看页面链接 |
| `action` | 卡片按钮文字 |
| `icon` / `iconClass` | 卡片图标与样式 |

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
