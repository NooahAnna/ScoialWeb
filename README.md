# SocialHub — 南梁教主个人社交导航

这是可直接部署的纯静态版本。

## 运行方式

- 本地预览：双击 `index.html` 即可，不需要 `preview.cmd`、Node.js、Python、开发服务器或数据库。
- Linux 服务器：将仓库克隆到 Nginx 的站点根目录即可。
- 页面不使用 fetch() 加载本地 JSON，也不依赖 CDN 或第三方脚本，因此 file:// 和 Nginx 静态访问都能正常运行。

## 部署到 Linux + Nginx

首次部署：

```bash
sudo mkdir -p /var/www/socialhub/public
sudo git clone https://github.com/NooahAnna/ScoialWeb.git /var/www/socialhub/public
```

Nginx 的站点配置将 root 指向：

```nginx
root /var/www/socialhub/public;
index index.html;

location / {
    try_files $uri $uri/ =404;
}
```

检查并重载 Nginx：

```bash
sudo nginx -t && sudo systemctl reload nginx
```

如果仓库已经克隆过，不要重复 clone；进入目录执行 git pull：

```bash
cd /var/www/socialhub/public
sudo git pull --ff-only
```

如果服务器站点目录已经有文件，先备份并确认目录内容，再执行 clone/pull，避免覆盖其他网站。

## 修改账号和社群

当前为单文件静态版，账号数据直接写在 index.html 底部的 script 中：

- const accounts = [...]
- const communities = [...]

修改 url 字段即可更新主页跳转。只填写本人确认过的 HTTPS 主页链接；留空时页面显示“主页链接待补充”，不会生成猜测链接。

## 当前链接状态

| 项目 | 当前配置 | 状态 |
|---|---|---|
| Bilibili 南梁教主 | https://space.bilibili.com/309540226 | 已有明确主页链接 |
| X / Seraphlet | https://x.com/NooahAnna | 已配置 |
| Telegram 群 | https://t.me/+cfF5RNoq3LtkMDll | 已配置邀请链接 |
| QQ 交流群 | 973836844 | 支持复制群号 |
| 抖音主号 / NooahAnna | 未填写 | 等待真实主页分享链接 |
| 抖音小号 / Seraphlet | 未填写 | 等待真实主页分享链接 |
| 快手 / NooahAnna | 未填写 | 等待真实主页分享链接 |
| 小红书 / Nooahanna | 未填写 | 等待真实主页分享链接 |

之前提供的抖音搜索页不是个人主页，因此没有被当作主页链接使用。

## 交互

- 配置了主页 URL 的账号卡片，整张卡片可点击并在新标签页打开。
- 账号 ID 复制按钮独立工作，不会触发主页跳转。
- 没有 URL 的账号卡片不会跳转，并明确显示待补充状态。
- QQ 群号可复制，Telegram 群可直接打开邀请链接。
- 桌面端三列、平板两列、手机单列布局。

## 文件说明

- index.html：完整网站。CSS、JS、图标和 Hero 插画均内嵌，不需要其他静态资源。
- README.md：本部署说明。

本仓库只放公开网页，不包含服务器密码、SSH 私钥、API Key 或本地开发工具。
