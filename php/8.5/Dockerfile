# syntax=docker/dockerfile:1

ARG ALPINE_VERSION=3.25
ARG PHP_INI_DIR=/usr/local/etc/php

FROM alpine:${ALPINE_VERSION} AS builder

SHELL ["/bin/sh", "-euxo", "pipefail", "-c"]

ARG PHP_INI_DIR
ARG PHP_VERSION=8.5.13
ARG PHPREDIS_VERSION=6.3.0
ARG PHP_URL="https://www.php.net/distributions/php-${PHP_VERSION}.tar.xz"

# Use GNU libiconv for transliteration.
WORKDIR /usr/src/php
RUN apk add --no-cache \
        autoconf \
        argon2-dev \
        bzip2-dev \
        ca-certificates \
        coreutils \
        curl \
        curl-dev \
        file \
        freetype-dev \
        g++ \
        gcc \
        gettext-dev \
        gmp-dev \
        gnu-libiconv-dev \
        icu-dev \
        libc-dev \
        libjpeg-turbo-dev \
        libpng-dev \
        libsodium-dev \
        libwebp-dev \
        libxml2-dev \
        libxslt-dev \
        libzip-dev \
        linux-headers \
        make \
        oniguruma-dev \
        openldap-dev \
        openssl-dev \
        pkgconf \
        re2c \
        readline-dev \
        sqlite-dev \
        tar \
        unixodbc-dev \
        xz \
        zlib-dev \
    && curl -fsSL --connect-timeout 10 -Y 1024 "$PHP_URL" | tar -xJ --no-same-owner --strip-components=1 \
    && rm -f /usr/include/iconv.h

# An explicit prefix avoids NONE/ in php-fpm.conf.default.
RUN export \
        CFLAGS="-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64" \
        CPPFLAGS="-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64" \
        LDFLAGS="-Wl,-O1 -Wl,-z,relro,-z,now -pie" \
        PHP_UNAME="Linux - Docker" \
    && ./configure \
        --build="$(gcc -dumpmachine)" \
        --prefix=/usr/local \
        --sysconfdir="${PHP_INI_DIR%/php}" \
        --with-config-file-path="$PHP_INI_DIR" \
        --with-config-file-scan-dir="$PHP_INI_DIR/conf.d" \
        --enable-option-checking=fatal \
        --disable-cgi \
        --disable-phpdbg \
        --enable-bcmath \
        --enable-calendar \
        --enable-exif \
        --enable-fpm \
        --enable-gd \
        --enable-intl \
        --enable-mbstring \
        --enable-mysqlnd \
        --enable-pcntl \
        --enable-shmop \
        --enable-soap \
        --with-bz2 \
        --with-curl \
        --with-fpm-group=www-data \
        --with-fpm-user=www-data \
        --with-freetype \
        --with-gettext \
        --with-gmp \
        --with-iconv=/usr \
        --with-jpeg \
        --with-ldap \
        --with-mysqli \
        --with-openssl \
        --with-password-argon2 \
        --with-pdo-mysql \
        --with-pdo-sqlite \
        --with-pic \
        --with-readline \
        --with-sodium \
        --with-sqlite3 \
        --with-unixODBC \
        --with-webp \
        --with-xsl \
        --with-zip \
        --with-zlib \
    && make -j"$(nproc)" \
    && find . -type f -name '*.a' -delete \
    && make install

WORKDIR /usr/src/phpredis
RUN curl -fsSL --connect-timeout 10 -Y 1024 \
    "https://codeload.github.com/phpredis/phpredis/tar.gz/refs/tags/${PHPREDIS_VERSION}" \
        | tar -xz --no-same-owner --strip-components=1 \
    && export \
        CFLAGS="-fstack-protector-strong -fpic -O2" \
        CPPFLAGS="-fstack-protector-strong -fpic -O2" \
        LDFLAGS="-Wl,-O1 -Wl,-z,relro,-z,now" \
    && phpize \
    && ./configure --with-php-config=/usr/local/bin/php-config \
    && make -j"$(nproc)" \
    && make install

RUN rm -rf \
        /usr/local/bin/php-config \
        /usr/local/bin/phpize \
        /usr/local/include/php \
        /usr/local/lib/php/build \
        /usr/local/php/man \
    && find /usr/local -type f \( -perm /0111 -o -name '*.so' \) -exec sh -c ' \
        for f; do \
            if file "$f" | grep -q "ELF"; then \
                strip --strip-unneeded "$f"; \
            fi; \
        done \
    ' sh {} + \
    && mkdir -p "${PHP_INI_DIR}/conf.d" \
    && cp /usr/src/php/php.ini-production "${PHP_INI_DIR}/php.ini"

WORKDIR /usr/local/etc

# https://www.php.net/manual/zh/install.fpm.configuration.php
RUN <<'EOF'
cat <<'INNER_EOF' > /usr/local/bin/docker-php-entrypoint
#!/bin/sh
set -e

if [ "${1#-}" != "$1" ]; then
    set -- php-fpm "$@"
fi

exec "$@"
INNER_EOF
chmod +x /usr/local/bin/docker-php-entrypoint

mv php-fpm.conf.default php-fpm.conf
rm -f php-fpm.d/*.conf php-fpm.d/www.conf.default

cat <<'INNER_EOF' > php-fpm.d/00-global.conf
[global]
error_log = /proc/self/fd/2
log_limit = 8192
daemonize = no
INNER_EOF

cat <<'INNER_EOF' > php-fpm.d/10-www.conf
[www]
listen = 9000
listen.backlog = 1024

pm = dynamic
pm.max_children = 6
pm.start_servers = 2
pm.min_spare_servers = 2
pm.max_spare_servers = 3
pm.max_requests = 500

request_terminate_timeout = 60s
request_slowlog_timeout = 5s
request_slowlog_trace_depth = 20
slowlog = /proc/self/fd/2

; FPM closes stdout on startup.
access.log = /proc/self/fd/2
access.format = "%R - %u %t \"%m %r\" %s %{milli}dms %{kilo}MKiB"
clear_env = no
catch_workers_output = yes
decorate_workers_output = no
security.limit_extensions = .php
INNER_EOF

cat <<'INNER_EOF' > "${PHP_INI_DIR}/conf.d/00-fpm.ini"
fastcgi.logging = Off
INNER_EOF

cat <<'INNER_EOF' > "${PHP_INI_DIR}/conf.d/10-opcache.ini"
[opcache]
opcache.enable = 1
opcache.enable_cli = 0
opcache.memory_consumption = 128
opcache.interned_strings_buffer = 16
opcache.max_accelerated_files = 20000
opcache.validate_timestamps = 1
opcache.revalidate_freq = 1
opcache.save_comments = 1
opcache.jit = disable
opcache.jit_buffer_size = 0
INNER_EOF

cat <<'INNER_EOF' > "${PHP_INI_DIR}/conf.d/15-performance.ini"
memory_limit = 128M
INNER_EOF

cat <<'INNER_EOF' > "${PHP_INI_DIR}/conf.d/20-security.ini"
cgi.fix_pathinfo = 0
user_ini.filename = ""
expose_php = Off
display_errors = Off
display_startup_errors = Off
allow_url_fopen = Off

session.use_strict_mode = 1
session.use_only_cookies = 1
session.cookie_secure = 1
session.cookie_httponly = 1
session.cookie_samesite = Lax
INNER_EOF

cat <<'INNER_EOF' > "${PHP_INI_DIR}/conf.d/30-timezone.ini"
date.timezone = ${TZ}
INNER_EOF

cat <<'INNER_EOF' > "${PHP_INI_DIR}/conf.d/40-redis.ini"
extension = redis.so
INNER_EOF
EOF

FROM alpine:${ALPINE_VERSION}

ARG PHP_INI_DIR

ENV TZ=Asia/Shanghai \
    PHP_INI_DIR=${PHP_INI_DIR}

WORKDIR /var/www/html

COPY --from=builder /usr/local/ /usr/local/

RUN set -eux -o pipefail \
    && adduser -u 82 -D -S -G www-data www-data \
    && run_deps="$( \
        scanelf --needed --nobanner --format '%n#p' --recursive /usr/local \
            | tr ',' '\n' \
            | sort -u \
            | awk 'NF && system("[ -e /usr/local/lib/" $1 " ]") != 0 { print "so:" $1 }' \
    )" \
    && apk add --no-cache $run_deps ca-certificates tzdata

USER www-data

RUN php-fpm -t

EXPOSE 9000
STOPSIGNAL SIGQUIT
ENTRYPOINT ["docker-php-entrypoint"]
CMD ["php-fpm"]
