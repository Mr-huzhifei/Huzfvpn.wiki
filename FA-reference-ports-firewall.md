# پورت‌ها و فایروال

**语言 / Language:** [فارسی](FA-reference-ports-firewall) · [简体中文](ZH-reference-ports-firewall) · [English](EN-reference-ports-firewall) · [Русский](RU-reference-ports-firewall)


فقط پورت‌هایی را باز کنید که واقعاً استفاده می‌کنید. در ادامه پورت‌های رایج و یک
سازنده برای قواعد `ufw` و `nftables` آمده است.

## پورت‌های رایج

| Port (default) | Purpose                                   |
| -------------- | ----------------------------------------- |
| `22`           | SSH (این را باز نگه دارید!).               |
| `2053`         | پنل (قابل پیکربندی).                       |
| `2096`         | سرور اشتراک (اگر جداگانه باشد).            |
| `443`          | یک پورت ورودی رایج (TLS / REALITY).        |
| `80` / `443`   | پراکسی معکوس (اگر از آن استفاده کنید).     |

پورت‌های ورودی واقعی شما به inboundهایی بستگی دارد که می‌سازید.

## ساخت قواعد فایروال

> **FirewallRulesGenerator:** This interactive helper is not available in GitHub Wiki. Use the surrounding setup instructions and examples to configure this feature.

> **Warning:**
> همیشه پیش از فعال‌سازی سیاست رد پیش‌فرض (default-deny)، اجازه SSH را باز نگه
> دارید و از یک نشست دوم آزمایش کنید تا خودتان را پشت در نگذارید.

## مرتبط
- **[امنیت](FA-operations-security)** — Fail2ban، محدودیت‌های IP و سخت‌سازی.
- **[متغیرهای محیطی](FA-reference-env-vars)** — XUI_PORT و موارد مشابه.

---
[Wiki home](Home) · [Source: پورت‌ها و فایروال](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/fa/reference/ports-firewall.mdx)
