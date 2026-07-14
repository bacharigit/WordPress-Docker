FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt update && \
    apt install -y \
        apache2 \
        libapache2-mod-php \
        php \
        php-mysql \
        php-gd \
        php-xml \
        php-mbstring \
        wget \
        tar && \
    rm -rf /var/www/html/index.html  && \
    apt clean && \
    rm -rf /var/lib/apt/lists/*




RUN wget https://wordpress.org/latest.tar.gz && \
    tar  -xf   latest.tar.gz  && \ 
    cp -r wordpress/*   /var/www/html/   && \
    rm -rf wordpress   latest.tar.gz

RUN chown  -R  www-data:www-data  /var/www/html


COPY  entrypoint.sh  /entrypoint.sh
RUN chmod +x /entrypoint.sh

EXPOSE 80

ENTRYPOINT ["/entrypoint.sh"]

CMD ["apache2ctl","-D","FOREGROUND"]


	
