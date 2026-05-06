FROM php:8.3-fpm-alpine

RUN apk add --no-cache \
        git \
        unzip \
        icu-dev \
        libpq-dev \
        oniguruma-dev \
        linux-headers \
        $PHPIZE_DEPS

RUN docker-php-ext-install -j$(nproc) \
        intl \
        pdo_pgsql \
        opcache

RUN pecl install redis \
    && docker-php-ext-enable redis

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

COPY <<'EOF' /usr/local/etc/php/conf.d/zz-symfony-dev.ini
memory_limit = 512M
realpath_cache_size = 4096K
realpath_cache_ttl = 600
opcache.enable = 1
opcache.enable_cli = 0
opcache.validate_timestamps = 1
EOF

WORKDIR /var/www/app

EXPOSE 9000

CMD ["php-fpm"]