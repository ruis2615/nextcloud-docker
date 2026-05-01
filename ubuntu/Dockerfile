FROM ubuntu:24.04

RUN apt update \
    && apt install -y \
        wget \
        locales \
        apache2 \
        php \
        php-xml \
        php-cgi \
        php-cli \
        php-mysql \
        php-mbstring \
        php-gd \
        php-curl \
        php-zip \
        php-imagick \
        php-gmp \
        php-intl \
        php-bcmath \
        php-apcu \
        ffmpeg \
        zip \
        libmagickcore-6.q16-6-extra \
        redis-server \
        php-redis \
    && locale-gen ja_JP.UTF-8 \
    && echo "export LANG=ja_JP.UTF-8" >> ~/.bashrc

WORKDIR /tmp

RUN wget https://download.nextcloud.com/server/releases/latest.zip \
    && unzip latest.zip -d /var/www/html/ \
    && rm latest.zip \
    && chown -R www-data:www-data /var/www/html/nextcloud/