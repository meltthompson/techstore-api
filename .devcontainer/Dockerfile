FROM mcr.microsoft.com/devcontainers/php:8.4-bookworm

RUN apt-get update && apt-get install -y libpq-dev \
    && docker-php-ext-install pdo_pgsql

RUN curl -sS https://get.symfony.com/cli/installer | bash \
    && mv /root/.config/symfony-cli/bin/symfony /usr/local/bin/symfony
