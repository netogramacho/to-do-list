# Escolhe uma imagem base oficial do PHP com Apache e extensões comuns para Laravel
FROM php:8.2-apache

# Instala dependências do sistema e extensões do PHP necessárias para Laravel
RUN apt-get update \
    && apt-get install -y libpng-dev libjpeg-dev libfreetype6-dev zip git unzip curl libonig-dev libzip-dev libxml2-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install gd pdo pdo_mysql mbstring zip bcmath dom

# Instala o Composer globalmente
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Define o diretório de trabalho dentro do container
WORKDIR /var/www/html

# Copia os arquivos do projeto para dentro do container
COPY . .

# Instala as dependências do PHP
RUN composer install --no-interaction --prefer-dist --optimize-autoloader

# Ajusta permissões para o storage e cache
RUN chown -R www-data:www-data /var/www/html/storage /var/www/html/bootstrap/cache

# Habilita o mod_rewrite do Apache (necessário para Laravel)
RUN a2enmod rewrite

# Expõe a porta 80
EXPOSE 80

# Comando padrão para iniciar o Apache
CMD ["apache2-foreground"]
