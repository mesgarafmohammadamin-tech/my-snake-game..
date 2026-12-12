# Snake Game — Mesgarof

بازی مار نئونی مستقل و آماده انتشار روی GitHub Pages.

## اجرا
فایل `index.html` را در مرورگر باز کنید یا پوشه را در یک مخزن GitHub قرار دهید و GitHub Pages را روی شاخه اصلی و مسیر ریشه فعال کنید.

## فایل‌ها
- `index.html` رابط بازی و منوها
- `style.css` طراحی واکنش‌گرا و تم‌ها
- `script.js` منطق بازی، کنترل‌ها، امتیاز، مراحل و صدا
- `assets/main-logo.png` لوگوی اصلی ارسالی
- `assets/signature-logo.png` تصویر امضای ارسالی

## کنترل
- موبایل: دکمه‌های چهارجهته یا کشیدن انگشت روی صفحه بازی
- کامپیوتر: کلیدهای جهت‌دار یا WASD
- عبور از لبه‌ها: مار از سمت مقابل وارد می‌شود.
- توقف: دکمه توقف؛ Escape در کامپیوتر نیز بازی را متوقف می‌کند.

## نکته‌ها
- رکورد با `localStorage` روی همان مرورگر و دستگاه ذخیره می‌شود.
- سرعت در هر درجه سختی ثابت است.
- در حالت موانع، هر ۵ میوه چیدمان مرحله بعد ساخته می‌شود.
- برای موسیقی، از صدای تولیدشده در مرورگر استفاده شده و فایل موسیقی خارجی لازم نیست.
- فونت Vazirmatn در صورت اتصال اینترنت از Google Fonts بارگیری می‌شود؛ در نبود اینترنت فونت جایگزین سیستم استفاده می‌شود.


### Visual update
- Grass and stone arenas now use distinct ground textures and snake designs.
- The stone arena uses grey slate pavers with sparse moss patches.
- Obstacles are raised and textured; brick, wood, and faceted rock styles are distinct.
- Obstacle clusters can appear as singles, pairs, or three-cell L shapes. The old round two-dot moss obstacle has been removed.
- Fruit is drawn with saturated gradients, bright outlines, and a glow for stronger contrast.
