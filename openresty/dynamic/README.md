# OpenResty 动态模块镜像

该镜像为指定版本的 OpenResty/NGINX 编译动态模块，并将运行依赖和模块文件复制到 OpenResty 基础镜像中。

## 模块

| 模块 | 版本 | 文件 | 用途 |
|---|---:|---|---|
| OpenTelemetry | 0.1.2 | `ngx_otel_module.so` | W3C Trace Context 与 OTLP/gRPC 分布式追踪 |
| cache-purge | 4.0.2 | `ngx_http_cache_purge_module.so` | NGINX 缓存清理 |
| fancyindex | 0.6.0 | `ngx_http_fancyindex_module.so` | 可定制目录索引 |

模块安装目录：

```text
/usr/lib/openresty/modules/
```

## 构建

在仓库根目录执行：

```shell
docker build \
    --build-arg OPENRESTY_IMAGE=zzwsec/openresty \
    -t zzwsec/openresty:1.31.9.1-dynamic \
    openresty/dynamic
```

构建前应先构建或拉取 `zzwsec/openresty:1.31.9.1`（Dockerfile 默认 `OPENRESTY_IMAGE=openresty`，通过 `--build-arg` 指定实际仓库名）。默认构建结果以 `${OPENRESTY_IMAGE}:${RESTY_VERSION}` 为运行阶段基础镜像，并包含全部动态模块及其运行依赖。使用其他基础镜像时，必须同步覆盖 OpenResty、OpenSSL 和 PCRE2 版本参数。

主要构建参数：

| 参数 | 默认值 | 说明 |
|---|---|---|
| `ALPINE_IMAGE` | `alpine:3.25.0` | 动态模块构建阶段的 Alpine 基础镜像 |
| `OPENRESTY_IMAGE` | `openresty` | 最终运行阶段的基础镜像仓库名（与 `RESTY_VERSION` 拼接） |
| `RESTY_VERSION` | `1.31.9.1` | OpenResty 源码版本 |
| `RESTY_OPENSSL_VERSION` | `3.5.8` | 与基础镜像保持一致的 OpenSSL 源码版本 |
| `RESTY_PCRE_VERSION` | `10.49` | 与基础镜像保持一致的 PCRE2 源码版本 |
| `RESTY_J` | 空 | 并行编译任务数；空值使用 `nproc` |

模块源码参数：

| 参数 | 默认值 | 说明 |
|---|---|---|
| `OTEL_REPO` / `OTEL_REF` | `https://github.com/nginx/nginx-otel.git` / `v0.1.2` | OpenTelemetry 源码和版本 |
| `CACHE_PURGE_REPO` / `CACHE_PURGE_REF` | `https://github.com/nginx-modules/ngx_cache_purge.git` / `4.0.2` | cache-purge 源码和版本 |
| `FANCYINDEX_REPO` / `FANCYINDEX_REF` | `https://github.com/aperezdc/ngx-fancyindex.git` / `v0.6.0` | fancyindex 源码和版本 |

`RESTY_CONFIG_OPTIONS` 和 `RESTY_PCRE_OPTIONS` 也可通过 `--build-arg` 整体覆盖。动态模块的 NGINX 核心功能参数必须与基础镜像保持一致。

运行阶段在基础镜像上额外安装 `c-ares` 和 `libstdc++`。OpenTelemetry 模块通过基础镜像的私有 OpenSSL 共享库运行。

## 启用模块

`load_module` 必须位于 `nginx.conf` 主配置上下文，并置于 `events`、`http` 和 `stream` 配置块之前。模块可按需加载，无须全部启用。

```nginx
load_module /usr/lib/openresty/modules/ngx_otel_module.so;
load_module /usr/lib/openresty/modules/ngx_http_cache_purge_module.so;
load_module /usr/lib/openresty/modules/ngx_http_fancyindex_module.so;
```

检查配置：

```shell
docker run --rm \
    zzwsec/openresty:1.31.9.1-dynamic \
    openresty -t \
    -g 'load_module /usr/lib/openresty/modules/ngx_otel_module.so;'
```

## OpenTelemetry

OpenTelemetry 模块默认不发送追踪数据。启用追踪时须配置支持 OTLP/gRPC 的 Collector。

```nginx
http {
    otel_exporter {
        endpoint otel-collector:4317;
    }

    otel_service_name openresty;

    server {
        location / {
            otel_trace on;
            otel_trace_context propagate;
            proxy_pass http://backend;
        }
    }
}
```

## cache-purge

缓存键和清理键必须保持一致：

```nginx
http {
    proxy_cache_path /var/cache/openresty/proxy_cache
        levels=1:2
        keys_zone=content_cache:10m;

    server {
        location / {
            proxy_cache content_cache;
            proxy_cache_key "$scheme$host$request_uri";
            proxy_pass http://backend;
        }

        location ~ ^/purge(/.*)$ {
            allow 127.0.0.1;
            deny all;
            proxy_cache_purge content_cache "$scheme$host$1$is_args$args";
        }
    }
}
```

缓存清理接口不得直接暴露至公网。访问范围须通过 `allow`、`deny`、认证或内部网络进行限制。

## fancyindex

```nginx
http {
    server {
        location /downloads/ {
            alias /srv/downloads/;
            fancyindex on;
        }
    }
}
```

## 版本兼容

动态模块必须与运行时 OpenResty/NGINX ABI 兼容。`--with-compat` 不能替代 NGINX 版本匹配。

升级基础镜像后，必须同步更新 `RESTY_VERSION`、`RESTY_OPENSSL_VERSION` 和 `RESTY_PCRE_VERSION`，重新构建全部动态模块，并执行以下检查：

```shell
openresty -V
openresty -t
```

旧版本生成的 `.so` 文件不得直接复用于不同 NGINX 版本。
