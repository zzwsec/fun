# OpenResty · LuaRocks

[Dockerfile](Dockerfile) · [基础镜像](../static/)

运行镜像预装以下模块，不含 `luarocks` 命令。

| Rock | `require` |
| --- | --- |
| luaossl | `openssl` |
| lapis | `lapis` |
| lua-resty-mlcache | `resty.mlcache` |
| lua-resty-jit-uuid | `resty.jit-uuid` |
| luasql-mysql | `luasql.mysql` |

## 🔨 构建

```sh
docker build -t openresty:local-luarocks openresty/luarocks
docker run --rm openresty:local-luarocks openresty -t
```

<details>
<summary>验证 LuaJIT 模块</summary>

```sh
docker run --rm openresty:local-luarocks luajit -e '
    assert(require("openssl"))
    assert(require("lapis"))
    local uuid = assert(require("resty.jit-uuid"))
    uuid.seed()
    assert(uuid.is_valid(uuid.generate_v4()))
    local mysql = assert(require("luasql.mysql"))
    assert(mysql.mysql()):close()
    print("rocks ok")
'
```

`resty.mlcache` 依赖 `ngx` 和 `lua_shared_dict`，需在 OpenResty 请求中验证。

</details>
