---
name: "Khuzestan Sports Network"
description: "طراحی پلتفرم اشتراک و خدمات ورزشی خوزستان — سه کانسپت مستقل (Athletic Editorial، Digital Club Pass، Local Discovery) با زبان فارسی RTL و پالت ورزشی پریمیوم"
---

## Overview

این سیستم طراحی برای پلتفرم اشتراک ورزشی و رفاه سازمانی (شروع از خوزستان / اهواز) ساخته شده است. هدف، ترکیب انرژی یک برند ورزشی معاصر، سادگی یک اپلیکیشن مصرفی روزمره و دقت یک محصول مالی است. سه خانواده بصری مستقل بر پایه یک برند، فونت، زبان (`fa`, `dir="rtl"`) و پالت مشترک کار می‌کنند:

- **A — Athletic Editorial:** پس‌زمینه سفید، تیترهای قدرتمند فارسی، عکاسی ورزشی ادیتوریال تمام‌عرض، ترکیب‌های ناهم‌اندازه هم‌تراز و نوارهای مشکی و لیمویی کنترل‌شده.
- **B — Digital Club Pass:** کارت عضویت و پنل‌های مشکی شاخص روی سطوح سفید، ساختار مدولار کارت دیجیتال، تأکید بر اعتبار، رزرو و پذیرش QR با ریتم عددی دقیق.
- **C — Local Discovery:** اکتشاف شبکه، نقشه و فهرست همگام، طراحی کم‌تزئین و جستجومحور با چیدمان شهری و داده‌های کاربردی.

### قواعد و محدودیت‌های کلیدی (Do's and Don'ts)
- **Light-first:** پس‌زمینه اصلی صفحات `#FFFFFF` و سطوح ثانویه `#F4F5F2` است. از تم تماماً تاریک یا پس‌زمینه تماماً فسفری پرهیز کنید.
- **کنتراست لیمویی:** متن مشکی (`#101010`) روی پس‌زمینه لیمویی (`#C6FF00`) اجباری است. قرار دادن متن لیمویی روی سفید یا متن سفید روی لیمویی ممنوع است.
- **عدم استفاده از افکت‌های تزئینی:** از گرادیان نئونی، glow، glassmorphism (`backdrop-blur`)، سایه‌های سنگین، border رنگین و حباب‌های تزئینی پرهیز کنید.
- **راست‌به‌چپ (RTL) و ارقام:** `lang="fa" dir="rtl"` در ریشه صفحه الزامی است. اعداد مالی و کردیت با `tabular-nums` و بدون `letter-spacing` منفی نمایش داده شوند. شماره موبایل، کد OTP، کد QR و شناسه سفارش در کانتینر `dir="ltr"` ایزوله شوند.

## Colors

پالت رنگی بر اساس کنتراست بالا (مشکی جوهر و سفید خالص) با رنگ تأکید لیمویی (`#C6FF00`) برای CTA اصلی و نقاط تصمیم‌گیری طراحی شده است. رنگ موفقیت (`#17653A`) از لیمویی برند کاملاً متمایز است.

```yaml
colors:
  brand-accent: "#C6FF00"
  on-brand-accent: "#101010"
  ink: "#101010"
  on-ink: "#FFFFFF"
  primary: "#101010"
  on-primary: "#FFFFFF"
  secondary: "#C6FF00"
  on-secondary: "#101010"
  surface: "#FFFFFF"
  on-surface: "#101010"
  surface-container: "#F4F5F2"
  on-surface-container: "#101010"
  surface-container-high: "#E8EAE3"
  on-surface-container-high: "#101010"
  surface-variant: "#F4F5F2"
  on-surface-variant: "#555952"
  outline: "#DDE0D8"
  outline-strong: "#101010"
  success: "#17653A"
  on-success: "#FFFFFF"
  success-container: "#E7F5EC"
  on-success-container: "#17653A"
  danger: "#B42318"
  on-danger: "#FFFFFF"
  danger-container: "#FEECEB"
  on-danger-container: "#B42318"
  warning: "#854D0E"
  on-warning: "#FFFFFF"
  warning-container: "#FEF6D8"
  on-warning-container: "#854D0E"
```

## Typography

فونت رسمی و مرجع پروژه **یکان‌بخ (Yekan Bakh)** است که با ۸ فایل `.woff` در پوشه `uploads/` بارگذاری شده است:
- `Thin (100)`: `yekanbakh-thin-e97334.woff`
- `Light (300)`: `yekanbakh-light-e112d9.woff`
- `Regular (400)`: `yekanbakh-regular-cd45d3.woff` — متن اصلی و بدنه
- `SemiBold (600)`: `yekanbakh-semibold-6aaebd.woff` — کنترل‌ها، دکمه‌ها و برچسب‌ها
- `Bold (700)`: `yekanbakh-bold-4d10c2.woff` — تیترهای بخش و کارت‌ها
- `ExtraBold (800)`: `yekanbakh-extrabold-80cdf3.woff` — تیترهای نمایشی و لندینگ
- `Black (900)`: `yekanbakh-black-f73bdf.woff` — اعداد شاخص و کردیت
- `ExtraBlack (950)`: `yekanbakh-extrablack-65cd86.woff` — تأکیدهای عددی خاص

هیچ `letter-spacing` منفی برای فارسی استفاده نمی‌شود و تمام متن‌ها، ارقام، جداول، فرم‌ها و کنترل‌های نقشه از `Yekan Bakh` استفاده می‌کنند.

```yaml
typography:
  display-lg:
    fontFamily: "Yekan Bakh"
    fontSize: 44px
    fontWeight: 800
    lineHeight: 56px
    letterSpacing: 0px
  display-lg-mobile:
    fontFamily: "Yekan Bakh"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 42px
    letterSpacing: 0px
  credit-hero:
    fontFamily: "Yekan Bakh"
    fontSize: 40px
    fontWeight: 900
    lineHeight: 48px
    letterSpacing: 0px
  credit-hero-mobile:
    fontFamily: "Yekan Bakh"
    fontSize: 32px
    fontWeight: 900
    lineHeight: 40px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Yekan Bakh"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: 0px
  headline-lg-mobile:
    fontFamily: "Yekan Bakh"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Yekan Bakh"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Yekan Bakh"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Yekan Bakh"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Yekan Bakh"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Yekan Bakh"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Yekan Bakh"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Yekan Bakh"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  label-md:
    fontFamily: "Yekan Bakh"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Yekan Bakh"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

طراحی **Mobile-First** بر مبنای عرض `390px` (با پشتیبانی کامل از `320px` تا `430px`) و توسعه واکنش‌گرا برای تبلت (`768px`) و دسکتاپ (`1024px–1440px`) انجام می‌شود. مقیاس فاصله‌گذاری بر پایه مضرب‌های `4px` است.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  3xl: 32px
  4xl: 40px
  5xl: 48px
  6xl: 64px
```

## Elevation & Depth

سلسله‌مراتب بصری به جای سایه‌های سنگین، از تفکیک سطوح (`#FFFFFF` در برابر `#F4F5F2`) و خطوط مرزی ظریف (`1px solid #DDE0D8`) استفاده می‌کند. کارت‌های عضویت شاخص در رنگ مشکی (`#101010`) بدون نیاز به سایه برجسته می‌شوند. سایه ملایم تنها برای نوارهای چسبان پایین (sticky bars) و overlayها مجاز است.

## Shapes

شعاع گوشه‌ها متناسب با نقش کنترل انتخاب می‌شود: `8px` برای نشان‌ها و کنترل‌های کوچک، `12px` برای فیلدهای ورودی و دکمه‌ها، `16px` برای کارت‌های استاندارد، و `24px` برای کارت‌های عضویت شاخص و bottom sheetها.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

تعاملات سریع و کاربردی (`120ms` تا `220ms`) بدون انیمیشن‌های نمایشی یا scroll-jacking. تغییر وضعیت‌ها تنها از `transform`، `opacity` و `color` استفاده می‌کنند و `prefers-reduced-motion` رعایت می‌شود.

```yaml
motion:
  state-change:
    duration: 140ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **لحن:** حرفه‌ای، صمیمی، روشن و ورزشی؛ بدون شعارهای تبلیغاتی پوچ یا کلمات انگلیسی تزئینی.
- **اصطلاحات یکپارچه:** عدد اعتبار همیشه به صورت «۷۲ کردیت» و مفهوم کلی به صورت «اعتبار قابل استفاده» نوشته شود. تفاوت تومان (خرید مستقیم) و کردیت (مصرف شبکه‌ای) همیشه شفاف باشد.
- **شفافیت دمو:** تمامی نام‌های باشگاه نمونه، سازمان‌ها و آمارها صریحاً با برچسب «نمونه نمایشی» مشخص می‌شوند.
- **دکمه‌ها:** برچسب دکمه‌ها همیشه فعل مشخص و نتیجه‌محور دارد (مثلاً «درخواست همکاری سازمانی»، «دریافت کد ورود»، «مشاهده جزئیات پلن»).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
