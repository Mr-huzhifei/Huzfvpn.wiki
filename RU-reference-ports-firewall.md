# Порты и брандмауэр

**语言 / Language:** [Русский](RU-reference-ports-firewall) · [简体中文](ZH-reference-ports-firewall) · [English](EN-reference-ports-firewall) · [فارسی](FA-reference-ports-firewall)


Открывайте только те порты, которые действительно используете. Ниже приведены
распространённые порты и генератор правил для `ufw` и `nftables`.

## Распространённые порты

| Порт (по умолчанию) | Назначение                                  |
| ------------------- | ------------------------------------------- |
| `22`                | SSH (держите его открытым!).                 |
| `2053`              | Панель (настраивается).                      |
| `2096`              | Сервер подписок (если он отдельный).         |
| `443`               | Распространённый входящий порт (TLS / REALITY). |
| `80` / `443`        | Обратный прокси (если вы его используете).    |

Фактические входящие порты зависят от создаваемых вами входящих подключений.

## Генерация правил брандмауэра

> **FirewallRulesGenerator:** This interactive helper is not available in GitHub Wiki. Use the surrounding setup instructions and examples to configure this feature.

> **Warning:**
> Всегда разрешайте SSH до включения политики запрета по умолчанию и проверяйте из
> второй сессии, чтобы случайно не заблокировать себе доступ.

## Смотрите также
- **[Безопасность](RU-operations-security)** — Fail2ban, ограничения по IP и усиление защиты.
- **[Переменные окружения](RU-reference-env-vars)** — XUI_PORT и другие.

---
[Wiki home](Home) · [Source: Порты и брандмауэр](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/ru/reference/ports-firewall.mdx)
