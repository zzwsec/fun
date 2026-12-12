# fun

Alpine 镜像 · `linux/amd64` · `linux/arm64`

[![nginx](https://github.com/zzwsec/fun/actions/workflows/nginx.yaml/badge.svg?branch=main)](https://github.com/zzwsec/fun/actions/workflows/nginx.yaml)
[![openresty](https://github.com/zzwsec/fun/actions/workflows/openresty.yaml/badge.svg?branch=main)](https://github.com/zzwsec/fun/actions/workflows/openresty.yaml)
[![php](https://github.com/zzwsec/fun/actions/workflows/php.yaml/badge.svg?branch=main)](https://github.com/zzwsec/fun/actions/workflows/php.yaml)

## 📦 镜像

| Docker Hub | 标签 / 后缀 | 用途 |
| --- | --- | --- |
| [zzwsec/nginx](https://hub.docker.com/r/zzwsec/nginx) | [`latest`](nginx/base/) | 静态版 |
| | [`-dynamic`](nginx/base/) | njs、图像过滤 |
| | [`-waf`](nginx/waf/) | ModSecurity、OWASP CRS |
| | [`-debug`](nginx/debug/Dockerfile) | 调试日志 |
| [zzwsec/openresty](https://hub.docker.com/r/zzwsec/openresty) | [`latest`](openresty/static/) | 静态版 |
| | [`-dynamic`](openresty/dynamic/) | 追踪、缓存清理、目录索引 |
| | [`-luarocks`](openresty/luarocks/) | 预装 Lua 模块 |
| [zzwsec/php](https://hub.docker.com/r/zzwsec/php) | [`latest` · `8.5`](php/8.5/) | PHP-FPM · [NGINX 配置](php/8.5/nginx.conf) |

静态版和 PHP 也可指定完整版本号。其他变体在版本号后加后缀，如 `zzwsec/nginx:1.31.11-waf`。

## 🔨 构建

- 本地命令从仓库根目录执行。[PHP 官方镜像扩展示例](php/8.5-official/Dockerfile) 不参与自动构建。
- [NGINX Debug](https://github.com/zzwsec/fun/actions/workflows/nginx-debug.yaml) 仅手动构建，可指定版本。其余镜像重建同一版本时，在 [Actions](https://github.com/zzwsec/fun/actions) 勾选 `force_build`。
