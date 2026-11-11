# Forward Widget

自托管的 [Forward App](https://apps.apple.com/app/id6503940939) 模块托管平台。上传 `.js` 小组件或 `.fwd` 订阅文件，自动生成可在 Forward App 中导入的订阅链接。

本仓库是个人维护的 [RoaycL/forward-widget](https://github.com/RoaycL/forward-widget)，代码源自 [InchStudio/forward-widget-hub](https://github.com/InchStudio/forward-widget-hub)。后续维护统一在本仓库进行。

它是模块托管平台；另一个仓库 [RoaycL/ForwardWidgets](https://github.com/RoaycL/ForwardWidgets) 保存 `.fwd` 订阅内容，两者用途不同。

## 功能特性

- **拖拽上传** — 支持 `.js` 和 `.fwd` 文件的拖拽或点击上传
- **URL 转存** — 粘贴远程 `.js` / `.fwd` 链接，一键转存到平台
- **自动解析 .fwd** — 自动下载 `.fwd` 中引用的所有依赖模块并转存
- **元数据识别** — 从 JS 文件中自动解析 `WidgetMetadata`（标题、版本、作者等）
- **加密模块支持** — 自动识别 FWENC1 加密格式
- **合集管理** — 模块自动归入合集，支持增删改查和版本更新
- **订阅链接** — 每个合集自动生成 `.fwd` 订阅链接，Forward App 可直接导入
- **无需注册** — 首次上传自动生成管理令牌，凭链接即可管理

## 部署方式

支持两种部署方式，任选其一：

| | Cloudflare | Docker |
|---|---|---|
| 存储 | D1 + R2 | SQLite + 本地文件 |
| 费用 | 免费额度内零成本 | 需要自备服务器 |
| 适合 | 无服务器、想省事 | 有服务器、想完全自控 |

---

### 方式一：Cloudflare Workers 部署

需要 Node.js、npm 和具有 Workers、D1、R2 权限的 Cloudflare 账号。先克隆并安装依赖：

```bash
git clone https://github.com/RoaycL/forward-widget.git
cd forward-widget
npm ci
npx wrangler login
```

在 `wrangler.toml` 中核对 Worker 名称、D1 数据库 ID 和 R2 桶名。配置文件中的 ID 属于已有部署，新部署需要填入自己账号的资源；继续维护现有部署时，应保留原绑定，避免连接到空数据库。

首次部署且账号中还没有对应资源时，创建 D1 和 R2：

```bash
npx wrangler d1 create forward-widget-hub-db
npx wrangler r2 bucket create forward-widget-hub-storage
```

将返回的 D1 ID 写入 `wrangler.toml` 的 `database_id`，确认绑定名仍为 `DB`、`STORAGE`。已有同名资源时直接复用实际 ID，无需重新创建。资源名保留历史的 `forward-widget-hub-*`，与 GitHub 仓库名相互独立。

初始化表结构、构建并部署：

```bash
npx wrangler d1 execute forward-widget-hub-db --remote --file=d1-schema.sql
npm run build:cf
npx wrangler deploy
```

更新代码后重新运行最后两条命令。当前仓库不含 GitHub Actions 自动部署工作流；如需自动部署，可另外在 Cloudflare 配置本仓库的 Git 集成。命令说明见 [Wrangler 官方文档](https://developers.cloudflare.com/workers/wrangler/commands/) 与 [D1 命令文档](https://developers.cloudflare.com/d1/wrangler-commands/)。

---

### 方式二：Docker 部署

#### 1. 克隆项目

```bash
git clone https://github.com/RoaycL/forward-widget.git
cd forward-widget
```

#### 2. 启动服务

```bash
docker compose up -d
```

启动完成后访问 http://localhost:3000 即可使用。

#### 3. 使用自定义域名

如果你有域名（比如 `https://widget.example.com`），需要修改 `docker-compose.yml` 中的 `SITE_URL`，让生成的链接指向正确的地址：

```yaml
services:
  forward-widget-hub:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - ./data:/data
    environment:
      - SITE_URL=https://widget.example.com
    restart: unless-stopped
```

然后重新启动：

```bash
docker compose up -d --build
```

#### 4. 配置 HTTPS（推荐）

用 Nginx 做反向代理，加上 SSL 证书：

```nginx
server {
    listen 443 ssl;
    server_name widget.example.com;

    ssl_certificate     /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        client_max_body_size 10m;
    }
}
```

#### 数据备份

Docker 部署的数据存储在项目根目录的 `./data` 文件夹。复制前先用 `docker compose stop` 停止写入，再备份整个目录（包括可能存在的 SQLite WAL 文件），完成后运行 `docker compose start`：

```
data/
├── db.sqlite           # 数据库
└── modules/
    └── <collection>/
        └── widget.js   # 模块文件
```

## 访问密码（可选）

设置 `ACCESS_PASSWORD` 环境变量即可为首页启用密码保护。不设置则无需密码。

**Docker** — 在 `docker-compose.yml` 的 `environment` 中添加：

```yaml
environment:
  - ACCESS_PASSWORD=你的密码
```

**Cloudflare** — 在 Cloudflare Dashboard → Workers → Settings → Variables 中添加 `ACCESS_PASSWORD`。

> 密码保护范围：首页上传界面和管理接口。模块下载链接、订阅链接等公开接口不受影响。

## 管理后台（可选）

设置 `ADMIN_PASSWORD` 环境变量即可启用管理后台，访问 `/admin` 登录后可查看和删除所有用户上传的合集。

**Docker** — 在 `docker-compose.yml` 的 `environment` 中添加：

```yaml
environment:
  - ADMIN_PASSWORD=你的管理员密码
```

**Cloudflare** — 在 Cloudflare Dashboard → Workers → Settings → Variables 中添加 `ADMIN_PASSWORD`。

> `ADMIN_PASSWORD` 与 `ACCESS_PASSWORD` 相互独立，可以设置不同的密码。

## 使用方式

1. **上传模块** — 将 `.js` 文件拖入上传区域，或粘贴远程链接点击「转存」
2. **保存令牌** — 首次上传会生成管理链接，**务必保存**（丢失无法找回）
3. **复制订阅链接** — 上传成功后复制生成的 `.fwd` 订阅链接
4. **导入 Forward** — 在 Forward App 中粘贴订阅链接即可导入

## .fwd 文件格式

`.fwd` 是一个 JSON 文件，定义了一组小组件的集合。上传后平台会自动下载所有引用的 `.js` 文件并转存：

```json
{
  "title": "我的小组件合集",
  "description": "一些实用的小组件",
  "icon": "https://example.com/icon.png",
  "widgets": [
    {
      "title": "天气组件",
      "version": "1.0.0",
      "url": "https://example.com/weather.js"
    },
    {
      "title": "日历组件",
      "url": "https://example.com/calendar.js"
    }
  ]
}
```

## 技术栈

- [Next.js](https://nextjs.org/) 16 + React 19
- [Tailwind CSS](https://tailwindcss.com/) 4
- SQLite / Cloudflare D1（数据库）
- 本地文件系统 / Cloudflare R2（文件存储）

## License

上游 README 声明使用 MIT。源码来源见 [InchStudio/forward-widget-hub](https://github.com/InchStudio/forward-widget-hub)；本仓库当前未附独立的 `LICENSE` 文件。
