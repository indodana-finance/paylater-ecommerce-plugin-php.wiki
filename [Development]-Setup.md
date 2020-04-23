1. Add these repositories to install PHP

   ```shell
   $ sudo add-apt-repository universe
   $ sudo add-apt-repository ppa:ondrej/php
   $ sudo apt-get update
   ```

2. Install `PHP 5.6` & it's required modules

   ```shell
   $ sudo apt-get install \
       php5.6 \
       php5.6-bcmath \
       php5.6-common \
       php5.6-curl \
       php5.6-xml \
       php5.6-gd \
       php5.6-intl \
       php5.6-mbstring \
       php5.6-mysql \
       php5.6-soap \
       php5.6-xsl \
       php5.6-mcrypt \
       php5.6-zip \
       php5.6-fpm
   ```

3. Install `PHP 7.2` & it's required modules

   ```shell
   $ sudo apt-get install \
       php7.2 \
       php7.2-bcmath \
       php7.2-common \
       php7.2-curl \
       php7.2-xml \
       php7.2-gd \
       php7.2-intl \
       php7.2-mbstring \
       php7.2-mysql \
       php7.2-soap \
       php7.2-xsl \
       php7.2-zip \
       php7.2-fpm
   ```

4. Install `composer` globally. Reference [here](https://stackoverflow.com/questions/17079822/trying-to-install-composer-to-get-set-up-with-laravel-framework)

   ```shell
   # Make sure that /usr/local/bin is in your $PATH
   $ echo $PATH

   # Install composer
   $ curl -sS https://getcomposer.org/installer | php
   $ sudo mv composer.phar /usr/local/bin/composer
   ```