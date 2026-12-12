# OpenResty · 动态模块

[Dockerfile](Dockerfile) · [基础镜像](../static/)

按需写入 `/etc/openresty/nginx.conf`，放在 `events` 之前。`*.main` 在 `http` 之后才读入，加载模块会报错。

```nginx
load_module /usr/lib/openresty/modules/ngx_otel_module.so;
load_module /usr/lib/openresty/modules/ngx_http_cache_purge_module.so;
load_module /usr/lib/openresty/modules/ngx_http_fancyindex_module.so;
```

## 🔨 构建

```sh
docker build -t openresty:local-dynamic openresty/dynamic
```

`OPENRESTY_IMAGE` 默认用 `zzwsec/openresty`。替换时需匹配 OpenResty、OpenSSL、PCRE2 版本和 NGINX 编译参数。

```sh
docker run --rm openresty:local-dynamic openresty -t \
    -g 'load_module /usr/lib/openresty/modules/ngx_otel_module.so;'
```

## 🧩 站点示例

任选一段写入 `/etc/openresty/conf.d/default.conf`。`backend` 替换为上游地址。

<details>
<summary>OpenTelemetry</summary>

`endpoint` 填 Collector 的 OTLP/gRPC 地址。

```nginx
otel_exporter {
    endpoint otel-collector:4317;
}

otel_service_name openresty;

server {
    listen 80;

    location / {
        otel_trace on;
        otel_trace_context propagate;
        proxy_pass http://backend;
    }
}
```

</details>

<details>
<summary>cache-purge</summary>

在容器内请求 `/purge/foo?a=1` 清理 `/foo?a=1`，Host 和协议须与原请求一致。

```nginx
proxy_cache_path /var/cache/openresty/proxy_cache
    levels=1:2
    keys_zone=content_cache:10m;

server {
    listen 80;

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
```

</details>

<details>
<summary>fancyindex</summary>

```nginx
server {
    listen 80;

    location /downloads/ {
        alias /srv/downloads/;
        fancyindex on;
    }
}
```

</details>
