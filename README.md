# 💰 Ageh – Spot Calculator

<p align="center">
  <img src="https://img.shields.io/badge/License-GPLv3-blue.svg" alt="License: GPL-3.0">
  <img src="https://img.shields.io/badge/Platform-Web-lightgrey" alt="Platform: Web">
  <img src="https://img.shields.io/badge/Language-Persian%20%7C%20English-brightgreen" alt="Languages">
  <img src="https://img.shields.io/badge/Dark_Mode-✓-success" alt="Dark Mode">
</p>

<p align="center">
  <strong>ابزاری سبک و هوشمند برای شبیه‌سازی سناریوهای سرمایه‌گذاری اسپات</strong>
  <br>
  <em>فراتر از محاسبه؛ آینه‌ای برای تصمیم‌گیری آگاهانه</em>
</p>

---

> ⚠️ **سلب مسئولیت مهم / Important Disclaimer**  
> این نرم‌افزار صرفاً یک ابزار شبیه‌سازی آموزشی است و **به هیچ وجه توصیه مالی، سرمایه‌گذاری یا مشاوره حرفه‌ای محسوب نمی‌شود**. بازارهای مالی ذاتاً پرریسک هستند و امکان از دست رفتن بخشی یا تمام سرمایه وجود دارد. مسئولیت کلیه تصمیمات و تحلیل‌ها بر عهده کاربر است.  
>   
> This software is purely an educational simulation tool and **does not constitute financial advice, investment recommendation, or professional consultation**. Financial markets carry inherent risks, and partial or total loss of capital is possible. All decisions and analyses are solely the user's responsibility.

---

## 🌐 زبان / Language

- [فارسی](#-توضیحات-فارسی)
- [English](#-english-description)

---

## 📋 توضیحات فارسی

### ✨ ویژگی‌های کلیدی

- 🎯 **محاسبه آنی سود/زیان**: نمایش لحظه‌ای PnL و ROI بر اساس ورودی‌های کاربر
- 📊 **اسلایدر سناریو**: تنظیم درصد رشد/کاهش قیمت و به‌روزرسانی خودکار قیمت هدف
- 💱 **پشتیبانی از دارایی‌های متنوع**: BTC، ETH، SOL، PAXG و قابلیت توسعه
- 🌙 **طراحی دارک‌مود**: رابط کاربری بهینه‌شده با Tailwind CSS و رنگ‌بندی حرفه‌ای
- 📱 **واکنش‌گرا**: تجربه کاربری یکسان در دسکتاپ و موبایل
- 🔒 **محلی‌بودن داده‌ها**: تمام محاسبات در مرورگر کاربر انجام می‌شود؛ هیچ داده‌ای به سرور ارسال نمی‌گردد
- 🧩 **سبک و بدون وابستگی**: اجرا با Alpine.js و Tailwind CDN، بدون نیاز به بیلد یا نصب

### 🛠 فناوری‌های استفاده‌شده

| فناوری | کاربرد |
|--------|---------|
| HTML5 + CSS3 | ساختار و استایل پایه |
| Tailwind CSS | استایل‌دهی سریع و دارک‌مود |
| Alpine.js | مدیریت حالت و تعاملات فرانت‌اند |
| Vazirmatn Font | تایپوگرافی فارسی بهینه |
| TradingView Widget | نمایش زنده قیمت‌های بازار (اختیاری) |

### 🚀 راه‌اندازی سریع

```bash
# ۱. کلون کردن مخزن
git clone https://github.com/your-username/ageh-spot-calculator.git
cd ageh-spot-calculator

# ۲. باز کردن فایل در مرورگر
# کافی است فایل index.html را مستقیماً در مرورگر خود باز کنید
# یا از یک سرور محلی ساده استفاده نمایید:

# با Python
python3 -m http.server 8000

# با Node.js (در صورت نصب http-server)
npx http-server -p 8000

# سپس به آدرس http://localhost:8000 مراجعه کنید
```

> 💡 **نکته**: این پروژه کاملاً استاتیک است و برای اجرا نیاز به بک‌اند، دیتابیس یا فرآیند بیلد ندارد.

### 📁 ساختار پروژه

```
ageh-spot-calculator/
├── index.html          # فایل اصلی برنامه
├── README.md           # مستندات پروژه
├── LICENSE             # لایسنس GPL-3.0
└── .gitignore          # فایل‌های نادیده‌گرفته‌شده توسط گیت
```

### ⚙️ سفارشی‌سازی

- **تغییر دارایی‌ها**: بخش `<select>` در فایل `index.html` را ویرایش کنید.
- **تنظیم رنگ‌بندی**: مقادیر `brand` و `dark` در کانفیگ Tailwind را تغییر دهید.
- **افزودن زبان**: با استفاده از الگوی Alpine.js و آبجکت‌های ترجمه، پشتیبانی از زبان‌های جدید اضافه کنید.

### 🤝 مشارکت در توسعه

از مشارکت‌های جامعه متن‌باز استقبال می‌کنیم! برای مشارکت:

1. فورک کردن مخزن
2. ایجاد برنچ برای ویژگی جدید (`git checkout -b feature/amazing-feature`)
3. کامیت تغییرات (`git commit -m 'feat: add amazing feature'`)
4. پوش به برنچ (`git push origin feature/amazing-feature`)
5. ارسال Pull Request

> 📝 لطفاً قبل از ارسال PR، کد را با کامنت‌های فارسی مستند کنید و از فرمت‌دهی یکسان پیروی نمایید.

### 📜 لایسنس

این پروژه تحت لایسنس **GNU General Public License v3.0** منتشر شده است.  
به این معنا که شما آزادید کد را استفاده، مطالعه، تغییر و توزیع کنید، مشروط بر اینکه:
- نسخه‌های تغییریافته نیز تحت همین لایسنس منتشر شوند
- منبع اصلی و حقوق پدیدآورنده محترم شمرده شود

متن کامل لایسنس در فایل [LICENSE](LICENSE) موجود است.

---

## 📋 English Description

### ✨ Key Features

- 🎯 **Instant P&L Calculation**: Real-time profit/loss and ROI display based on user inputs
- 📊 **Scenario Slider**: Adjust growth/decline percentage with automatic target price update
- 💱 **Multi-Asset Support**: BTC, ETH, SOL, PAXG + extensible architecture
- 🌙 **Dark Mode UI**: Polished interface powered by Tailwind CSS
- 📱 **Responsive Design**: Seamless experience across desktop and mobile
- 🔒 **Local-First**: All calculations run in-browser; zero data leaves the user's device
- 🧩 **Lightweight & Dependency-Free**: Runs with Alpine.js + Tailwind CDN; no build step required

### 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 + CSS3 | Core structure & styling |
| Tailwind CSS | Utility-first styling & dark mode |
| Alpine.js | Reactive frontend state management |
| Vazirmatn Font | Optimized Persian typography |
| TradingView Widget | Live market overview (optional) |

### 🚀 Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/your-username/ageh-spot-calculator.git
cd ageh-spot-calculator

# 2. Open in browser
# Simply open index.html in your browser
# Or serve locally:

# Using Python
python3 -m http.server 8000

# Using Node.js (if http-server installed)
npx http-server -p 8000

# Then visit http://localhost:8000
```

> 💡 **Note**: This is a fully static project. No backend, database, or build process is required.

### 📁 Project Structure

```
ageh-spot-calculator/
├── index.html          # Main application file
├── README.md           # Project documentation
├── LICENSE             # GPL-3.0 License
└── .gitignore          # Git ignore rules
```

### ⚙️ Customization

- **Change assets**: Edit the `<select>` options in `index.html`
- **Adjust theme**: Modify `brand` and `dark` color values in Tailwind config
- **Add languages**: Extend i18n support using Alpine.js reactive objects

### 🤝 Contributing

Community contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

> 📝 Please document your code with clear comments and follow consistent formatting.

### 📜 License

Distributed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for full terms.

In short: You are free to use, modify, and distribute this software, provided that:
- Derivative works are also licensed under GPL-3.0
- Original authorship and copyright notices are preserved

---

## 🙏 قدردانی / Acknowledgements
- [TradingView](https://www.tradingview.com) – ویجت‌های تحلیل بازار

---
