<div align="center" dir="rtl">

<a href="https://self.arizoteam.ir"><img src="assets/readme/hero-fa.svg" width="100%" alt="آریزو سلف"></a>

<a href="https://arizoteam.ir"><img src="assets/arizo-team.svg" height="76" alt="پروژه‌ای از آریزو تیم"></a>

[![website: self.arizoteam.ir](https://img.shields.io/badge/website-self.arizoteam.ir-fbbf4d?style=for-the-badge&labelColor=0b1222)](https://self.arizoteam.ir)
![platform: Telegram](https://img.shields.io/badge/platform-Telegram-fbbf4d?style=for-the-badge&labelColor=0b1222&logo=telegram&logoColor=white)
![built on: MTProto](https://img.shields.io/badge/built%20on-MTProto-fbbf4d?style=for-the-badge&labelColor=0b1222)
[![license: proprietary](https://img.shields.io/badge/license-proprietary-fbbf4d?style=for-the-badge&labelColor=0b1222)](LICENSE)

[English](README.en.md) · **فارسی**

**آریزو سلف (Arizo Self) روی اکانت شخصی تلگرامت کار می‌کند.**

<a href="https://self.arizoteam.ir"><img src="assets/readme/button-fa.svg" height="56" alt="دانلود یا باز کردن آریزو سلف"></a>

</div>

<div dir="rtl">

## معرفی

ساعت دقیق تهران را رأس هر دقیقه در اسمت می‌گذارد، تاریخ شمسی را در بیو، پیام‌های پاک‌شده و ویرایش‌شده را نگه می‌دارد، عکس‌های زمان‌دار را قبل از محو شدن ذخیره می‌کند و وقتی نیستی با هوش مصنوعی جواب می‌دهد. چیزی نصب نمی‌کنی: ثبت‌نام و همه‌ی تنظیمات از [self.arizoteam.ir](https://self.arizoteam.ir).

## نمای برنامه

<table>
<tr>
<td colspan="2" valign="top" dir="rtl">

<img src="assets/preview.png" width="100%" alt="پنل وب آریزو سلف">

**پنل وب**<br>پیش‌نمایش زنده‌ی پروفایل، ۳۲ قلم ساعت و همه‌ی تنظیمات در یک صفحه.

</td>
</tr>
<tr>
<td width="50%" valign="top" dir="rtl">

<img src="assets/demo.svg" width="100%" alt="ساعت زنده در اسم">

**ساعت زنده در اسم**<br>اسم رأس ثانیه‌ی صفر هر دقیقه عوض می‌شود، با حالت ۱۲ یا ۲۴ ساعته.

</td>
<td width="50%" valign="top" dir="rtl">

<img src="assets/security.svg" width="100%" alt="تأیید دومرحله‌ای">

**تأیید دومرحله‌ای**<br>ورود به پنل با Google Authenticator و ۸ کد پشتیبان یک‌بارمصرف.

</td>
</tr>
</table>

## امکانات

| امکان | توضیح |
|:---|:---|
| **ساعت و تاریخ** | ساعت تهران در اسم با ۳۲ قلم، بیو با تاریخ شمسی و مناسبت‌ها، حالت خواب |
| **پیام‌ها** | نگه‌داشتن پیام‌های پاک‌شده و ویرایش‌شده، ذخیره‌ی عکس و ویدیوی زمان‌دار |
| **حریم خصوصی** | حالت روح (خواندن بدون تیک دوم)، فیلتر سکوت و حذف دوطرفه |
| **دستیار** | منشی هنگام نبودن، جواب هوش مصنوعی، اعلان چت‌های مهم با ربات جدا |
| **امنیت** | تأیید دومرحله‌ای، نشست رمزنگاری‌شده با AES-256، پشتیبان رمزدار |

## شروع

- **کاربر آریزو:** در [سایت](https://self.arizoteam.ir) ثبت‌نام کن، اکانت تلگرامت را با کد یا QR وصل کن و امکانات را روشن کن. کد اشتراک را از [صفحه‌ی خرید](https://self.arizoteam.ir/buy/) با تون‌کوین می‌گیری.
- **پنل مدیریت اختصاصی:** یک نسخه‌ی جدا که مدیرش خودت هستی. برای کاربرهای خودت کد اشتراک می‌سازی، کاربرها را می‌بینی، تمدید یا قطع می‌کنی. لایسنس را از [صفحه‌ی خرید](https://self.arizoteam.ir/buy/?p=panel) می‌گیری و [ویزارد راه‌اندازی](https://self.arizoteam.ir/setup/) پنل را روی حساب رایگان Cloudflare و GitHub خودت نصب می‌کند.

## دستورها

| دستور | کار |
|:---|:---|
| <code dir="ltr">.ghost on</code> / <code dir="ltr">.ghost off</code> | روشن و خاموش کردن حالت روح در همین گفتگو |
| <code dir="ltr">.read</code> / <code dir="ltr">.read all</code> | خواندن بی‌صدای همین چت، یا همه‌ی پیام‌های خوانده‌نشده |
| <code dir="ltr">.mute</code> / <code dir="ltr">.unmute</code> | ساکت کردن کسی (ریپلای یا <code dir="ltr">@username</code>) و حذف دوطرفه‌ی پیام‌هایش |
| <code dir="ltr">.watch</code> / <code dir="ltr">.watch admins</code> / <code dir="ltr">.unwatch</code> | اعلان پیام‌های این چت، یا فقط ادمین‌ها، با ربات اعلان |
| <code dir="ltr">/start</code> · <code dir="ltr">/test</code> · <code dir="ltr">/status</code> | در ربات دستیار: منو و مینی‌اپ، پیام آزمایشی، وضعیت اتصال |

## مجوز

آریزو سلف نرم‌افزاری اختصاصی است؛ [LICENSE](LICENSE) و [DISCLAIMER](DISCLAIMER.md) را ببینید.

</div>

<div align="center" dir="rtl">

<a href="https://self.arizoteam.ir"><img src="assets/readme/footer.svg" width="100%" alt="Arizo Team"></a>

<sub>© ۲۰۲۶ آریزو تیم. همه‌ی حقوق محفوظ است.</sub>

</div>
