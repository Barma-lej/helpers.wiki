# 🛠 Исправление ошибки обновления сертификатов (ACME Challenge) в Nginx Proxy Manager

Если Let's Encrypt (Certbot) не может обновить сертификаты, выдавая ошибку `Some challenges have failed`, а в логах вы видите `301 Moved Permanently` при запросе `/.well-known/acme-challenge/...`, это означает, что включенная опция **Force SSL** блокирует проверку.

В этой инструкции описано, как применить патч, который запрещает редирект на HTTPS для проверочных файлов Let's Encrypt. Инструкция адаптирована для тех, у кого Home Assistant OS (HAOS) работает как виртуальная машина с установленным аддоном **Advanced SSH \& Web Terminal**.

## 📌 Требования

* Установленный аддон **Advanced SSH \& Web Terminal** (от сообщества).
* В настройках аддона **обязательно выключен** `Protection mode` (Режим защиты). Иначе команды Docker работать не будут.

***

## 🛠 Шаг 1: Подключение к терминалу

1. Откройте интерфейс Home Assistant.
2. В боковом меню выберите **Advanced SSH \& Web Terminal** (или нажмите кнопку `Open Web UI` на странице дополнения).
3. Дождитесь появления командной строки вида `[core-ssh ~]$`.

*(Вводить команду `login` не нужно, вы уже в нужной среде!)*

***

## 🛠 Шаг 2: Поиск контейнера Nginx Proxy Manager

Чтобы применить патч, нам нужно зайти внутрь контейнера, где работает Nginx Proxy Manager.
Выполните команду:

```bash
docker ps | grep nginx
```

Вы увидите строку с вашим контейнером. Найдите его точное имя в последнем столбце (обычно оно выглядит как `addon_a0d7b954_nginxproxymanager` или `addon_core_nginx_proxy`).

Скопируйте это имя.

***

## 🛠 Шаг 3: Вход в контейнер

Используя скопированное имя, зайдите в оболочку контейнера:

```bash
docker exec -it <ИМЯ_КОНТЕЙНЕРА> /bin/bash
```

*Пример:*
`docker exec -it addon_a0d7b954_nginxproxymanager /bin/bash`

Вы перейдете внутрь контейнера Nginx.

***

## 🛠 Шаг 4: Применение патча force-ssl.conf

Внутри контейнера скопируйте и вставьте следующий блок команд целиком.
Эти команды сделают резервную копию старого файла конфигурации и создадут новый, в котором добавлено исключение для ACME challenge:

```bash
cd /etc/nginx/conf.d/include/
mv force-ssl.conf force-ssl.conf.bak

cat <<'EOF' >force-ssl.conf
set $FORCE "";
if ($scheme = "http") {
  set $FORCE 'H';
}
if ($request_uri !~ "^\/.well-known\/acme-challenge\/(.*)") {
  set $FORCE "${FORCE}D";
}
if ($FORCE = HD) {
  return 301 https://$host$request_uri;
}
EOF
```

Нажмите `Enter`, чтобы применить команду.

***

## 🛠 Шаг 5: Выход и перезапуск

1. Выйдите из контейнера командой:

```bash
exit
```

2. Теперь необходимо перезапустить аддон Nginx Proxy Manager, чтобы он подхватил новую конфигурацию.
Это можно сделать прямо в терминале:

```bash
ha addon restart a0d7b954_nginxproxymanager
```

*(Замените имя аддона на ваше, если оно отличается, либо просто перезапустите его через веб-интерфейс Home Assistant: Настройки -> Дополнения -> Nginx Proxy Manager -> Перезапустить).*

🎉 **Готово!** Теперь вы можете зайти в интерфейс Nginx Proxy Manager и нажать **Renew Now** в разделе SSL Certificates. Сертификаты обновятся успешно даже при включенной опции "Force SSL".

> ⚠️ **Важно:** При обновлении Docker-образа (установке новой версии аддона Nginx Proxy Manager) этот файл конфигурации будет перезаписан, и патч придется применить заново!

## 🤖 Продвинутый уровень: Автоматизация патча (чтобы не слетал при обновлениях)

Так как при каждом обновлении аддона Nginx Proxy Manager конфигурационные файлы сбрасываются до заводских, патч приходится применять заново. Чтобы этого избежать, можно настроить автоматическое применение патча силами самого Home Assistant при каждой перезагрузке системы.

Мы создадим команду `shell_command`, которая будет подключаться к терминалу по SSH и автоматически править файл.

### ⚙️ Шаг 1: Подготовка SSH-ключей для Home Assistant

Сам сервер Home Assistant (Core) должен иметь возможность выполнять команды в терминале без ввода пароля. Для этого создадим ключи в общей папке `/config`, к которой у него есть доступ.

1. Откройте **Advanced SSH \& Web Terminal**.
2. Создайте директорию для ключей и сгенерируйте ключ (без пароля):

```bash
mkdir -p /config/ssh_keys
ssh-keygen -t rsa -b 4096 -f /config/ssh_keys/id_rsa -N ""
```

3. Добавьте созданный ключ в список разрешенных:

```bash
cat /config/ssh_keys/id_rsa.pub >> ~/.ssh/authorized_keys
```

4. Сделайте первый тестовый вход, чтобы система запомнила fingerprint ключа:

```bash
ssh -i /config/ssh_keys/id_rsa -p 2222 -o StrictHostKeyChecking=no root@192.168.8.252
```

*(Где `2222` — порт вашего аддона Advanced SSH, а `192.168.8.252` — локальный IP-адрес вашего Home Assistant. Если зашло успешно — введите `exit`).*

### ⚙️ Шаг 2: Добавление команды в configuration.yaml

Добавьте следующую секцию в ваш `configuration.yaml` (если `shell_command` уже есть, добавьте код в нее):

```yaml
shell_command:
  patch_npm_ssl: >
    ssh -i /config/ssh_keys/id_rsa -p 2222 -o StrictHostKeyChecking=no root@192.168.8.252 "docker exec addon_a0d7b954_nginxproxymanager sh -c 'echo \"set \\$FORCE \\\"\\\"; if (\\$scheme = \\\"http\\\") { set \\$FORCE \\\"H\\\"; } if (\\$request_uri !~ \\\"^\\\\/.well-known\\\\/acme-challenge\\\\/(.*)\\\") { set \\$FORCE \\\"\\${FORCE}D\\\"; } if (\\$FORCE = HD) { return 301 https://\\$host\\$request_uri; }\" > /etc/nginx/conf.d/include/force-ssl.conf && nginx -s reload'"
```

*(Убедитесь, что IP-адрес, порт и точное имя контейнера `addon_a0d7b954_nginxproxymanager` указаны верно).*

После сохранения изменений в `configuration.yaml` **перезапустите Home Assistant**.

### ⚙️ Шаг 3: Настройка автоматизации

Теперь создадим автоматизацию, которая будет запускать эту команду через 1 минуту после старта Home Assistant (чтобы контейнер NPM точно успел полностью загрузиться).

Добавьте этот код в ваш `automations.yaml` (или создайте автоматизацию вручную через визуальный редактор в Настройки -> Автоматизации):

```yaml
- alias: "NPM: Авто-патч Force SSL при старте"
  description: "Автоматически патчит Nginx Proxy Manager после перезагрузки HA"
  trigger:
    - platform: homeassistant
      event: start
  action:
    - delay: "00:01:00"
    - action: shell_command.patch_npm_ssl
  mode: single
```

🎉 **Всё!** Теперь каждый раз при старте системы Home Assistant будет сам заходить в контейнер Nginx Proxy Manager, менять настройки файла `force-ssl.conf` и мягко перезагружать конфигурацию Nginx (`nginx -s reload`). Обновление сертификатов Let's Encrypt будет работать всегда!
