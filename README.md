# usb-extroot

**English** | [فارسی](#فارسی)

Expands OpenWrt storage using a USB drive (extroot). Fully automatic.

> ⚠️ The USB drive is **formatted without asking**, and the router **reboots** at the end.

## Use

Plug in the USB drive, connect to the router via SSH, and run:

```sh
wget -O usb-extroot.sh https://raw.githubusercontent.com/ArminKz79/openwrt-usb-extroot/main/usb-extroot.sh && sh usb-extroot.sh
```

Wait for the reboot, then check **Status → Overview → Disk space**.

Requires internet on the router. Use at your own risk.

Copyright (C) 2026 Armin KarimZadeh

---

<div dir="rtl">

<a id="فارسی"></a>

# usb-extroot (فارسی)

[English](#usb-extroot)

افزایش فضای ذخیره‌سازی OpenWrt با فلش USB (extroot). کاملاً خودکار.

> ⚠️ فلش **بدون هیچ سؤالی فرمت می‌شه** و روتر در پایان **ریبوت** می‌شه.

## استفاده

فلش رو وصل کن، با SSH به روتر وارد شو و این دستور رو بزن:

```sh
wget -O usb-extroot.sh https://raw.githubusercontent.com/ArminKz79/openwrt-usb-extroot/main/usb-extroot.sh && sh usb-extroot.sh
```

صبر کن روتر ریبوت بشه، بعد **Status → Overview → Disk space** رو ببین.

روتر باید اینترنت داشته باشه. استفاده با مسئولیت خودته.

Copyright (C) 2026 Armin KarimZadeh

</div>
