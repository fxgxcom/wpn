# wpn — اسناد حقوقی WPN VPN

این پوشه همان چیزی است که باید در مخزن عمومی `wpn` روی گیت‌هاب قرار بگیرد و با
GitHub Pages منتشر شود تا گوگل‌پلی لینک HTTPS و رایگانِ سیاست حریم خصوصی و
شرایط استفاده را بپذیرد.

> نسخهٔ آمادهٔ آپلود همین پوشه: `output/wpn-site.zip` (شامل `.nojekyll`).
> در ویندوز اگر فایل‌های مخفی را نمی‌بینید، `.nojekyll` را از این پوشه جدا
> آپلود کنید یا نبودش را نادیده بگیرید؛ فقط برای پردازش‌نشدن Jekyll است.

## فایل‌ها

| فایل | نقش |
| --- | --- |
| `index.html` | سیاست حفظ حریم خصوصی (فارسی + انگلیسی، همان متن داخل برنامه) |
| `terms.html` | شرایط استفاده (فارسی + انگلیسی، همان متن داخل برنامه) |
| `assets/site.css` | استایل مشترک دو صفحه |
| `assets/icon.png` | آیکن ۵۱۲×۵۱۲ برنامه (لوگو و favicon) |
| `assets/apple-touch-icon.png` | آیکن ۱۸۰×۱۸۰ برای بوکمارک موبایل |
| `.nojekyll` | جلوگیری از پردازش Jekyll توسط Pages |

نشانی نهایی بعد از فعال‌سازی Pages:

```
https://fxgxcom.github.io/wpn/            → Privacy Policy
https://fxgxcom.github.io/wpn/terms.html  → Terms of Service
```

> اگر نام کاربری گیت‌هاب شما چیزی جز `fxgxcom` است، دو مقدار
> `legalRepoOwner` و `legalRepoName` در `lib/core/app_links.dart` و همچنین
> نشانی‌های `canonical` و لینک‌های `github.com` داخل دو فایل HTML را عوض
> کنید.

## انتشار با وب‌سایت گیت‌هاب (بدون نصب هیچ ابزاری)

1. به <https://github.com/new> بروید.
2. نام مخزن را `wpn` بگذارید، حالت **Public** را انتخاب و **Create repository**
   را بزنید.
3. در صفحهٔ مخزن، **uploading an existing file** را انتخاب کنید.
4. محتوای همین پوشه (`index.html`، `terms.html`، `.nojekyll` و پوشهٔ
   `assets`) را بکشید و رها کنید. پوشهٔ `assets` باید با همان ساختار آپلود
   شود. سپس **Commit changes**.
5. **Settings → Pages** را باز کنید.
6. در بخش **Build and deployment**، منبع را **Deploy from a branch** بگذارید،
   شاخهٔ **main** و پوشهٔ **/ (root)** را انتخاب و **Save** بزنید.
7. حدود یک دقیقه صبر کنید؛ بالای همان صفحه نشانی
   `https://fxgxcom.github.io/wpn/` نمایش داده می‌شود.

## انتشار با Git / GitHub CLI (اگر نصب دارند)

```powershell
cd site
git init -b main
git add .
git commit -m "Add WPN privacy policy and terms pages"
git remote add origin https://github.com/fxgxcom/wpn.git
git push -u origin main

# فعال‌سازی Pages روی شاخهٔ main
gh api -X POST repos/fxgxcom/wpn/pages `
  -f "source[branch]=main" -f "source[path]=/"
```

## نکته‌های پذیرش در گوگل‌پلی

- لینک باید عمومی و بدون ورود باشد؛ مخزن Public و Pages عمومی هر دو لازم‌اند.
- HTTPS به‌صورت خودکار توسط `github.io` ارائه می‌شود.
- متن سیاست باید با رفتار واقعی برنامه هم‌خوان باشد (همین متن از خود برنامه
  گرفته شده است).
- آدرس لینک‌شده در Play Console باید همان `https://fxgxcom.github.io/wpn/`
  باشد، نه نشانی مخزن.
