# چشم انسان سه‌بعدی — تعاملی
# 3D Human Eye — Interactive

پروژه‌ای تعاملی با Three.js (WebGL + GLSL) برای درک ساختار، اپتیک، عیوب بینایی و دید رنگی چشم انسان — بدون نیاز به نصب هیچ وابستگی؛ یک فایل HTML است که مستقیم در مرورگر اجرا می‌شود.

An interactive Three.js (WebGL + GLSL) project to understand the anatomy, optics, vision defects and color vision of the human eye — no installation required; a single HTML file that runs directly in the browser.

**سازنده / Author:** پارسا دریابر / dev_nightmare ([devnightmareee](https://github.com/devnightmareee))

**🌐 نمونه آنلاین / Live demo:** https://human-eye-3d.devparsa.workers.dev/

**تقدیر ویژه / Special thanks:** سرکار آقای **نجف نجفی** — معلم و راهنمای این پروژه که با کمک و حمایت‌هایشان این اثر شکل گرفت. / Special gratitude to **Najaf Najafi**, the teacher and mentor of this project, whose help and support made it possible.

---

## فایل‌ها / Files

| فایل | توضیح |
|---|---|
| [`index.html`](./index.html) | نسخه اصلی سه‌بعدی (desktop) |
| [`responsive.html`](./responsive.html) | نسخه ریسپانسیو — بهینه‌شده برای موبایل، تبلت و تخته‌های هوشمند (bottom-sheet panels, safe-area, touch targets, double-tap reset) |


## ویژگی‌ها / Features

- **حالت آناتومی:** کره چشم، شبکیه با رگ‌های کرون‌شده، مشیمیه (لایه‌های هالر/ساتلر/کوریوکاپیلاریس)، عصب بینایی با فاسیکول‌ها، جسم مژگانی و زونول‌ها — قابل چرخش، برش (cutaway) و بزرگنمایی
- **حالت اپتیک:** مدل گاسترلاند، پرتوهای حجمی GLSL، عدسی اصلاحی BK7، تصویر معکوس روی شبکیه، دیافراگم/انحراف کانونی
- **عیوب بینایی:** نزدیک‌بینی، دوربینی، پیرچشمی، آستیگماتیسم، آب‌مروارید + کاشت IOL — با دکمه اصلاح خودکار
- **دید رنگی:** ماتریس‌های CVD (پروتانوپیا، دوترانوپیا، تریتانوپیا، آکروماتوپسی)، صفحه ایشیهارا، پاسخ مخروط‌ها S/M/L
- **شبیه‌ساز دید «از چشم آن‌ها»:** جداول اسنلن، صحنه، ایشیهارا با محوشدگی فیزیکی
- **جلوه‌های GLSL سفارشی:** عنبیه با الیاف شعاعی و کولاتت، مردمک زنده با هیپوس و میکروساکاد، قرنیه خیس با کچ‌لایت، عدسی زنده با ابرهای تیندل آب‌مروارید، ستاره‌ای آیری کانونی

- **Anatomy mode:** eyeball, retina with procedural vessels, choroid (Haller/Sattler/choriocapillaris), optic nerve with fascicles, ciliary body & zonules — rotatable, cutaway and macro views
- **Optics mode:** Gullstrand model, volumetric GLSL light beams, BK7 corrective lens, inverted retinal image, defocus
- **Vision defects:** myopia, hypermetropia, presbyopia, astigmatism, cataract + IOL implantation — with one-click auto-fix
- **Color vision:** CVD matrices (protanopia, deuteranopia, tritanopia, achromatopsia), Ishihara plates, S/M/L cone response
- **"Through their eyes" POV simulator:** Snellen charts, scene, Ishihara with physical blur
- **Custom GLSL shaders:** iris with radial fibres & collarette, living pupil with hippus & microsaccades, wet cornea with catchlights, living lens with cataract Tyndall clouds, Airy focal starburst

## اجرا / Run

فایل `index.html` را مستقیم در مرورگر باز کنید (نیاز به سرور و نصب ندارد؛ ماژول‌های Three.js از CDN بارگذاری می‌شوند).

Open `index.html` directly in a browser (no server or installation needed; Three.js modules load from CDN).

**کلیدهای میانبر / Shortcuts:** `1–4` تغییر حالت · `L` برچسب‌ها · `N` یادداشت‌ها · `R` بازنشانی دوربین

**Keyboard:** `1–4` switch modes · `L` labels · `N` notes · `R` reset camera

## لایسنس / License

MIT — جزئیات در فایل [LICENSE](./LICENSE). / Details in the [LICENSE](./LICENSE) file.
