
# Шпаргалка по восстановлению Nextcloud с нуля

Предполагается, что на новом сервере уже установлены Docker и Docker Compose, а три файла бэкапа скопированы в папку /home/vladimir/Projects/nextcloud.

## Распаковка конфигурации проекта

Перейдите в папку будущего проекта и извлеките docker-compose.yaml, .env и Caddyfile:

```bash
cd /home/vladimir/Projects/nextcloud
tar -xzvf config_ДАТА.tar.gz
```

## Создание томов и запуск базы данных

Сначала поднимаем только базу данных, чтобы инициализировать пустой том db_data с вашим пользователем и паролем из .env:

```bash
docker compose up -d db
```

Подождите 10–15 секунд, пока база полностью запустится.

## Восстановление базы данных PostgreSQL

Заливаем сохранённый дамп в базу (флаги --clean --if-exists в вашем скрипте автоматически очистят пустую схему перед заливкой):

```bash
cat db_ДАТА.sql | docker compose exec -T db psql -U nextcloud_user -d nextcloud
```

## Восстановление файлов Nextcloud (движок + конфиг + папка data)

Создаём том nextcloud_core (запустив и сразу остановив app, либо напрямую через временный контейнер) и распаковываем туда архив files_ДАТА.tar.gz. Самый чистый способ — через временный контейнер поверх тома:

```bash
# Запускаем app на секунду, чтобы Docker создал том nextcloud_core, и сразу останавливаем
docker compose up -d app && docker compose stop app

# Распаковываем архив в корень /var/www (внутри архива уже лежит папка html)
cat files_ДАТА.tar.gz | docker compose run --rm --entrypoint "" -T app tar -xzf - -C /var/www
```

## Восстановление прав доступа и запуск всего стека

На всякий случай фиксируем владельца файлов (www-data), запускаем все сервисы и выключаем режим обслуживания (так как бэкап делался при включённом maintenance:mode):

```bash
# Запускаем все контейнеры (proxy, db, redis, app, cron)
docker compose up -d

# Выключаем режим обслуживания
docker compose exec -T --user www-data app php occ maintenance:mode --off
```

(Если при запуске возникнут ошибки доступа к файлам, выполните: docker compose exec -T app chown -R www-data:www-data /var/www/html).

## Быстрая проверка после восстановления

### Проверьте статус всех контейнеров

```bash
docker compose ps
```

### Откройте ваш домен в браузере

Caddy сам автоматически выпустит новый SSL-сертификат, если DNS-запись домена уже направлена на IP нового сервера
