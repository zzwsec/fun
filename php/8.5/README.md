# PHP 8.5 · FPM

[Dockerfile](Dockerfile) · [FPM 配置](https://www.php.net/manual/zh/install.fpm.configuration.php) · [OPcache](https://www.php.net/manual/zh/opcache.configuration.php)

从 `8.5.13` 起只跟进 8.5 系列的最新补丁。默认按 **1 GiB** 配置，最多 6 个子进程。

## 🔨 构建与配置检查

```sh
docker build -t php:local php/8.5
docker run --rm --memory=1g php:local -tt
```

## ⚙️ 进程池

- `dynamic` 初始 2 个子进程，保留 2–3 个空闲进程。每个子进程处理 500 次请求后回收。
- 慢日志阈值 5 秒，请求超时 60 秒。访问日志末两列是耗时（ms）和 PHP 峰值内存（KiB）。

<details>
<summary>调整 <code>pm.max_children</code> · 1–8 GiB 对照表与 4 GiB 示例</summary>

用容器内存的 75% 除以 `memory_limit` 粗估进程上限。余量留给 OPcache（128 MiB）、扩展和系统开销。

| 容器内存 | `memory_limit = 128M` | `memory_limit = 256M` |
| ---: | ---: | ---: |
| 1 GiB | **6** | 3 |
| 2 GiB | 12 | 6 |
| 4 GiB | 24 | 12 |
| 8 GiB | 48 | 24 |

请求持续排队，且 CPU、内存和数据库连接都有余量时，再增加子进程。

以 **4 GiB、单请求 256M** 为例，挂载以下两个文件后重启 FPM。

`/usr/local/etc/php-fpm.d/99-site.conf`

```ini
[www]
pm.max_children = 12
pm.start_servers = 4
pm.min_spare_servers = 3
pm.max_spare_servers = 6
```

`/usr/local/etc/php/conf.d/99-site.ini`

```ini
memory_limit = 256M
```

</details>

## 🔒 NGINX 与站点

将 [nginx.conf](nginx.conf) 中的 `example.com` 换成站点域名。HTTP 以 308 跳转到 HTTPS，PHP 入口仅限 `/index.php`。

两个容器加入同一自定义网络。NGINX 通过 `php:9000` 访问 FPM，`9000` 无需映射到宿主机。

| 容器 | 只读挂载路径 | 内容 |
| --- | --- | --- |
| PHP | `/var/www/html` | 项目根目录 |
| NGINX | `/var/www/html/public` | 项目的 `public` 目录 |
| NGINX | `/etc/nginx/nginx.conf` | 站点配置 |
| NGINX | `/etc/nginx/tls/` | `fullchain.pem`、`privkey.pem` |

按需给 `www-data`（UID 82）开放 `storage`、`bootstrap/cache` 的写权限。

- PHP 原生会话 Cookie 启用 `Secure`、`HttpOnly`、`SameSite=Lax`。
- FPM 保留容器环境变量，忽略 `.user.ini`，关闭 `allow_url_fopen`。
- OPcache 按请求检查文件变化，间隔 1 秒。切换发布目录软链接后重载 FPM。
- 单文件 `2M`，POST 和 NGINX 请求体上限均为 `8M`。
