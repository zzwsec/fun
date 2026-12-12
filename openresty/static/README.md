# OpenResty

[Dockerfile](Dockerfile) · [OpenResty 中文](https://openresty.org/cn/) · [动态模块](../dynamic/) · [LuaRocks](../luarocks/)

静态编入 Brotli、Zstandard 和 ACME，使用独立的 OpenSSL 3 和 PCRE2。

## 🔨 构建

```sh
docker build -t openresty:local openresty/static
docker run --rm openresty:local openresty -V
docker run --rm openresty:local openresty -t
```

编译并发默认取 `nproc`，可用 `--build-arg RESTY_J=8` 覆盖。

## 📁 目录

| 路径 | 内容 |
| --- | --- |
| `/etc/openresty/nginx.conf` | 主配置 |
| `/etc/openresty/conf.d/*.main` | 顶层，位于 `http` 之后 |
| `/etc/openresty/conf.d/*.conf` | `http` 块内 |
| `/usr/share/openresty/html/` | 静态文件 |
| `/var/cache/openresty/` | 临时文件与 ACME 状态 |
| `/usr/lib/openresty/` | LuaJIT、Lua 模块及私有库 |

`nginx` 指向 `openresty`。访问日志写入 stdout，错误日志写入 stderr。
