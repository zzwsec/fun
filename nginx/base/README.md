# NGINX

[Dockerfile](Dockerfile) · [WAF](../waf/) · [Debug](../debug/Dockerfile)

`latest` 对应 `static`，本地省略 `--target` 时构建 `dynamic`。

## 🔨 构建

```sh
docker build --target static -t nginx:local nginx/base
docker build --target dynamic -t nginx:local-dynamic nginx/base
```

<details>
<summary>多架构构建与推送</summary>

```sh
NGINX_VERSION=1.31.11

docker buildx build --platform linux/amd64,linux/arm64 --target static \
    --build-arg NGINX_VERSION="$NGINX_VERSION" \
    --tag "zzwsec/nginx:$NGINX_VERSION" --tag zzwsec/nginx:latest \
    --push nginx/base

docker buildx build --platform linux/amd64,linux/arm64 --target dynamic \
    --build-arg NGINX_VERSION="$NGINX_VERSION" \
    --tag "zzwsec/nginx:${NGINX_VERSION}-dynamic" \
    --push nginx/base
```

</details>

## 🧩 动态模块

在 `nginx.conf` 的 `events` 之前按需加载 njs 和图像过滤模块。

```nginx
load_module /usr/lib/nginx/modules/ngx_http_js_module.so;
load_module /usr/lib/nginx/modules/ngx_stream_js_module.so;
load_module /usr/lib/nginx/modules/ngx_http_image_filter_module.so;
```
