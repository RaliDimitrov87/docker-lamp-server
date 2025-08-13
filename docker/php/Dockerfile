FROM php:8.3-apache

# build args for host UID/GID
ARG PUID=1000
ARG PGID=1000

ENV DEBIAN_FRONTEND=noninteractive

# install system deps
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       default-mysql-client git curl unzip libzip-dev zlib1g-dev libpng-dev libjpeg-dev libfreetype6-dev \
       libicu-dev libxml2-dev libonig-dev libmagickwand-dev imagemagick pkg-config \
       libmemcached-dev libsasl2-dev libssl-dev ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Install Node.js 20.x (LTS)
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
    && apt-get install -y nodejs

# php ext: configure and install
RUN docker-php-ext-configure gd --with-jpeg --with-freetype \
    && docker-php-ext-install -j$(nproc) pdo_mysql zip intl xml mbstring opcache gd

# install pecl extensions: redis, memcached, imagick
RUN pecl channel-update pecl.php.net \
    && pecl install redis-5.3.8 || pecl install redis \
    && pecl install memcached-3.2.0 || pecl install memcached \
    && pecl install imagick || true \
    && docker-php-ext-enable redis memcached imagick || true

# enable apache mods
RUN a2enmod rewrite headers

# create a user that matches host UID/GID and set permissions
RUN groupadd -g ${PGID} devgroup || true \
    && useradd -u ${PUID} -g ${PGID} -m devuser || true \
    && usermod -a -G www-data devuser \
    && chown -R devuser:devgroup /var/www

WORKDIR /var/www/html

# install composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer \
    && chmod +x /usr/local/bin/composer

# Install Symfony CLI
RUN curl -sS https://get.symfony.com/cli/installer | bash && \
    mv /root/.symfony5/bin/symfony /usr/local/bin/symfony


# install git
RUN apt-get update && apt-get install -y --no-install-recommends git && rm -rf /var/lib/apt/lists/*

# fix timezone / locales if needed (optional)

EXPOSE 80

# default command
CMD ["apache2-foreground"]