<div align="center">

# 💾 openwrt-usb-extroot

**Expand your OpenWrt router's storage with a USB drive, using a single command.**

English | [فارسی](#فارسی)

</div>

---

## ✨ What it does

The script sets up [extroot](https://openwrt.org/docs/guide-user/additional-software/extroot_configuration) automatically, so you don't have to do anything by hand.

| Step | Action |
|:----:|--------|
| 📦 | Installs the required packages |
| 🔍 | Finds your USB drive |
| 🧹 | Partitions and formats it as ext4 |
| ⚙️ | Configures the router to use it as storage |
| 📋 | Copies your current system onto it |
| 🔄 | Reboots the router |

## 🚀 Usage

Plug in the USB drive, connect to your router over SSH, and run:

```sh
wget -O usb-extroot.sh https://raw.githubusercontent.com/ArminKz79/openwrt-usb-extroot/main/usb-extroot.sh && sh usb-extroot.sh
```

When the router comes back, check **Status > Overview > Disk space** in LuCI, or run `df -h /overlay`. ✅

## ⚠️ Good to know

| | |
|:-:|---|
| 🗑️ | The USB drive is **formatted without asking**. Back up anything you need first. |
| 🔄 | The router **reboots** automatically when the script finishes. |
| 🌐 | The router needs an internet connection to install packages. |
| 🔌 | Keep only **one** USB drive plugged in. The first one found is used. |
| 🛑 | If something fails, the script stops without rebooting. |

## 📄 License

Copyright (C) 2026 Armin KarimZadeh

Use at your own risk.

---

<div dir="rtl">

<a id="فارسی"></a>

<div align="center">

# 💾 openwrt-usb-extroot

**فضای ذخیره‌سازی روتر OpenWrt رو فقط با یک دستور و یک فلش USB افزایش بده.**

[English](#openwrt-usb-extroot) | فارسی

</div>

---

## ✨ چیکار می‌کنه؟

این اسکریپت [extroot](https://openwrt.org/docs/guide-user/additional-software/extroot_configuration) رو به‌صورت خودکار راه‌اندازی می‌کنه و لازم نیست کار دستی انجام بدی.

| مرحله | کار |
|:----:|--------|
| 📦 | نصب پکیج‌های لازم |
| 🔍 | پیدا کردن فلش USB |
| 🧹 | پارتیشن‌بندی و فرمت به ext4 |
| ⚙️ | تنظیم روتر برای استفاده از فلش به‌عنوان حافظه |
| 📋 | کپی سیستم فعلی روی فلش |
| 🔄 | ریبوت روتر |

## 🚀 نحوه‌ی استفاده

فلش رو به روتر وصل کن، با SSH وارد روتر شو و این دستور رو اجرا کن:

```sh
wget -O usb-extroot.sh https://raw.githubusercontent.com/ArminKz79/openwrt-usb-extroot/main/usb-extroot.sh && sh usb-extroot.sh
```

بعد از بالا اومدن روتر، توی LuCI مسیر **Status > Overview > Disk space** رو ببین، یا دستور `df -h /overlay` رو بزن. ✅

## ⚠️ نکته‌ها

| | |
|:-:|---|
| 🗑️ | فلش **بدون هیچ سؤالی فرمت می‌شه**. قبلش از اطلاعات مهمش بک‌آپ بگیر. |
| 🔄 | روتر در پایان کار **خودکار ریبوت** می‌شه. |
| 🌐 | روتر برای نصب پکیج‌ها باید اینترنت داشته باشه. |
| 🔌 | فقط **یک** فلش وصل باشه. اولین فلش پیدا‌شده استفاده می‌شه. |
| 🛑 | اگه خطایی پیش بیاد، اسکریپت بدون ریبوت متوقف می‌شه. |

## 📄 لایسنس

Copyright (C) 2026 Armin KarimZadeh

استفاده با مسئولیت خودته.

</div>
