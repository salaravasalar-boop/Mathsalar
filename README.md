# آزمایشگاه ریاضی — Math Lab

سایت آموزشی تعاملی ریاضی پایه‌های هفتم تا نهم.

## نسخه توسعه‌یافته
فایل بسته کامل سایت با نام `mathlab-parent-dashboard.zip` در محیط تحویل ChatGPT آماده شده است. برای انتشار GitHub Pages باید محتویات ZIP (فایل `index.html` و پوشه `assets/`) در ریشه مخزن قرار بگیرد؛ تا وقتی این فایل‌ها بارگذاری نشده‌اند، سایت از GitHub Pages قابل اجرا نیست.

## اتصال امن Supabase
- Project URL: https://fzgnnwcfgwrkwwapuxio.supabase.co
- Edge Function: `mathlab-parent`
- Endpoint: `/functions/v1/mathlab-parent`
- جداول: `public.student_accounts` و `public.student_progress`
- RLS برای هر دو جدول فعال است و دسترسی مستقیم anon/authenticated لغو شده است.
- کلید service-role نباید در فایل‌های مرورگر یا مخزن GitHub قرار بگیرد.

### عملیات Edge Function
- `register_student`: ایجاد حساب دانش‌آموز و صدور کد والد و توکن همگام‌سازی
- `sync_progress`: ثبت پیشرفت درس‌ها
- `parent_report`: دریافت گزارش دانش‌آموز با کد والد

## انتشار بدون نمایش ایمیل
GitHub Pages لینک سایت را بر اساس نام کاربری و مخزن می‌سازد؛ ایمیل Gmail در URL عمومی نمایش داده نمی‌شود. لینک مورد انتظار:
https://salaravasalar-boop.github.io/Mathsalar/

برای خصوصی نگه‌داشتن ایمیل، در GitHub Settings → Emails گزینه‌های مخفی‌سازی ایمیل و بلاک‌کردن pushهایی که ایمیل خصوصی را افشا می‌کنند فعال باشند. در commitها از ایمیل خصوصی استفاده نکنید؛ GitHub no-reply email مناسب است.

## وضعیت فعلی
مخزن آماده دریافت فایل‌های سایت است. انتشار Pages پس از بارگذاری `index.html` و پوشه `assets/` و فعال‌کردن Pages از شاخه `main` انجام می‌شود.
