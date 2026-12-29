<div align="center">

<img src="assets/banner.png" alt="Relay Academy — آکادمی رله و حفاظت، Persian electrical-protection academy" width="100%" />

<br/>

[![Version](https://img.shields.io/badge/version-1.0.0-f5b041?style=for-the-badge)](CHANGELOG.md)
[![Live](https://img.shields.io/badge/live-relay.iphr.qzz.io-172334?style=for-the-badge)](https://relay.iphr.qzz.io)
[![Language](https://img.shields.io/badge/language-%D9%81%D8%A7%D8%B1%D8%B3%DB%8C%20(RTL)-f5b041?style=for-the-badge)](#-فارسی)
[![License](https://img.shields.io/badge/license-Proprietary-lightgrey?style=for-the-badge)](LICENSE)

### ⚡ Visit the academy — ورود به آکادمی

[![Open Relay Academy](https://img.shields.io/badge/⚡_Relay_Academy-Open_the_academy-f5b041?style=for-the-badge)](https://relay.iphr.qzz.io)
[![Fallback link](https://img.shields.io/badge/fallback-relay--academy.behnoudet.workers.dev-172334?style=for-the-badge)](https://relay-academy.behnoudet.workers.dev)

🌐 **Live:** [relay.iphr.qzz.io](https://relay.iphr.qzz.io) ·
**Fallback:** [relay-academy.behnoudet.workers.dev](https://relay-academy.behnoudet.workers.dev)
(use the fallback if the main domain is filtered or unreachable on your network)

**Relay Academy (آکادمی رله و حفاظت)** — a Persian, fully right-to-left online
academy for electrical protection and relay testing.

</div>

---

## What is Relay Academy?

**Relay Academy** is a specialist online learning platform for power-system
protection engineers and technicians. It teaches the practical side of the
field — protective relays, relay testing, and substation commissioning — in
Persian, with a complete learning-management system around the courses:
student dashboards, quizzes, support tickets, announcements, enrollments and
payments, notifications, and a full admin panel.

The whole academy runs at the edge on Cloudflare: a Next.js application
deployed to Cloudflare Workers via OpenNext, backed by a D1 (SQLite) database.

> 🌐 **Live:** [relay.iphr.qzz.io](https://relay.iphr.qzz.io)
> · 📖 **User guide (Persian):** [docs/user-guide-fa.md](docs/user-guide-fa.md)
> · 📝 **Changes:** [CHANGELOG.md](CHANGELOG.md)

## ✨ Features

| | | |
|---|---|---|
| 📚 **Courses & lessons**<br/>Structured specialist courses — protective relays, relay testing, substation commissioning — broken into lessons students work through step by step | 🎓 **Student dashboard**<br/>Each student gets a personal dashboard with their enrolled courses, progress and activity at a glance | 🧪 **Quizzes**<br/>Assessments attached to the learning path so students can check their understanding of protection concepts |
| 🎫 **Tickets & support**<br/>Built-in support-ticket system: students ask, the academy team answers, everything tracked in one place | 📣 **Announcements**<br/>Academy-wide announcements keep students informed about new courses, schedules and news | 🛠️ **Admin panel**<br/>Full administration for courses, lessons, students, enrollments and content — no code changes needed for day-to-day operation |
| 💳 **Enrollments & payments**<br/>Course enrollment flow with payment handling, so paid courses open automatically for enrolled students | 🔔 **Notifications**<br/>Students are notified about the things that matter — announcements, ticket replies and course updates | 🇮🇷 **Persian RTL experience**<br/>Fully right-to-left Persian interface with the Vazirmatn typeface and a dark navy / amber visual identity |

## 🖼️ Gallery

<img src="assets/gallery.png" alt="A look at Relay Academy — home, about, and the specialist courses" width="100%" />

## 🏗️ Architecture (overview)

Relay Academy is a single full-stack application running at the edge:

```
        Students / Admins (browser, Persian RTL UI)
                          │
                          ▼
        ┌─────────────────────────────────────┐
        │   Cloudflare Workers (edge)         │
        │   Next.js app via OpenNext          │
        │   pages · API routes · auth         │
        └──────────────────┬──────────────────┘
                           │
                           ▼
        ┌─────────────────────────────────────┐
        │   Cloudflare D1 (SQLite)            │
        │   users · courses · lessons         │
        │   quizzes · tickets · enrollments   │
        │   payments · announcements          │
        └─────────────────────────────────────┘
```

- **Frontend & backend in one codebase:** Next.js (App Router) with TypeScript
  serves both the Persian RTL interface and the API.
- **Edge deployment:** OpenNext adapts the Next.js build for Cloudflare
  Workers, so the academy runs close to its users with no traditional server
  to maintain.
- **Data:** Cloudflare D1 (SQLite) stores accounts, course content, quiz
  results, support tickets, enrollments/payments and announcements.
- **Auth:** credential-based accounts with hashed passwords and signed
  session tokens; role separation between students and administrators.

## 🛠️ Tech stack

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers%20%2B%20D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![OpenNext](https://img.shields.io/badge/OpenNext-Cloudflare-f5b041?style=flat-square)
![RTL](https://img.shields.io/badge/UI-Persian%20RTL%20%C2%B7%20Vazirmatn-172334?style=flat-square)

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router), React 19 |
| Language | TypeScript |
| Hosting | Cloudflare Workers via OpenNext |
| Database | Cloudflare D1 (SQLite) |
| Auth | Hashed passwords (bcrypt), signed session tokens (JWT) |
| Interface | Persian, fully RTL, Vazirmatn typeface, dark navy / amber theme |

## 🗺️ Roadmap

- [ ] Certificates of completion for finished courses
- [ ] Richer quiz analytics for students and instructors
- [ ] Course discussion / Q&A under each lesson
- [ ] Mobile app (PWA install experience)
- [ ] More specialist tracks: distance protection, transformer protection, IEC 61850

## 📄 License & source

This repository is a **public showcase**: documentation and artwork only.
The source code of Relay Academy is private and proprietary — see
[LICENSE](LICENSE). Students and visitors are welcome to use the live
academy at
[relay.iphr.qzz.io](https://relay.iphr.qzz.io).

---

<div dir="rtl" lang="fa">

## 🇮🇷 فارسی

**آکادمی رله و حفاظت (Relay Academy)** یک آکادمی آنلاین تخصصی فارسی‌زبان در
حوزهٔ حفاظت الکتریکی و تست رله است؛ برای مهندسان و تکنسین‌های حفاظت سیستم‌های
قدرت که می‌خواهند جنبهٔ عملی کار — رله‌های حفاظتی، تست رله و راه‌اندازی
پست‌های برق — را به‌صورت ساخت‌یافته یاد بگیرند.

🌐 **سایت آکادمی:** [relay.iphr.qzz.io](https://relay.iphr.qzz.io)
· 📖 **راهنمای کاربری:** [docs/user-guide-fa.md](docs/user-guide-fa.md)

### امکانات

- 📚 **دوره‌ها و درس‌ها:** دوره‌های تخصصی رله‌های حفاظتی، تست رله و راه‌اندازی
  پست، تقسیم‌شده به درس‌های گام‌به‌گام
- 🎓 **داشبورد دانشجو:** دوره‌های ثبت‌نامی، پیشرفت و فعالیت هر دانشجو در یک نگاه
- 🧪 **آزمون:** سنجش آموخته‌ها در مسیر یادگیری
- 🎫 **تیکت و پشتیبانی:** پرسش دانشجو و پاسخ تیم آکادمی، همه در یک جا
- 📣 **اطلاعیه‌ها:** خبرهای آکادمی، دوره‌های جدید و برنامه‌ها
- 🛠️ **پنل مدیریت:** مدیریت کامل دوره‌ها، درس‌ها، دانشجویان و ثبت‌نام‌ها
- 💳 **ثبت‌نام و پرداخت:** فرایند ثبت‌نام دوره همراه با پرداخت؛ دورهٔ خریداری‌شده
  به‌صورت خودکار برای دانشجو باز می‌شود
- 🔔 **اعلان‌ها:** اطلاع‌رسانی اطلاعیه‌ها، پاسخ تیکت‌ها و به‌روزرسانی دوره‌ها
- 🇮🇷 **تجربهٔ فارسی راست‌چین:** رابط کاربری کاملاً راست‌چین با فونت وزیرمتن و
  هویت بصری سرمه‌ای تیره و کهربایی

### فناوری

آکادمی روی لبهٔ شبکهٔ کلادفلر اجرا می‌شود: اپلیکیشن Next.js با TypeScript که
با OpenNext روی Cloudflare Workers مستقر شده و داده‌ها در پایگاه دادهٔ
D1 (SQLite) نگهداری می‌شوند.

### مجوز

این مخزن یک **ویترین عمومی** است و فقط مستندات و تصاویر را در بر می‌گیرد؛ کد
منبع آکادمی خصوصی و اختصاصی است ([LICENSE](LICENSE)). برای استفاده از آکادمی
به [سایت زنده](https://relay.iphr.qzz.io) مراجعه کنید.

</div>
