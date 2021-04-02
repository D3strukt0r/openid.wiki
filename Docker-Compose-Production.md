`docker-compose.yml`
```yaml
version: "2"

services:
  db:
    image: mariadb
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
    networks:
      - internal
    volumes:
      - ./database:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_USER: ${DB_USERNAME}
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_DATABASE: ${DB_DATABASE}

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    depends_on:
      - db
    networks:
      - internal
      - traefik_proxy
    dns:
      - 1.1.1.1
      - 1.0.0.1
    environment:
      UPLOAD_LIMIT: 100M
    labels:
      - traefik.enable=true

      - traefik.http.routers.phpmyadminG2Account0.entrypoints=http
      - traefik.http.routers.phpmyadminG2Account0.rule=Host(`${PHPMYADMIN_URL}`)
      - traefik.http.routers.phpmyadminG2Account0.middlewares=to_https

      - traefik.http.routers.phpmyadminG2Account.entrypoints=https
      - traefik.http.routers.phpmyadminG2Account.rule=Host(`${PHPMYADMIN_URL}`)
      - traefik.http.routers.phpmyadminG2Account.tls=true
      - traefik.http.routers.phpmyadminG2Account.tls.certresolver=le

  php:
    image: d3strukt0r/generation-2-account-api-php
    depends_on:
      - db
    networks:
      - internal
    dns:
      - 1.1.1.1
      - 1.0.0.1
    volumes:
      - ./data/:/data/
    environment:
      UPLOAD_LIMIT: 100M

      ###> symfony/framework-bundle ###
      APP_ENV: prod
      APP_SECRET: ${APP_SECRET}
      #TRUSTED_PROXIES=127.0.0.0/8,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16
      #TRUSTED_HOSTS='^(localhost|example\.com)$'
      ###< symfony/framework-bundle ###

      ###> symfony/mailer ###
      MAILER_DSN: null://null
      ###< symfony/mailer ###

      ###> doctrine/doctrine-bundle ###
      # Format described at https://www.doctrine-project.org/projects/doctrine-dbal/en/latest/reference/configuration.html#connecting-using-a-url
      # For an SQLite database, use: "sqlite:///%kernel.project_dir%/var/data.db"
      # For a PostgreSQL database, use: "postgresql://db_user:db_password@127.0.0.1:5432/db_name?serverVersion=11&charset=utf8"
      # IMPORTANT: You MUST configure your server version, either here or in config/packages/doctrine.yaml
      DATABASE_URL: mysql://${DB_USERNAME}:${DB_PASSWORD}@db:3306/${DB_DATABASE}?serverVersion=5.7
      ###< doctrine/doctrine-bundle ###

      ###> google/recaptcha ###
      # To use Google Recaptcha, you must register a site on Recaptcha's admin panel:
      # https://www.google.com/recaptcha/admin
      # https://developers.google.com/recaptcha/docs/faq#id-like-to-run-automated-tests-with-recaptcha.-what-should-i-do
      GOOGLE_RECAPTCHA_SITE_KEY: ${RECAPTCHA_SITE_KEY}
      GOOGLE_RECAPTCHA_SECRET: ${RECAPTCHA_SECRET}
      ###< google/recaptcha ###

  web:
    image: d3strukt0r/generation-2-account-api-nginx
    depends_on:
      - php
    networks:
      - internal
      - traefik_proxy
    environment:
      UPLOAD_LIMIT: 100M
    labels:
      - traefik.enable=true

      - traefik.http.routers.g2Account0.entrypoints=http
      - traefik.http.routers.g2Account0.rule=Host(`${APP_URL}`)
      - traefik.http.routers.g2Account0.middlewares=to_https

      - traefik.http.routers.g2Account.entrypoints=https
      - traefik.http.routers.g2Account.rule=Host(`${APP_URL}`)
      - traefik.http.routers.g2Account.tls=true
      - traefik.http.routers.g2Account.tls.certresolver=le

networks:
  internal:
    external: false
  traefik_proxy:
    external: true
```

`.env`
```dotenv
DB_ROOT_PASSWORD=
DB_USERNAME=
DB_PASSWORD=
DB_DATABASE=

APP_URL=
PHPMYADMIN_URL=

APP_SECRET=
RECAPTCHA_SITE_KEY=
RECAPTCHA_SECRET=
```