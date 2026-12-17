# Установка

**语言 / Language:** [Русский](RU-guide-installation) · [简体中文](ZH-guide-installation) · [English](EN-guide-installation) · [فارسی](FA-guide-installation)


Huzf работает в популярных дистрибутивах Linux и Windows. Поддерживаемые архитектуры: `amd64`, `386`, `arm64`, `armv7`, `armv6`, `armv5` и `s390x`.

> **Warning:**
> Запускайте установочный скрипт Linux от имени **root** или через `sudo`. Он
> устанавливает службу, настраивает команду `huzf` и включает автозапуск панели.

### Script

Официальный скрипт — рекомендуемый способ установки. В конце он выводит данные
для входа, порт панели и базовый веб-путь; сохраните их.

```bash title="Последний стабильный выпуск"
bash <(curl -Ls https://raw.githubusercontent.com/Mr-huzhifei/Huzfvpn/main/install.sh)
```

Чтобы установить конкретный выпуск, добавьте его тег:

```bash title="Фиксированный выпуск"
bash <(curl -Ls https://raw.githubusercontent.com/Mr-huzhifei/Huzfvpn/main/install.sh) v2.0.0
```

Чтобы установить скользящую предварительную сборку из `main` (не стабильный выпуск),
передайте `dev-latest`:

```bash title="Dev-сборка"
bash <(curl -Ls https://raw.githubusercontent.com/Mr-huzhifei/Huzfvpn/main/install.sh) dev-latest
```

После установки выполните `huzf`, чтобы открыть [меню управления](RU-guide-update-uninstall#меню-управления-x-ui),
затем перейдите к разделу [Первый вход](RU-guide-first-login).

### Docker

Compose-конфигурация репозитория по умолчанию использует SQLite:

```bash
docker compose up -d
```

Чтобы использовать встроенную службу PostgreSQL, раскомментируйте две строки
`HUZF_DB_*` в `docker-compose.yml` и включите профиль:

```bash
docker compose --profile postgres up -d
```

Пример ниже публикует порт панели и сохраняет данные базы и сертификаты при
пересоздании контейнера. Для применения IP-блокировок включённому Fail2ban нужны
`NET_ADMIN` (и `NET_RAW` для IPv6).

```bash title="docker run"
docker run -d \
  --name huzf \
  --restart unless-stopped \
  --cap-add=NET_ADMIN \
  --cap-add=NET_RAW \
  -v "$PWD/db:/etc/huzf" \
  -v "$PWD/cert:/root/cert" \
  -v "$PWD/acme:/root/.acme.sh" \
  -p 2053:2053 \
  ghcr.io/mr-huzhifei/huzfvpn:latest
```

При включении сетевых входящих подключений опубликуйте также необходимые TCP- или
UDP-порты. Если меняете `HUZF_PORT`, опубликуйте тот же порт контейнера.

### Manual

Скачайте архив для своей ОС и архитектуры со
[страницы выпусков Huzf](https://github.com/Mr-huzhifei/Huzfvpn/releases),
распакуйте и настройте бинарный файл как службу. Установочный скрипт автоматизирует
обычные шаги.

## Соберите команду установки

Конструктор формирует команды в браузере. Для Docker оставьте версию пустой,
чтобы использовать последний образ, или укажите тег стабильного выпуска, например
`v2.0.0`. Значение `dev-latest` предназначено только для установки скриптом.

> **Install command builder:** Interactive command generation is not available in GitHub Wiki. Use the install examples above, or adjust the port and path in the command as needed.

## Выбор базы данных

- **SQLite** (по умолчанию) — файл `/etc/huzf/huzf.db`, отдельный сервер БД не нужен.
- **PostgreSQL** — установщик может настроить локальную службу или подключиться к
  указанному вами DSN.

Подробнее о переходе с SQLite на PostgreSQL см. в разделе [База данных](RU-reference-database).

## Автоматическая установка / cloud-init

Если TTY недоступен, установщик работает неинтерактивно. Чтобы явно включить этот
режим, задайте `XUI_NONINTERACTIVE=1`. Данные для входа записываются в
`/etc/huzf/install-result.env`.

```bash
XUI_NONINTERACTIVE=1 bash <(curl -Ls https://raw.githubusercontent.com/Mr-huzhifei/Huzfvpn/main/install.sh)
```

В каталоге [`deploy/`](https://github.com/Mr-huzhifei/Huzfvpn/tree/main/deploy)
есть примеры cloud-init.

## Дальнейшие шаги
- **[Первый вход](RU-guide-first-login)** — Проверьте URL панели и защитите доступ.
- **[Обновление и удаление](RU-guide-update-uninstall)** — Управление службой, обновление и удаление Huzf.
- **[REALITY](RU-config-reality)** — Настройте первое подключение REALITY.

---
[Wiki home](Home) · [Source: Установка](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/ru/guide/installation.mdx)
