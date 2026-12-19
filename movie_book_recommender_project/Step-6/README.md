<div dir="rtl" align="right">

# 🏛️ گام ششم: طراحی بهینه‌سازی، تنوع‌بخشی (MMR) و یکپارچه‌سازی سامانه

- **نام و نام خانوادگی:** ابراهیم یدالهی
- **نقش در تیم پروژه:** طراح سیستم و معمار مدل (System & Model Designer)
- **نام پروژه:** سامانه هوشمند و چندحوزه‌ای پیشنهاددهنده فیلم و کتاب (Cross-Domain Recommender System)
- **درس:** آزمایشگاه هوش مصنوعی
- **فایل مرتبط در این پوشه:** [`DESIGN.md`](DESIGN.md)

---

## ۱. مقدمه و شرح وظیفه نقش طراح در گام ششم

در گام پنجم (`Step-5`)، هسته اصلی پیش‌بینی امتیاز بر پایه الگوریتم **فیلتر مشارکتی کاربرمحور (User-Based Collaborative Filtering)** پیاده‌سازی و ارزیابی شد و خطای پیش‌بینی امتیاز در نقطه بهینه ($k=7$) به **`RMSE = 0.9969`** رسید (**۱۶.۰٪ بهبود** نسبت به مدل پایه میانگین آیتم با `RMSE = 1.1874`). همچنین در ارزیابی رتبه‌بندی، مقدار پوشش **`Recall@3 = 0.603`** و دقت **`Precision@3 = 0.333`** به ثبت رسید.

در گام ششم، وظیفه نقش طراح عبور از محدودیت‌های **پیشنهاد خام (Raw Ranking)** است. تکیه صرف به بالاترین امتیازهای پیش‌بینی‌شده دو چالش ساختاری در تجربه کاربری ایجاد می‌کند:
1. **حباب فیلتر (Filter Bubble) و همگنی بیش‌ازحد:** تکرار مداوم آثار هم‌ژانر که باعث خستگی کاربر و کاهش شانس کشف آثار جدید (Serendipity) می‌شود.
2. **عدم توازن میان‌حوزه‌ای (Cross-Domain Imbalance):** احتمال غلبه یک رسانه (فقط فیلم یا فقط کتاب) بر کل لیست $Top\text{-}K$ و از بین رفتن ماهیت چندحوزه‌ای سامانه.

برای حل این دو چالش، در سند فنی [`DESIGN.md`](DESIGN.md) یک **لایه رتبه‌بندی مجدد تنوع‌محور (MMR Re-ranking Layer)** در کنار خط لوله یکپارچه ۴ لایه طراحی و مستندسازی شده است.

---

## ۲. خلاصه تصمیمات کلیدی معماری و منطق طراحی

در این گام، تصمیمات زیر برای ارتقای کیفیت کل لیست پیشنهادهای نهایی (`List-level Quality`) اتخاذ شده است:

- **استفاده از الگوریتم حریصانه MMR (Maximal Marginal Relevance):**  
  انتخاب گام‌به‌گام آثار به گونه‌ای که بیشترین تعادل میان **پاداش ارتباط** ($\lambda \cdot \widehat{\text{Rel}}(u, i)$) و **جریمه تکرار** ($(1 - \lambda) \cdot \max_{j \in S} \text{Sim}(i, j)$) برقرار شود.
- **انتخاب ضریب تعادل پیشنهادی $\lambda = 0.7$:**  
  اختصاص ۷۰٪ وزن به علاقه مستقیم کاربر (خروجی فیلتر مشارکتی) و ۳۰٪ وزن به عدم‌تشابه محتوایی باعث می‌شود دقت اصلی سامانه حفظ شود و هم‌زمان تنوع موضوعی در لیست افزایش یابد.
- **نرمال‌سازی Min-Max امتیازها:**  
  نگاشت امتیازهای پیش‌بینی‌شده (بازه $[1, 5]$) به بازه $[0, 1]$ تا با شباهت کسینوسی هم‌مقیاس شوند و هیچ‌یک از دو جمله فرمول بر دیگری غلبه عددی غیرواقعی نداشته باشد.
- **قانون شکستن تساوی رسانه‌ای (Cross-Domain Tie-breaking):**  
  در صورت برابر شدن مقدار `MMR` برای دو اثر، اولویت با رسانه‌ای است که تا آن لحظه تعداد کمتری در لیست نهایی کاربر داشته است تا تعادل فیلم و کتاب حفظ شود.
- **مدیریت شروع سرد (Cold Start):**  
  ارجاع کاربران جدید به لیست آثار محبوب متوازن فیلم و کتاب و استفاده از بردارهای متنی `TF-IDF` برای وارد کردن آثار تازه به مجموعه کاندیداها.
- **کنترل پیچیدگی محاسباتی:**  
  اجرای `MMR` تنها روی $M=10$ کاندیدای برتر خروجی لایه تولید کاندیدا تا هزینه محاسباتی در سطح بهینه $O(K \cdot M)$ باقی بماند.

---

## ۳. جدول مقایسه معماری گام پنجم در برابر معماری بهبودیافته گام ششم

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">ویژگی معماری</th>
      <th style="text-align: right;">نسخه گام پنجم (CF خام)</th>
      <th style="text-align: right;">معماری گام ششم (CF + MMR)</th>
      <th style="text-align: right;">دلیل و مزیت تغییر</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>مبنای رتبه‌بندی نهایی</b></td>
      <td style="text-align: right;">صرفاً بیشترین امتیاز پیش‌بینی‌شده</td>
      <td style="text-align: right;">ترکیب وزنی امتیاز پیش‌بینی و عدم‌تشابه محتوایی</td>
      <td style="text-align: right;">افزایش تنوع و کشف آثار جدید بدون افت محسوس دقت</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>ریسک حباب فیلتر</b></td>
      <td style="text-align: right;">بالا (تکرار ژانر یا رسانه مشابه)</td>
      <td style="text-align: right;">کاهش‌یافته با جریمه تشابه</td>
      <td style="text-align: right;">جلوگیری از خستگی کاربر از پیشنهادهای تکراری</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>توازن فیلم و کتاب</b></td>
      <td style="text-align: right;">بدون کنترل روی ترکیب رسانه</td>
      <td style="text-align: right;">قانون شکستن تساوی رسانه‌ای (Tie-breaking)</td>
      <td style="text-align: right;">حفظ هویت چندحوزه‌ای (Cross-Domain) سامانه</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>مدیریت شروع سرد</b></td>
      <td style="text-align: right;">برگشت به میانگین آیتم یا خوشه</td>
      <td style="text-align: right;">یکپارچه‌سازی با بردارهای محتوایی TF-IDF</td>
      <td style="text-align: right;">ارائه پیشنهادهای مرتبط حتی برای آثار تازه</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>معیارهای ارزیابی</b></td>
      <td style="text-align: right;">RMSE, MAE, Precision@3, Recall@3</td>
      <td style="text-align: right;">افزودن Intra-List Diversity و Cross-Domain Ratio</td>
      <td style="text-align: right;">سنجش هم‌زمان دقت، تنوع و پوشش دو رسانه</td>
    </tr>
  </tbody>
</table>

---

## ۴. پروتکل ارزیابی و نحوه راستی‌آزمایی

برای اثبات اثربخشی طراحی جدید در مقایسه با گام پنجم، دو حالت **CF خام ($\lambda = 1.0$)** و **CF + MMR ($\lambda = 0.7$)** باید تحت معیارهای سه‌گانه زیر ارزیابی شوند:

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">معیار ارزیابی</th>
      <th style="text-align: right;">مفهوم سنجش</th>
      <th style="text-align: right;">هدف مطلوب پس از اعمال MMR</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>Precision@K و Recall@K</b></td>
      <td style="text-align: right;">انطباق آثار پیشنهادی با علاقه‌مندی واقعی کاربر</td>
      <td style="text-align: right;">افت کمتر از ۵٪ نسبت به حالت خام</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>Intra-List Diversity (ILD)</b></td>
      <td style="text-align: right;">میانگین عدم‌تشابه محتوایی میان جفت‌های لیست نهایی</td>
      <td style="text-align: right;">افزایش محسوس تنوع در لیست پیشنهادی</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>Cross-Domain Ratio (CDR)</b></td>
      <td style="text-align: right;">نسبت حضور هم‌زمان فیلم و کتاب در لیست نهایی</td>
      <td style="text-align: right;">بزرگ‌تر از صفر (جلوگیری از تک‌رسانه‌ای شدن)</td>
    </tr>
  </tbody>
</table>

---

## ۵. جدول تحویل‌دهی‌های نقش طراح به سایر اعضای تیم

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">گیرنده در تیم پروژه</th>
      <th style="text-align: right;">بسته تحویلی از بخش طراحی</th>
      <th style="text-align: right;">محل مستندسازی</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>بخش پیاده‌سازی (Coder)</b></td>
      <td style="text-align: right;">شبه‌کد ماژولار <code>MMR_Rerank</code>، تابع نرمال‌سازی <code>Normalize_Scores</code> و قانون شکستن تساوی رسانه‌ای</td>
      <td style="text-align: right;">بخش ۶ از فایل <code>DESIGN.md</code></td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>بخش داده و ارزیابی (Data & Evaluation)</b></td>
      <td style="text-align: right;">پروتکل مقایسه <code>λ = 1.0</code> در برابر <code>λ = 0.7</code> بر اساس معیارهای <code>Precision@K</code>، <code>Recall@K</code>، <code>ILD</code> و <code>CDR</code></td>
      <td style="text-align: right;">بخش‌های ۳ و ۴ از فایل <code>DESIGN.md</code></td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>نماینده و مستندساز پروژه</b></td>
      <td style="text-align: right;">دیاگرام جریان داده ۴ لایه، مثال عددی عملکرد MMR، مدیریت ریسک‌ها و ماتریس مقایسه گام ۵ و گام ۶</td>
      <td style="text-align: right;">فایل‌های <code>DESIGN.md</code> و <code>README.md</code></td>
    </tr>
  </tbody>
</table>

---

## ۶. ساختار فایل‌های پوشه `Step-6`

```text
Step-6/
├── DESIGN.md     # سند کامل معماری، فرمولاسیون ریاضی، مثال عددی، مدیریت ریسک‌ها و شبه‌کد ماژولار MMR
└── README.md     # گزارش خلاصه نقش طراح، مقایسه با گام پنجم و ماتریس تحویل‌دهی‌های تیم
```

</div>

