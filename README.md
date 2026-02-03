# Cash & Wallet Manager — VIP Gold (Apps Script)

واجهة ويب احترافية لإدارة **الصندوق والمحافظ الإلكترونية** باستخدام **Google Apps Script + Google Sheets**.

## المزايا (VIP)
- تسجيل دخول (USERS) + صلاحيات (Role محفوظ داخل التوكن)
- Dashboard: إجمالي الرصيد + إجمالي مقبوضات/مدفوعات اليوم
- عرض الحسابات بشكل كروت (Wallets)
- عرض عمليات يوم محدد + إجماليات
- إضافة عملية (مقبوضات أو مدفوعات فقط) مع تحديث فوري لأرصدة WALLETS
- تحديث تلقائي كل 20 ثانية + زر تحديث الآن
- طباعة صفحة العمليات (Print CSS)

---

## هيكل الشيت (مطابق لبياناتك)
### USERS
- A USERNAME
- B PASSWORD
- C ROLE
- D IS_ACTIVE

### WALLETS
- A WALLET_ID
- B ACCOUNT_NAME
- C TYPE
- D OPENING_BALANCE
- E RECEIPTS_TOTAL
- F PAYMENTS_TOTAL
- G MOVEMENT_NET
- H CURRENT_BALANCE

### TXNS
- A Date
- B ACCOUNT (اسم الحساب)
- C WALLET_ID (تلقائي)
- D RECEIPTS
- E PAYMENTS
- F DESC
- G REF
- H CREATED_AT (تلقائي)

### DASHBOARD (اختياري)
- الترويسة في السطر 6
- البيانات من السطر 7: (اسم الحساب | النوع | الرصيد الحالي)

---

## خطوات التشغيل (من غير ما تتوه)
1) افتح Google Sheet (نفس الشيت الذي عندك).  
2) Extensions → Apps Script.  
3) أنشئ الملفات التالية داخل المشروع:
- `Code.gs`
- `Index.html`
- `Styles.html`
- `App.html`

ثم انسخ محتوى كل ملف من هذا الريبو.

4) Deploy → New deployment → Web app
- Execute as: **Me**
- Who has access: **Anyone** (أو حسب رغبتك)

5) افتح رابط الـ Web App.

> ملاحظة: عند إضافة عملية جديدة يتم تحديث رصيد المحفظة مباشرة داخل WALLETS.

---

## GitHub
هذا الريبو مخصص لنسخ الأكواد ومشاركتها على GitHub (مصدر المشروع).  
التشغيل النهائي يكون من داخل Google Apps Script.

---

## ترخيص
MIT
