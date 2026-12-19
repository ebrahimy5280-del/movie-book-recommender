<div dir="rtl" align="right">

# 📐 سند جامع طراحی معماری گام ششم: رتبه‌بندی مجدد تنوع‌محور (MMR) و یکپارچه‌سازی سامانه

- **نام پروژه:** سامانه هوشمند و چندحوزه‌ای پیشنهاددهنده فیلم و کتاب (Cross-Domain Recommender System)
- **تهیه‌کننده:** ابراهیم یدالهی
- **نقش در تیم:** طراح سیستم و معمار مدل (System & Model Designer)
- **درس:** آزمایشگاه هوش مصنوعی
- **فاز پروژه:** گام ششم (Step-6 — Optimization, Re-ranking & End-to-End Integration)

---

## ۱. چکیده اجرایی و تعریف مسئله طراحی

در گام پنجم (`Step-5`)، هسته اصلی پیش‌بینی امتیاز بر پایه الگوریتم **فیلتر مشارکتی کاربرمحور (User-Based Collaborative Filtering)** پیاده‌سازی و ارزیابی شد. نتایج کمی گام پنجم به شرح زیر به ثبت رسید:
- خطای مدل پایه میانگین آیتم (`Item Mean Baseline`): **`RMSE = 1.1874`** و **`MAE = 1.0040`**
- خطای فیلتر مشارکتی در حالت پایه ($k=5$): **`RMSE = 1.0124`** و **`MAE = 0.8154`** (**۱۴.۷٪ بهبود**)
- خطای فیلتر مشارکتی در نقطه بهینه ($k=7$): **`RMSE = 0.9969`** (**۱۶.۰٪ بهبود**)
- پوشش رتبه‌بندی ۳ پیشنهاد برتر: **`Recall@3 = 0.603`** و **`Precision@3 = 0.333`**

با وجود بهبود محسوس دقت پیش‌بینی امتیاز در گام پنجم، تکیه صرف به بیشینه‌سازی امتیاز پیش‌بینی‌شده ($\hat{r}_{u,i}$) دو چالش ساختاری در تجربه کاربری سیستم‌های پیشنهاددهنده ایجاد می‌کند:
1. **حباب فیلتر (Filter Bubble) و همگنی بیش‌ازحد:** اگر کاربری به چند فیلم در یک ژانر خاص (مثلاً علمی‌تخیلی) امتیاز ۵ داده باشد، تمامی $K$ پیشنهاد اول ممکن است تنها از همان ژانر تکراری انتخاب شوند و شانس کشف آثار جدید (Serendipity) از بین برود.
2. **عدم توازن میان‌حوزه‌ای (Cross-Domain Imbalance):** در یک سامانه دوحوزه‌ای فیلم و کتاب، رتبه‌بندی خام ممکن است به دلیل تراکم یا میانگین بالاتر امتیاز در یک رسانه، لیست نهایی کاربر را به شکل ۱۰۰٪ تک‌رسانه‌ای (فقط فیلم یا فقط کتاب) نمایش دهد.

**هدف محوری معماری در گام ششم:** طراحی یک لایه **رتبه‌بندی مجدد (Re-ranking Layer)** مبتنی بر الگوریتم **Maximal Marginal Relevance (MMR)** و یکپارچه‌سازی آن با ماژول‌های گام‌های قبلی، به‌گونه‌ای که بدون افت محسوس در دقت پیش‌بینی، **تنوع درون‌لیستی (Intra-List Diversity)** و **پوشش متوازن فیلم و کتاب** در خروجی نهایی تضمین شود.

---

## ۲. معماری کلان و خط لوله یکپارچه سامانه (End-to-End Pipeline)

معماری نهایی سامانه در ۴ لایه ماژولار طراحی شده است تا ارتباط بین تیم داده، مدل‌سازی و ارزیابی به‌صورت شفاف و قابل نگهداری باشد:

```text
[1. لایه داده و پیش‌پردازش]
    ├── media_ratings.csv (ماتریس تعاملات ۴۰ کاربر × ۱۵ اثر)
    └── items.csv (متادیتا، ژانر و توضیحات متنی فیلم‌ها و کتاب‌ها)
            │
            ▼
[2. لایه تولید کاندیدا (Candidate Generation)]
    ├── کاربران دارای سابقه تعامل  ──► فیلتر مشارکتی کاربرمحور (k=7 با User-Mean Centering)
    ├── کاربران و آثار جدید (Cold Start) ──► پیشنهاد مبتنی بر محتوا (TF-IDF + Cosine Similarity)
    └── گروه مرجع و پشتیبانی ──► میانگین خوشه (K-Means Cluster Mean)
            │  (خروجی: ۱۰ کاندیدای برتر C به همراه امتیازهای پیش‌بینی‌شده نرمال‌شده)
            ▼
[3. لایه رتبه‌بندی مجدد تنوع‌محور (MMR Re-ranking Layer)]
    ├── محاسبه ماتریس شباهت محتوایی Sim(i, j) از بردارهای TF-IDF
    └── اجرای الگوریتم حریصانه MMR با ضریب تعادل λ = 0.7
            │  (خروجی: لیست نهایی Top-K شامل ترکیب متوازن فیلم و کتاب)
            ▼
[4. لایه ارزیابی و پایش کیفیت (Evaluation & Monitoring)]
    ├── سنجش دقت: Precision@K, Recall@K
    ├── سنجش تنوع: Intra-List Diversity (ILD)
    └── سنجش پوشش میان‌حوزه‌ای: Cross-Domain Ratio (CDR)
```

---

## ۳. فرمولاسیون ریاضی الگوریتم رتبه‌بندی مجدد (MMR)

برای انتخاب لیست نهایی $S$ به طول $K$ (مثلاً $K=3$ یا $K=5$) از مجموعه کاندیداهای اولیه $C$ (مثلاً $M=10$ آیتم برتر پیشنهادی فیلتر مشارکتی)، در هر گام آیتمی به لیست اضافه می‌شود که بیشترین مقدار **حداکثر مرتبط بودن حاشیه‌ای (Maximal Marginal Relevance)** را داشته باشد:

$$\text{MMR}(i) = \arg\max_{i \in C \setminus S} \left[ \lambda \cdot \widehat{\text{Rel}}(u, i) - (1 - \lambda) \cdot \max_{j \in S} \text{Sim}(i, j) \right]$$

### تشریح متغیرها و نرمال‌سازی
1. **امتیاز ارتباط نرمال‌شده $\widehat{\text{Rel}}(u, i)$:**
   برای هم‌مقیاس شدن با مقدار شباهت کسینوسی (که در بازه $[0, 1]$ قرار دارد)، امتیاز پیش‌بینی‌شده کاربر $u$ برای اثر $i$ با روش Min-Max در بازه $[0, 1]$ نگاشت می‌شود:
   $$\widehat{\text{Rel}}(u, i) = \frac{\hat{r}_{u, i} - \min_{m \in C} \hat{r}_{u, m}}{\max_{m \in C} \hat{r}_{u, m} - \min_{m \in C} \hat{r}_{u, m}}$$

2. **ماتریس شباهت محتوایی $\text{Sim}(i, j)$:**
   شباهت میان دو اثر $i$ و $j$ بر اساس ضرب داخلی نرمال‌شده (کسینوسی) بردارهای `TF-IDF` حاصل از ژانر و توضیحات متنی آن‌ها محاسبه می‌شود:
   $$\text{Sim}(i, j) = \frac{\mathbf{v}_i \cdot \mathbf{v}_j}{\Vert{}\mathbf{v}_i\Vert{}_2 \cdot \Vert{}\mathbf{v}_j\Vert{}_2}$$

3. **ضریب تعادل دقت و تنوع ($\lambda$):**
   این ابرپارامتر میزان اهمیت «علاقه مستقیم کاربر» در برابر «جلوگیری از تکرار» را کنترل می‌کند.

### تحلیل حساسیت و انتخاب مقدار پیشنهادی $\lambda$

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">مقدار پارامتر λ</th>
      <th style="text-align: right;">رفتار الگوریتم</th>
      <th style="text-align: right;">تأثیر بر دقت (Precision)</th>
      <th style="text-align: right;">تأثیر بر تنوع (ILD)</th>
      <th style="text-align: right;">کاربرد و تصمیم معماری</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;" dir="ltr"><code>λ = 1.0</code></td>
      <td style="text-align: right;">کاملاً دقت‌محور (معادل CF خام)</td>
      <td style="text-align: right;">بیشینه دقت</td>
      <td style="text-align: right;">کمینه تنوع (ریسک بالای حباب فیلتر)</td>
      <td style="text-align: right;">مبنای مقایسه (Baseline) در آزمایش‌ها</td>
    </tr>
    <tr>
      <td style="text-align: right;" dir="ltr"><code>λ = 0.7</code></td>
      <td style="text-align: right;">ترکیب ۷۰٪ دقت و ۳۰٪ تنوع</td>
      <td style="text-align: right;">بسیار بالا (افت بسیار جزئی)</td>
      <td style="text-align: right;">بالا و متوازن</td>
      <td style="text-align: right;"><b>مقدار پیش‌فرض و پیشنهادی سامانه ✅</b></td>
    </tr>
    <tr>
      <td style="text-align: right;" dir="ltr"><code>λ = 0.5</code></td>
      <td style="text-align: right;">وزن برابر دقت و تنوع</td>
      <td style="text-align: right;">متوسط</td>
      <td style="text-align: right;">بسیار بالا</td>
      <td style="text-align: right;">مناسب برای حالت اکتشافی (Explore Mode)</td>
    </tr>
    <tr>
      <td style="text-align: right;" dir="ltr"><code>λ = 0.0</code></td>
      <td style="text-align: right;">کاملاً تنوع‌محور</td>
      <td style="text-align: right;">بسیار پایین (پیشنهاد نامرتبط)</td>
      <td style="text-align: right;">بیشینه تنوع</td>
      <td style="text-align: right;">غیرکاربردی در محیط واقعی</td>
    </tr>
  </tbody>
</table>

---

## ۴. پروتکل ارزیابی گام ششم (معیارهای سه‌گانه)

برای راستی‌آزمایی عملکرد معماری جدید توسط بخش «داده و ارزیابی»، خروجی دو حالت **CF خام ($\lambda = 1.0$)** و **CF + MMR ($\lambda = 0.7$)** باید تحت معیارهای زیر با هم مقایسه شوند:

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">نام معیار</th>
      <th style="text-align: right;">فرمول محاسباتی</th>
      <th style="text-align: right;">مفهوم و هدف سنجش</th>
      <th style="text-align: right;">حد مطلوب در گام ششم</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>Precision@K و Recall@K</b></td>
      <td style="text-align: right;" dir="ltr"><code>|TopK ∩ Rel| / K</code></td>
      <td style="text-align: right;">حفظ کیفیت و میزان انطباق آثار پیشنهادی با علاقه واقعی کاربر</td>
      <td style="text-align: right;">افت کمتر از ۵٪ نسبت به حالت خام</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>Intra-List Diversity (ILD)</b></td>
      <td style="text-align: right;" dir="ltr"><code>mean(1 - Sim(i, j))</code></td>
      <td style="text-align: right;">میانگین عدم‌تشابه محتوایی میان تمامی جفت‌های لیست نهایی</td>
      <td style="text-align: right;">افزایش محسوس تنوع نسبت به حالت خام</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>Cross-Domain Ratio (CDR)</b></td>
      <td style="text-align: right;" dir="ltr"><code>min(N_m, N_b) / K</code></td>
      <td style="text-align: right;">سنجش حضور هم‌زمان فیلم و کتاب در لیست نهایی کاربر</td>
      <td style="text-align: right;">مقدار بزرگ‌تر از صفر (حذف تک‌رسانه‌ای شدن)</td>
    </tr>
  </tbody>
</table>

---

## ۵. مدیریت ریسک‌ها و حالات حدی (Edge Cases & Cold Start)

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">سناریو / ریسک</th>
      <th style="text-align: right;">علت وقوع در سامانه</th>
      <th style="text-align: right;">راهکار طراحی‌شده در معماری گام ششم</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>کاربر جدید (Cold-Start User)</b></td>
      <td style="text-align: right;">نبود هیچ امتیاز ثبت‌شده برای محاسبه شباهت کسینوسی</td>
      <td style="text-align: right;">ارجاع خودکار به لیست محبوب‌ترین آثار متوازن (Popular Movies + Books)</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>اثر جدید (Cold-Start Item)</b></td>
      <td style="text-align: right;">اضافه‌شدن فیلم یا کتاب تازه بدون امتیازدهی کاربران</td>
      <td style="text-align: right;">استفاده از بردار <code>TF-IDF</code> توضیحات اثر و ادغام در مجموعه کاندیداهای کاربر</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>تساوی امتیاز در لیست کاندیدا</b></td>
      <td style="text-align: right;">برابر شدن مقدار MMR برای دو اثر در یک گام انتخاب</td>
      <td style="text-align: right;">اولویت‌دهی به اثری که رسانه آن کمتر در لیست <code>selected</code> حضور دارد</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>هزینه محاسباتی (Complexity)</b></td>
      <td style="text-align: right;">اجرای حلقه‌های تو در تو روی کاتالوگ‌های بزرگ</td>
      <td style="text-align: right;">اعمال <code>MMR</code> تنها روی <code>M=10</code> کاندیدای برتر با پیچیدگی <code>O(K · M)</code></td>
    </tr>
  </tbody>
</table>

---

## ۶. شبه‌کد ماژولار الگوریتم (جهت تحویل به بخش پیاده‌سازی)

```text
Function Normalize_Scores(rel_scores):
    min_val = min(rel_scores.values())
    max_val = max(rel_scores.values())
    If max_val == min_val:
        Return {item: 1.0 for item in rel_scores}
    Return {item: (score - min_val) / (max_val - min_val) for item, score in rel_scores.items()}

Function MMR_Rerank(candidates, rel_scores, sim_matrix, item_types, K=3, lam=0.7):
    norm_rel = Normalize_Scores(rel_scores)
    selected = []
    remaining = copy(candidates)

    While len(selected) < K and remaining is not empty:
        best_item = None
        best_score = -infinity

        For item in remaining:
            relevance = norm_rel[item]
            If selected is empty:
                max_sim = 0.0
            Else:
                max_sim = max(sim_matrix[item][s] for s in selected)

            mmr_score = lam * relevance - (1.0 - lam) * max_sim

            # Tie-breaking rule: prefer underrepresented media type
            If (mmr_score > best_score) or (
                mmr_score == best_score and count_type(selected, item_types[item]) < count_type(selected, item_types[best_item])
            ):
                best_score = mmr_score
                best_item = item

        selected.append(best_item)
        remaining.remove(best_item)

    Return selected
```

---

## ۷. جمع‌بندی و تحویل‌دهی‌های نقش طراح در گام ششم

- **تحویل به بخش پیاده‌سازی (Coder):** شبه‌کد ماژول `MMR_Rerank` و قانون شکستن تساوی رسانه‌ای (Tie-breaking Rule).
- **تحویل به بخش داده و ارزیابی (Data & Evaluation):** پروتکل مقایسه $\lambda = 1.0$ در برابر $\lambda = 0.7$ بر اساس معیارهای `Precision@K`، `Recall@K`، `ILD` و `CDR`.
- **تحویل به نماینده و مستندساز:** خلاصه تصمیمات معماری و نقشه یکپارچه‌سازی سامانه نهایی.

</div>
