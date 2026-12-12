# NGINX · ModSecurity

[Dockerfile](Dockerfile) · [ModSecurity](https://github.com/owasp-modsecurity/ModSecurity) · [OWASP CRS](https://coreruleset.org/docs/) · [WordPress 插件](https://github.com/coreruleset/wordpress-rule-exclusions-plugin)

> [!IMPORTANT]
> WAF 默认关闭。下方配置启用阻断模式（`SecRuleEngine On`）。

## 🚀 启用

`default.conf`

```nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    client_max_body_size 50m;

    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsec/modsecurity.conf;
}
```

已有站点只需在 `server` 或 `location` 中加入两条 `modsecurity` 指令。

<details>
<summary>本地构建与验证</summary>

```sh
docker build -t nginx:local-waf nginx/waf
docker run -d --rm --name nginx-waf -p 127.0.0.1:8080:80 \
    -v "$PWD/default.conf:/etc/nginx/conf.d/default.conf:ro" \
    nginx:local-waf

docker exec nginx-waf nginx -t
curl -i http://127.0.0.1:8080/
docker logs nginx-waf
```

</details>

## ⚙️ 默认配置

| 项目 | 值 |
| --- | --- |
| 入站 / 出站异常阈值 | `30` / `16` |
| 请求体 / 不含文件部分 | 50 MiB / 512 KiB |
| PCRE 匹配上限 | `20000` |
| 审计日志 | `Off`，规则告警仍可写入 NGINX 错误日志 |

`plugins/anomaly-threshold-config.conf` 覆盖了 CRS 的默认阈值 `5` / `4`。

<details>
<summary>仅检测与审计日志</summary>

```sh
docker cp nginx-waf:/etc/nginx/modsec ./modsec
```

`modsec/modsecurity.conf`

```text
SecRuleEngine DetectionOnly
SecAuditEngine RelevantOnly
```

重建容器时加上 `-v "$PWD/modsec:/etc/nginx/modsec:ro"`。审计日志写入 `/var/log/modsec_audit.log`。

</details>

<details>
<summary>规则加载顺序与 WordPress 排除项</summary>

```text
/etc/nginx/modsec/
  crs-setup.conf
  plugins/*-config.conf
  plugins/*-before.conf
  rules/*.conf
  plugins/*-after.conf
```

WordPress 排除规则默认启用。关闭时，取消 `plugins/wordpress-rule-exclusions-config.conf` 末尾整条 `SecRule`（ID `9507010`）的注释。

</details>
