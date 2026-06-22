FROM php:8.2-fpm-alpine AS runner
# Встановлення розширень для Laravel/Symfony
RUN docker-php-ext-install pdo pdo_mysql bcmath
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer
WORKDIR /var/www/html
COPY . .
RUN composer install --no-dev --optimize-autoloader
RUN chown -R www-data:www-data /var/www/html/storage /var/www/html/bootstrap/cache
EXPOSE 9000
CMD ["php-fpm"]