FROM php:5.6-apache

# Install ekstensi MySQL
RUN docker-php-ext-install mysqli
RUN docker-php-ext-install mysql
RUN docker-php-ext-install pdo pdo_mysql

# Enable mod_rewrite
RUN a2enmod rewrite

# Buat direktori untuk error log
RUN mkdir -p /var/log/php && chmod 777 /var/log/php

WORKDIR /var/www/html
