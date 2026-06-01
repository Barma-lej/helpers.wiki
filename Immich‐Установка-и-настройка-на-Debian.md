# Immich - Установка и настройка на Debian

Полное руководство по установке и надёжной настройке Immich на сервере Debian с Docker Compose.
Включает решения для типичных проблем: самозапуск после перезагрузки, зависимости контейнеров, внешние NAS-библиотеки.

---

## Содержание

1. [Требования](#требования)
2. [Установка Docker](#установка-docker)
3. [Развёртывание Immich](#развёртывание-immich)
4. [Файл docker-compose.yml](#файл-docker-composeyml)
5. [Файл .env](#файл-env)
6. [Автозапуск через Systemd](#автозапуск-через-systemd)
7. [Внешние библиотеки NAS](#внешние-библиотеки-nas)
8. [Решение типичных проблем](#решение-типичных-проблем)

---

## Требования

- Debian 12 (Bookworm) или новее
- Docker + Docker Compose plugin (не `docker-compose` v1!)
- Минимум 4 ГБ ОЗУ (рекомендуется 8 ГБ+)
- NFS/CIFS точки монтирования NAS — если нужны внешние библиотеки

---

## Установка Docker

```bash
# Удаление старых версий
sudo apt remove docker docker-engine docker.io containerd runc

# Установка зависимостей
sudo apt update && sudo apt install -y ca-certificates curl gnupg

# Добавление официального репозитория Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Установка Docker
sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Добавление пользователя в группу docker (не нужны sudo для docker-команд)
sudo usermod -aG docker $USER
newgrp docker
```

---

## Развёртывание Immich

```bash
# Создание директории
sudo mkdir -p /opt/immich
sudo chown $USER:$USER /opt/immich
cd /opt/immich

# Скачивание актуальных файлов с официального GitHub Immich
wget -O docker-compose.yml \
  https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O .env \
  https://github.com/immich-app/immich/releases/latest/download/example.env
```

---

## Файл docker-compose.yml

> **Важно:** Используется модифицированный файл с правильными `depends_on` и `healthcheck`.
> Ключевые отличия от стандартного шаблона:
> - `restart: unless-stopped` (вместо `always`) — чтобы управление запуском было у Systemd
> - `depends_on` с `condition: service_healthy` — ждём полной готовности БД и Redis
> - Монтирование внешних папок NAS

```yaml
# WARNING: To install Immich, follow our guide: https://docs.immich.app/install/docker-compose
#

name: immich

services:
  immich-server:
    container_name: immich_server
    image: ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}
    volumes:
      - ${UPLOAD_LOCATION}:/usr/src/app/upload
      - /etc/localtime:/etc/localtime:ro
      # Внешние NAS-библиотеки (при необходимости)
      - /mnt/nas/multimedia:/external/multimedia:ro
      - /mnt/nas/kristina:/external/kristina:ro
    env_file:
      - .env
    ports:
      - '2283:2283'
    depends_on:
      redis:
        condition: service_healthy
      database:
        condition: service_healthy
    restart: unless-stopped
    healthcheck:
      disable: false

  immich-machine-learning:
    container_name: immich_machine_learning
    image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}
    volumes:
      - model-cache:/cache
    env_file:
      - .env
    restart: unless-stopped
    healthcheck:
      disable: false

  redis:
    container_name: immich_redis
    image: docker.io/valkey/valkey:9@sha256:546304417feac0874c3dd576e0952c6bb8f06bb4093ea0c9ca303c73cf458f63
    healthcheck:
      test: redis-cli ping || exit 1
    restart: unless-stopped

  database:
    container_name: immich_postgres
    image: ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0@sha256:bcf63357191b76a916ae5eb93464d65c07511da41e3bf7a8416db519b40b1c23
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_DB: ${DB_DATABASE_NAME}
      POSTGRES_INITDB_ARGS: '--data-checksums'
    volumes:
      - ${DB_DATA_LOCATION}:/var/lib/postgresql/data
    shm_size: 128mb
    restart: unless-stopped
    healthcheck:
      disable: false

volumes:
  model-cache:
```

---

## Файл .env

Отредактируйте файл `.env` перед первым запуском:

```bash
nano /opt/immich/.env
```

Минимальные настройки:

```dotenv
# Путь для загрузки медиафайлов
UPLOAD_LOCATION=/mnt/immich/library

# Путь для базы данных
DB_DATA_LOCATION=/mnt/immich/postgres

# Версия (release = последняя стабильная)
IMMICH_VERSION=release

# Параметры базы данных
DB_PASSWORD=ВАШ_ПАРОЛЬ
DB_USERNAME=postgres
DB_DATABASE_NAME=immich
```

---

## Автозапуск через Systemd

> **Почему не `restart: always`?**
> Демон Docker при перезагрузке системы запускает все контейнеры **одновременно**, игнорируя `depends_on`. Из-за этого `immich_server` стартует раньше, чем Postgres будет готов, и падает. Решение — передать управление запуском Systemd.

### 1. Создайте файл службы

```bash
sudo nano /etc/systemd/system/immich.service
```

Содержимое:

```ini
[Unit]
Description=Immich Docker Compose Service
Requires=docker.service
After=docker.service network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/opt/immich
ExecStartPre=/usr/bin/docker compose down
ExecStart=/usr/bin/docker compose up -d
ExecStop=/usr/bin/docker compose down

[Install]
WantedBy=multi-user.target
```

### 2. Активируйте службу

```bash
sudo systemctl daemon-reload
sudo systemctl enable immich.service
```

### 3. Управление вручную

```bash
# Запуск
sudo systemctl start immich.service

# Остановка
sudo systemctl stop immich.service

# Статус
sudo systemctl status immich.service
```

---

## Внешние библиотеки NAS

Если медиафайлы хранятся на NAS (NFS/CIFS), нужно убедиться, что папки монтируются **до** запуска Docker.

### Пример /etc/fstab для NFS:

```ini
192.168.1.100:/volume1/multimedia /mnt/nas/multimedia nfs defaults,_netdev,nofail 0 0
192.168.1.100:/volume1/kristina /mnt/nas/kristina nfs defaults,_netdev,nofail 0 0
```

> `_netdev` — монтировать только после готовности сети.
> `nofail` — не блокировать загрузку, если NAS временно недоступен.

### Создание точек монтирования:

```bash
sudo mkdir -p /mnt/nas/multimedia /mnt/nas/kristina
sudo mount -a  # Проверка монтирования
```

### После добавления внешних библиотек в Immich:
Перейдите в **Administration → External Libraries** и добавьте пути `/external/multimedia` и `/external/kristina`.

---

## Решение типичных проблем

### ❌ immich_server не запускается после перезагрузки

**Причина:** Docker-демон запускает контейнеры без учёта `depends_on`.

**Решение:** Настроить автозапуск через Systemd (см. выше) и использовать `restart: unless-stopped`.

---

### ❌ ffprobe exited with code 1 / moov atom not found

**Причина:** При загрузке системы NAS ещё не успел стабилизировать соединение, и ffprobe читает "пустые" видеофайлы. Или сами файлы повреждены (неполная загрузка).

**Решение:**
1. Подождать несколько минут после загрузки и проверить доступность NAS:
   ```bash
   ls /mnt/nas/multimedia
   ```
2. В веб-интерфейсе перейти в **Administration → Jobs** и убедиться, что нет зависших задач.
3. Проблемные файлы обычно не мешают нормальной работе — Immich их пропустит.

---

### ❌ VipsJpeg: premature end of JPEG image

**Причина:** Повреждённые или недокачанные JPEG-файлы в библиотеке.

**Решение:** Задача `AssetGenerateThumbnails` завершится с ошибкой для этих файлов и продолжит работу. Можно игнорировать, либо удалить/перезагрузить проблемные оригиналы.

---

### ❌ Контейнер застрял в статусе "Starting" после ребута

**Проверить статус `healthcheck`:**
```bash
docker ps
# Смотреть колонку STATUS:
# Up X minutes (healthy)   — OK
# Up X minutes (starting)  — ещё грузится, подождать
# Up X minutes (unhealthy) — проблема с самим контейнером
```

**Полный перезапуск:**
```bash
cd /opt/immich
docker compose down
docker compose up -d
```

---

## Полезные команды

```bash
# Просмотр логов сервера в реальном времени
docker logs -f immich_server

# Просмотр логов базы данных
docker logs -f immich_postgres

# Обновление Immich до последней версии
cd /opt/immich
docker compose pull
docker compose up -d

# Полная остановка всего стека
docker compose down

# Статус всех контейнеров
docker ps
```

---

## Ссылки

- [Официальная документация Immich](https://docs.immich.app)
- [GitHub Immich](https://github.com/immich-app/immich)
- [Официальный docker-compose.yml](https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml)