# Docker compose
- Compose là một công cụ để  định nghĩa và chạy các ứng dụng multi container.
- Với compose dùng file yaml để cấu hình các service.
- Sau đó, với một lệnh duy nhất để  tạo và bắt đầu tất cả các dịch vụ config từ file yaml.

# Practices for writing file docker-compse.yml for project php
- Để setup được môi trường cho project php cần
    - Server ở trong này dùng nginx.
    - php-fpm biên dịch file php.
    - Hệ quản trị cơ sở  mysql.
    - Trình quản lý cơ sở dữ liệu phpmyadmin.
```yml
php:
    container_name: php
    build:
        context: ./setup/php/Dockerfile
    working_dir: /var/www
    volumes:
        - ./:/var/www/
    networks:
        - app-network
```
- `container_name: php` Tên container.
- `./setup/php/Dockerfile` Đường dẫn Dockerfile để build image.
- `working_dir: /var/www` Thư mục làm việc khi chạy lệnh bash
- `volumes` Mount thư mục hiện tại vào trong container
- `networks` Cho container hiện tại kết nối đến mạng app-network
```yml
nginx:
    container_name: nginx
    build:
        context: ./setup/nginx/Dockerfile
    volumes:
        - ./:/var/www/
    working_dir: /var/www
    ports:
        - 2020:80
    networks:
        - app-network
```
- Tương tự với container php `2020:80` máy hiện tại sẽ lắng nghe ở công 2020, và trong container sẽ dùng cổng 80.
```yml
mysql:
    container_name: mysql
    image: mysql:5.7
    ports:
        - "3307:3306"
    environment:
        MYSQL_DATABASE: laravel
        MYSQL_USER: root
        MYSQL_PASSWORD: secret
        MYSQL_ROOT_PASSWORD: root
    volumes:
        - ./docker/mysql/dbdata:/var/lib/mysql
    networks:
        - app-network
```
- `environment` cấu hình các biến môi trường
    - `MYSQL_DATABASE` Tên database
    - `MYSQL_USER, MYSQL_PASSWORD` Các biến này là tùy chọn, được sử dụng kết hợp tạo người dùng mới và đặt mật khẩu của người dùng đó.
    - `MYSQL_ROOT_PASSWORD` Biến này là bắt buộc và chỉ định mật khẩu sẽ được đặt cho MySQL root
- `volumes` Mount thư mục `./docker/mysql/dbdata` vào trong thư mục `/var/lib/mysql` của container
```yml
phpmyadmin:
    container_name: phpmyadmin
    image: phpmyadmin/phpmyadmin
    environment:
        PMA_ARBITRARY: 1
        MYSQL_USER: root
        MYSQL_PASSWORD: secret
        MYSQL_ROOT_PASSWORD: root
    ports:
        - "8080:80"
    networks:
        - app-network
```
- `environment` cấu hình các biến môi trường
    - `PMA_ARBITRARY` Set thành 1 kết nối đến máy chủ tùy ý sẽ được phép
    - `MYSQL_USER, MYSQL_PASSWORD` Các biến này là tùy chọn, được sử dụng kết hợp tạo người dùng mới và đặt mật khẩu của người dùng đó.
    - `MYSQL_ROOT_PASSWORD` Biến này là bắt buộc và chỉ định mật khẩu sẽ được đặt cho MySQL root
```yml
networks:
  app-network:
    driver: bridge
```
- Tạo một mạng tên `app-network` cho phép các container kết nối với nhau.
* Nội dung file docker-compose.yml
```yml
version: '2'

services:
    # The Application setup php
    php:
        container_name: php
        build:
            context: ./setup/php/Dockerfile
        working_dir: /var/www
        volumes:
            - ./:/var/www/
        networks:
            - app-network
    # The Web Server
    nginx:
        container_name: nginx
        build:
            context: ./setup/nginx/Dockerfile
        volumes:
            - ./:/var/www/
        working_dir: /var/www
        ports:
            - 2020:80
        networks:
            - app-network
    # MySQL Service
    mysql:
        container_name: mysql
        image: mysql:5.7
        ports:
            - "3307:3306"
        environment:
            MYSQL_DATABASE: laravel
            MYSQL_USER: root
            MYSQL_PASSWORD: secret
            MYSQL_ROOT_PASSWORD: root
        volumes:
            - ./docker/mysql/dbdata:/var/lib/mysql
        networks:
            - app-network
    phpmyadmin:
        container_name: phpmyadmin
        image: phpmyadmin/phpmyadmin
        environment:
            PMA_ARBITRARY: 1
            MYSQL_USER: root
            MYSQL_PASSWORD: secret
            MYSQL_ROOT_PASSWORD: root
        ports:
            - "8080:80"
        networks:
            - app-network
#Docker Networks
networks:
  app-network:
    driver: bridge
```