# Обратный прокси

**语言 / Language:** [Русский](RU-operations-reverse-proxy) · [简体中文](ZH-operations-reverse-proxy) · [English](EN-operations-reverse-proxy) · [فارسی](FA-operations-reverse-proxy)


Обратный прокси позволяет отдавать панель и подписку на аккуратном домене с
автоматическим HTTPS и скрывать реальные порты за портами 80/443. Хотите, чтобы
панель завершала TLS напрямую? Тогда получите сертификат через
[меню SSL `x-ui`](RU-config-ssl-certificates).

## Сгенерировать конфигурацию

> **ReverseProxyGenerator:** This interactive helper is not available in GitHub Wiki. Use the surrounding setup instructions and examples to configure this feature.

> **Note:**
> Панель использует WebSockets для обновлений в реальном времени, поэтому прокси
> должен передавать заголовки `Upgrade`/`Connection` (приведённая выше
> конфигурация Nginx уже это делает). Caddy обрабатывает обновления WebSocket
> автоматически.

## Nginx + сертификат

С Nginx получите сертификат с помощью `certbot` (или `acme.sh`) и укажите его в
блоке server:

```bash title="certbot"
certbot certonly --nginx -d panel.example.com
```

Перезагрузите Nginx после установки сертификата и настройте автоматическое
продление (`certbot renew` по умолчанию запускается по таймеру).

## Caddy

Caddy получает и продлевает сертификаты за вас — направьте Caddyfile на панель,
и всё просто заработает:

```text title="Caddyfile"
panel.example.com {
    reverse_proxy 127.0.0.1:2053 {
        header_up X-Real-IP {remote_host}
    }
}
```

## Советы

- Сохраняйте **базовый веб-путь** панели даже за прокси; это эшелонированная защита.
- Если вы завершаете TLS на прокси, возможно, стоит выставить `XUI_SKIP_HSTS=true` на
  панели — см. [справочник по переменным окружения](RU-reference-env-vars).
- Проксируйте также сервер [подписки](RU-config-subscription), чтобы его содержимое
  отдавалось по HTTPS.

---
[Wiki home](Home) · [Source: Обратный прокси](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/ru/operations/reverse-proxy.mdx)
