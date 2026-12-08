# ICT Market Analyzer — الإصدار الأول

محلل اتجاه الذهب XAUUSD باستخدام بيانات MetaTrader 5، مع API ولوحة تحكم على Render.

## البنية
- Render: FastAPI + PostgreSQL + لوحة التحكم.
- Windows PC أو Windows VPS: MetaTrader 5 + جامع البيانات Python.
- جامع البيانات يرسل الشموع المغلقة والسعر اللحظي إلى Render.

## تنبيه مهم
لا تضع بيانات دخول حساب التداول أو كلمة مرور MT5 في هذا المشروع. الجامع يستخدم جلسة MT5 المفتوحة محلياً فقط، ولا يرسل أوامر تداول.
يجب ضبط `MT5_SYMBOL` على اسم الذهب الدقيق لدى وسيطك، فقد يكون `XAUUSD`, `GOLD` أو اسماً ذا لاحقة.
هذه نسخة تأسيسية؛ قواعد ICT الحالية أولية وتحتاج مراجعة ومعايرة واختباراً تاريخياً قبل الاعتماد عليها.

## النشر على Render
1. ارفع المجلد إلى مستودع GitHub خاص.
2. في Render اختر New > Blueprint ثم اربط المستودع واختر `render.yaml`.
3. راجع الموارد والخطة والتكلفة قبل الموافقة على الإنشاء.
4. سيُنشأ Web Service وقاعدة PostgreSQL. سيولّد Render قيمة `INGEST_TOKEN` تلقائياً.
5. بعد النشر افتح رابط الخدمة ثم `/health` للتأكد من أن الحالة `ok`.
6. من إعدادات الخدمة انسخ قيمة `INGEST_TOKEN` بأمان. لا تشاركها في المحادثات أو المستودعات.

## تشغيل جامع البيانات على Windows
1. ثبّت MetaTrader 5 وسجّل الدخول إلى حساب الوساطة وافتح رمز الذهب في Market Watch.
2. ثبّت Python 3.11 أو 3.12.
3. افتح PowerShell داخل مجلد المشروع:
   `py -m venv .venv`
   `.\.venv\Scripts\Activate.ps1`
   `pip install -r collector/requirements-windows.txt`
4. عيّن متغيرات البيئة:
   `$env:ICT_API_URL="https://YOUR-SERVICE.onrender.com"`
   `$env:ICT_INGEST_TOKEN="ضع_القيمة_السرية_هنا"`
   `$env:MT5_SYMBOL="XAUUSD"`
5. شغّل:
   `python collector/mt5_collector.py`

إذا كان اسم الذهب لدى وسيطك مختلفاً، غيّر `MT5_SYMBOL` إلى الاسم الظاهر في MT5.
اترك MT5 والجامع يعملان على Windows. يمكن نقل الجامع لاحقاً إلى Windows VPS لتشغيل دائم.

## اختبار
- `GET /health`
- `GET /api/latest`
- لوحة التحكم: `/`

## حدود الإصدار الأول
- اتجاه الإطار مبني على swing pivots وقواعد هيكلية أولية.
- اكتشاف FVG وEQH/EQL مبدئي وليس نموذج ICT كاملاً.
- CHoCH وSMT وOTE وOrder Blocks المتقدمة ستضاف في مراحل لاحقة.
- لا توجد أوامر تداول في الكود.
