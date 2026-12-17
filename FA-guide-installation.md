# نصب

**语言 / Language:** [فارسی](FA-guide-installation) · [简体中文](ZH-guide-installation) · [English](EN-guide-installation) · [Русский](RU-guide-installation)


Huzf روی توزیع‌های رایج Linux و Windows اجرا می‌شود. معماری‌های پشتیبانی‌شده شامل `amd64`، `386`، `arm64`، `armv7`، `armv6`، `armv5` و `s390x` هستند.

> **Warning:**
> اسکریپت نصب Linux را با دسترسی **root** یا از طریق `sudo` اجرا کنید. اسکریپت سرویس را نصب می‌کند، دستور مدیریتی `huzf` را می‌سازد و اجرای خودکار هنگام راه‌اندازی سیستم را فعال می‌کند.

### Script

اسکریپت رسمی روش پیشنهادی است. در پایان نصب، اطلاعات ورود، پورت و مسیر پنل را یادداشت کنید.

```bash title="آخرین نسخه پایدار"
bash <(curl -Ls https://raw.githubusercontent.com/Mr-huzhifei/Huzfvpn/main/install.sh)
```

برای نصب نسخه‌ای مشخص، برچسب انتشار را اضافه کنید:

```bash title="نسخهٔ مشخص"
bash <(curl -Ls https://raw.githubusercontent.com/Mr-huzhifei/Huzfvpn/main/install.sh) v2.0.0
```

برای نصب پیش‌انتشار چرخشی شاخهٔ `main` (نه نسخهٔ پایدار)، `dev-latest` را بدهید:

```bash title="نسخهٔ توسعه"
bash <(curl -Ls https://raw.githubusercontent.com/Mr-huzhifei/Huzfvpn/main/install.sh) dev-latest
```

پس از نصب، `huzf` را اجرا کنید تا [منوی مدیریت](FA-guide-update-uninstall#منوی-مدیریت-x-ui) باز شود و سپس به [ورود نخست](FA-guide-first-login) بروید.

### Docker

پیکربندی Compose مخزن به‌طور پیش‌فرض از SQLite استفاده می‌کند:

```bash
docker compose up -d
```

برای استفاده از PostgreSQL همراه، دو خط `HUZF_DB_*` را در `docker-compose.yml` از حالت توضیح خارج کنید و profile را فعال کنید:

```bash
docker compose --profile postgres up -d
```

نمونهٔ زیر پورت پنل را منتشر و داده‌های پایگاه‌داده و گواهی‌ها را پایدار نگه می‌دارد. Fail2ban فعال است و برای اعمال مسدودسازی IP به `NET_ADMIN` و برای IPv6 به `NET_RAW` نیاز دارد.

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

اگر ورودی‌های شبکه را فعال می‌کنید، پورت‌های TCP یا UDP آن‌ها را نیز منتشر کنید. در صورت تغییر `HUZF_PORT`، همان پورت کانتینر را نگاشت کنید.

### Manual

بایگانی متناسب با سیستم‌عامل و معماری خود را از [صفحهٔ انتشارهای Huzf](https://github.com/Mr-huzhifei/Huzfvpn/releases) دریافت کنید و آن را به‌صورت سرویس اجرا کنید. اسکریپت نصب مراحل معمول را خودکار می‌کند.

## ساخت فرمان نصب

ابزار زیر فرمان را در مرورگر شما تولید می‌کند. برای Docker، نسخه را خالی بگذارید تا آخرین تصویر استفاده شود، یا برچسب انتشار پایدار مانند `v2.0.0` را وارد کنید. `dev-latest` فقط برای نصب اسکریپتی است.

> **Install command builder:** Interactive command generation is not available in GitHub Wiki. Use the install examples above, or adjust the port and path in the command as needed.

## انتخاب پایگاه‌داده

- **SQLite** (پیش‌فرض) — یک فایل در `/etc/huzf/huzf.db` و بدون نیاز به سرویس پایگاه‌داده.
- **PostgreSQL** — می‌توانید آن را محلی نصب کنید یا به DSN موجود متصل شوید.

برای جزئیات و انتقال SQLite به PostgreSQL، [راهنمای پایگاه‌داده](FA-reference-database) را ببینید.

## نصب خودکار / cloud-init

وقتی TTY در دسترس نباشد، نصب‌کننده به‌صورت غیرتعاملی اجرا می‌شود. برای فعال‌کردن صریح این حالت، `XUI_NONINTERACTIVE=1` را تنظیم کنید. اطلاعات ورود در `/etc/huzf/install-result.env` ذخیره می‌شود.

```bash
XUI_NONINTERACTIVE=1 bash <(curl -Ls https://raw.githubusercontent.com/Mr-huzhifei/Huzfvpn/main/install.sh)
```

دایرکتوری [`deploy/`](https://github.com/Mr-huzhifei/Huzfvpn/tree/main/deploy) نمونه‌های cloud-init دارد.

## گام‌های بعدی
- **[ورود نخست](FA-guide-first-login)** — نشانی پنل را بررسی و دسترسی را ایمن کنید.
- **[به‌روزرسانی و حذف نصب](FA-guide-update-uninstall)** — مدیریت سرویس، به‌روزرسانی و حذف Huzf.
- **[REALITY](FA-config-reality)** — نخستین ورودی REALITY را پیکربندی کنید.

---
[Wiki home](Home) · [Source: نصب](https://github.com/Mr-huzhifei/Huzfvpn/blob/main/docs/content/docs/fa/guide/installation.mdx)
