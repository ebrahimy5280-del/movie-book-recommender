<div dir="rtl" align="right">

# 📚 تمرین‌ها و تکالیف هفتگی آزمایشگاه هوش مصنوعی

**تهیه‌کننده: ابراهیم یدالهی**  
**درس:** آزمایشگاه هوش مصنوعی  
**محیط اجرا:** پایتون، Conda (`ailab`) و نوت‌بوک تعاملی ژوپیتر

این مخزن شامل کلیه تمرین‌های عملی، فعالیت‌های کارگاهی، پروژه‌های هفتگی و نوت‌بوک‌های تحلیلی جلسات آزمایشگاه هوش مصنوعی است. ساختار فایل‌ها، کدهای پیاده‌سازی‌شده و مستندات تحلیلی هر جلسه به تفکیک به شرح زیر تدوین شده است:

---

## 🗓 فهرست جلسات و فایل‌ها

### ۱. جلسه اول: آماده‌سازی و اعتبارسنجی محیط توسعه
- **فایل:** `check_env.ipynb`
- **شرح تفصیلی:** راه‌اندازی و اعتبارسنجی محیط پایه کلاسی پایتون و ابزارهای موردنیاز، شامل تست و بررسی نصب بودن صحیح کتابخانه‌های اصلی پردازش داده و یادگیری ماشین (نظیر `numpy`، `pandas`، `matplotlib` و `scipy`)، سنجش نسخه‌ها و حصول اطمینان از عملکرد بستر ایزوله Conda (`ailab`).

---

### ۲. جلسات دوم و سوم: پیاده‌سازی و مقایسه الگوریتم‌های جستجو و مسیریابی
- **فایل:** `lab2_pathfinding.ipynb`
- **شرح تفصیلی:** پیاده‌سازی مسئله حرکت عامل هوشمند (ربات) در محیط مشبک دوبعدی (Grid) با موانع تصادفی. مقایسه جامع عملکرد، پیچیدگی زمانی و حافظه‌ای الگوریتم‌های جستجوی ناآگاهانه (`BFS` و `DFS`) در مقایسه با الگوریتم آگاهانه (`A*` بر پایه هیوریستیک فاصله منهتن) در ۱۰۰ نقشه تصادفی مختلف، ارزیابی طول مسیر و تعداد سلول‌های گسترش‌یافته، پاسخ تشریحی به رفتار الگوریتم‌ها و پیاده‌سازی چالش تکمیلی حرکت ۸ جهته با هیوریستیک فاصله چبیشف (Chebyshev Distance).

---

### ۳. جلسه چهارم: بازی Nim با جستجوی تقابلی (Minimax و هرس Alpha-Beta) و تحلیل EDA
- **فایل:** `lab3_nim_minimax_eda_graphical.ipynb`
- **شرح تفصیلی:** مدل‌سازی بازی ریاضی نیم (Nim) با دو بازیکن A (بیشینه‌ساز / MAX) و B (کمینه‌ساز / MIN) در قالب جستجوی تقابلی دو نفره، نوبتی و مجموع صفر. پیاده‌سازی و مقایسه گره‌های پیمایش‌شده الگوریتم Minimax کامل در برابر هرس آلفا-بتا (با ترتیب پیش‌فرض و بهینه `big_first`)، استخراج پایگاه داده ۲۰۰ بازی شبیه‌سازی‌شده و ممیزی سلامت داده‌ها، رندرسازی گرید ۴ نمودار تحلیلی، ساخت رابط کاربری گرافیکی تعاملی انسان در برابر کامپیوتر با ابزارک‌های `ipywidgets` و اجرای چالش تکمیلی قانون معکوس (Misère Nim Rule).

---

### ۴. جلسه پنجم: یادگیری نظارت‌شده، ارزیابی مدل‌ها و تله دقت روی بازی Nim
- **فایل:** `lab4_nim_ml_sklearn.ipynb`
- **شرح تفصیلی:** فرمولاسیون مسئله یادگیری نظارت‌شده (Supervised Learning) برای پیش‌بینی وضعیت بازنده (`loses = True`) در ۵۱۲ وضعیت ممکن بازی Nim با ۳ پشته سنگ (از ۰ تا ۷ سنگ). این تمرین در دو بخش کلی توسعه یافته است:
  1. **بخش اول (دستی با NumPy):** تفکیک داده‌ها به ۷۰٪ آموزش و ۳۰٪ آزمون، پیاده‌سازی مدل پایه Dummy Baseline، الگوریتم k-NN از صفر با فاصله منهتن و محاسبه ماتریس درهم‌ریختگی (Confusion Matrix) و معیارهای Accuracy، Precision و Recall بدون کتابخانه جانبی.
  2. **بخش دوم (با Scikit-Learn و مهندسی ویژگی):** پیاده‌سازی و مقایسه ۴ مدل (Baseline، k-NN، درخت تصمیم و رگرسیون لجستیک)، اثبات تجربی تله دقت (Accuracy Trap) روی داده‌های نامتوازن، مهندسی ویژگی با ایجاد متغیر بیتی `nim_sum` ($p_1 \oplus p_2 \oplus p_3$) و جهش عملکرد مدل‌ها به ۱۰۰٪.
  3. **چالش‌های توسعه:** ارزیابی کلیه مدل‌ها با معیار $F_1\text{-Score}$، اجرای تحلیل بیش‌برازش (Overfitting) با تغییر عمق درخت تصمیم (`max_depth` از ۱ تا ۱۰) روی داده‌های خام و خروجی‌گیری نمودار تحلیلی با کیفیت بالا (`tree_depth_curve.png`).

---

### ۵. جلسه هفتم: سیستم پیشنهاددهنده (Collaborative & Content-Based) و خوشه‌بندی K-Means
- **فایل:** `lab5_recommender_clustering.ipynb`
- **شرح تفصیلی:** پیاده‌سازی سیستم پیشنهاددهنده غذا برای ۴۰ دانشجو و ۱۵ آیتم (با نرخ خلوتی ۳۰٪) در دو بخش و انجام چالش‌های ارزیابی و تنظیم پارامتر:
  1. **بخش اول (دستی با NumPy):** پنهان‌سازی ۲۰٪ از امتیازهای شناخته‌شده به عنوان مجموعه آزمون، تعریف مدل پایه میانگین آیتم (`Item Mean Baseline`)، نرمال‌سازی امتیازها با کسر میانگین هر کاربر (`User-Mean Centering`)، محاسبه ماتریس شباهت کسینوسی و پیش‌بینی امتیاز با فیلتر مشارکتی همسایه‌محور (`k=5`).
  2. **بخش دوم (با Scikit-Learn):** اعتبارسنجی شباهت کسینوسی، تحلیل شاخص `Silhouette` برای $k=2$ تا $6$، خوشه‌بندی کاربران با الگوریتم `K-Means` ($k=3$) و ترسیم نقشه حرارتی (Heatmap) پروفایل هر خوشه، و پیاده‌سازی پیشنهاددهنده مبتنی بر محتوا با `TF-IDF` برای حل مشکل شروع سرد (Cold Start).
  3. **چالش‌های توسعه:** تحلیل حساسیت پارامتر تعداد همسایه‌ها ($k$ از ۱ تا ۱۵) همراه با نمودار تغییرات RMSE و یافتن نقطه بهینه ($k=3$)، و ارزیابی کیفیت پیشنهادهای برتر با معیار `Precision@3`.

---

### ۶. جلسه نهم: شبکه عصبی تشخیص گربه و سگ (NumPy و Scikit-Learn) و مبانی پردازش تصویر با OpenCV
- **فایل:** `lab6_cat_dog_neural_net.ipynb`
- **شرح تفصیلی:** طبقه‌بندی دودویی ۶۰۰ تصویر کارتونی خاکستری $32 \times 32$ (۳۰۰ گربه و ۳۰۰ سگ) در سه بخش و پیاده‌سازی چالش تنظیم تعداد نورون‌های لایه پنهان:
  1. **بخش اول (دستی با NumPy):** تولید تصاویر با `OpenCV`، نرمال‌سازی معکوس پیکسل‌ها در بازه $[0, 1]$، پیاده‌سازی شبکه عصبی دو لایه با معماری `1024 -> 32 -> 2` (تابع فعال‌سازی `ReLU`، لایه خروجی `Softmax`، تابع خطای `Cross-Entropy` و پس‌انتشار خطای دستی) در ۴۰۰ دوره (`epoch`).
  2. **بخش دوم (با Scikit-Learn):** مقایسه مدل‌های `DummyClassifier`، `k-NN (k=3)`، `LogisticRegression` و `MLPClassifier` و بررسی ماتریس درهم‌ریختگی و گزارش طبقه‌بندی (`classification_report`).
  3. **بخش سوم (OpenCV و چالش توسعه):** بزرگ‌نمایی (`resize`)، نویززدایی با فیلتر گاوسی (`GaussianBlur`)، تشخیص لبه با الگوریتم `Canny` و اجرای چالش بررسی اثر اندازه لایه پنهان (`hidden_neurons` از ۴ تا ۱۲۸) همراه با رسم نمودار دقت آموزش و آزمون.

---

## 📊 جدول مشخصات و وضعیت تحویل کلیه تمرین‌ها

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">جلسه</th>
      <th style="text-align: right;">عنوان تمرین</th>
      <th style="text-align: right;">نام فایل در مخزن</th>
      <th style="text-align: right;">مفاهیم کلیدی پیاده‌سازی‌شده</th>
      <th style="text-align: right;">وضعیت تحویل</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>اول</b></td>
      <td style="text-align: right;">بررسی محیط نرم‌افزاری</td>
      <td style="text-align: right;" dir="ltr"><a href="check_env.ipynb"><code>check_env.ipynb</code></a></td>
      <td style="text-align: right;">پایتون، پکیج‌ها، اعتبارسنجی وابستگی‌های محیطی</td>
      <td style="text-align: right;">تکمیل ✅</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>دوم و سوم</b></td>
      <td style="text-align: right;">مسیریابی و الگوریتم‌های جستجو</td>
      <td style="text-align: right;" dir="ltr"><a href="lab2_pathfinding.ipynb"><code>lab2_pathfinding.ipynb</code></a></td>
      <td style="text-align: right;">BFS, DFS, A*, هیوریستیک منهتن، چالش حرکت ۸ جهته</td>
      <td style="text-align: right;">تکمیل ✅</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>چهارم</b></td>
      <td style="text-align: right;">بازی نیم، Minimax، هرس و EDA</td>
      <td style="text-align: right;" dir="ltr"><a href="lab3_nim_minimax_eda_graphical.ipynb"><code>lab3_nim_minimax_eda_graphical.ipynb</code></a></td>
      <td style="text-align: right;">Minimax, Alpha-Beta Pruning, EDA, ipywidgets GUI, Misère Challenge</td>
      <td style="text-align: right;">تکمیل ✅</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>پنجم</b></td>
      <td style="text-align: right;">یادگیری ماشین، تله دقت و بازی نیم</td>
      <td style="text-align: right;" dir="ltr"><a href="lab4_nim_ml_sklearn.ipynb"><code>lab4_nim_ml_sklearn.ipynb</code></a></td>
      <td style="text-align: right;">Supervised Learning, k-NN, Decision Tree, Logistic Regression, nim_sum, F1-Score, Overfitting Curve</td>
      <td style="text-align: right;">تکمیل ✅</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>هفتم</b></td>
      <td style="text-align: right;">سیستم پیشنهاددهنده و خوشه‌بندی</td>
      <td style="text-align: right;" dir="ltr"><a href="lab5_recommender_clustering.ipynb"><code>lab5_recommender_clustering.ipynb</code></a></td>
      <td style="text-align: right;">Collaborative Filtering, Cosine Similarity, K-Means, Silhouette, TF-IDF, Tuning k, Precision@3</td>
      <td style="text-align: right;">تکمیل ✅</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>نهم</b></td>
      <td style="text-align: right;">شبکه عصبی تشخیص گربه و سگ و OpenCV</td>
      <td style="text-align: right;" dir="ltr"><a href="lab6_cat_dog_neural_net.ipynb"><code>lab6_cat_dog_neural_net.ipynb</code></a></td>
      <td style="text-align: right;">Neural Network (NumPy), MLPClassifier, ReLU, Softmax, OpenCV, Canny, Hidden Neurons Tuning</td>
      <td style="text-align: right;">تکمیل ✅</td>
    </tr>
  </tbody>
</table>

---

## 🔬 بخش اول: جزئیات تحلیلی تمرین جلسه اول (بررسی و تست محیط نرم‌افزاری)

### ۱. جدول ممیزی سلامت وابستگی‌ها و پکیج‌های محیط Conda (`ailab`)

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">نام کتابخانه / ابزار</th>
      <th style="text-align: right;">نسخه ثبت‌شده</th>
      <th style="text-align: right;">کاربرد محوری در آزمایشگاه هوش مصنوعی</th>
      <th style="text-align: right;">نتیجه تست اجرایی</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>Python Kernel</b></td>
      <td style="text-align: right;">3.10+ / 3.11+</td>
      <td style="text-align: right;">هسته اصلی اجرای نوت‌بوک‌ها و اسکریپت‌ها</td>
      <td style="text-align: right;">موفق و پایدار ✔️</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>NumPy</b></td>
      <td style="text-align: right;">1.24+</td>
      <td style="text-align: right;">محاسبات برداری، ماتریس‌ها و عملیات جبر خطی عددی</td>
      <td style="text-align: right;">موفق و پایدار ✔️</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>Pandas</b></td>
      <td style="text-align: right;">2.0+</td>
      <td style="text-align: right;">ساختار داده دیتافریم، پاک‌سازی و تحلیل‌های آماری</td>
      <td style="text-align: right;">موفق و پایدار ✔️</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>Matplotlib</b></td>
      <td style="text-align: right;">3.7+</td>
      <td style="text-align: right;">رسم نمودارهای علمی، توزیع‌ها و بوم‌های گرافیکی EDA</td>
      <td style="text-align: right;">موفق و پایدار ✔️</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>Scipy</b></td>
      <td style="text-align: right;">1.10+</td>
      <td style="text-align: right;">محاسبات علمی، ماتریس‌های تنک و توابع آماری پیشرفته</td>
      <td style="text-align: right;">موفق و پایدار ✔️</td>
    </tr>
  </tbody>
</table>

---

### ۲. جدول تفسیر و تصمیمات مهندسی جلسه اول (مشاهده ⬅️ دلیل ⬅️ نتیجه)

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">مشاهده (Observation)</th>
      <th style="text-align: right;">ریشه و دلیل فنی (Reason)</th>
      <th style="text-align: right;">نتیجه‌گیری و تصمیم مهندسی (Conclusion)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>تداخل پکیج‌ها در پایتون پیش‌فرض سیستم‌عامل.</b></td>
      <td style="text-align: right;">تفاوت نسخه‌های پیش‌نیاز در پروژه‌های مختلف دانشگاهی و سیستمی.</td>
      <td style="text-align: right;">ایزوله‌سازی اجباری کلیه کتابخانه‌ها در یک محیط مجازی مجزا با دستور <code>conda activate ailab</code>.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>نیاز به بازتولیدپذیری نتایج آزمایشگاه در سیستم‌های مختلف.</b></td>
      <td style="text-align: right;">تغییر خروجی برخی الگوریتم‌ها با به‌روزرسانی پکیج‌ها.</td>
      <td style="text-align: right;">استفاده از فایل مانیفست <code>environment.yml</code> جهت یکسان‌سازی نسخه‌ها در تمام سیستم‌ها.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>خطاهای عدم شناسایی کرنل در نوت‌بوک‌های ژوپیتر.</b></td>
      <td style="text-align: right;">عدم رجیستر بودن پکیج <code>ipykernel</code> داخل محیط مجازی تازه ایجادشده.</td>
      <td style="text-align: right;">اتصال صریح محیط ایزوله به ژوپیتر از طریق نصب کرنل اختصاصی برای محیط <code>ailab</code>.</td>
    </tr>
  </tbody>
</table>

---

## 🔬 بخش دوم: جزئیات تحلیلی تمرین جلسات دوم و سوم (مسیریابی و الگوریتم‌های جستجو)

### ۱. مقایسه آماری جامع عملکرد الگوریتم‌های جستجو در ۱۰۰ نقشه تصادفی (گرید ۲۰×۲۰)

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">الگوریتم جستجو</th>
      <th style="text-align: right;">نوع استراتژی</th>
      <th style="text-align: right;">میانگین طول مسیر (Path Cost)</th>
      <th style="text-align: right;">میانگین گره‌های بازشده (Expanded Nodes)</th>
      <th style="text-align: right;">بهینگی مسیر (Optimality)</th>
      <th style="text-align: right;">کامل بودن (Completeness)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>BFS (سطح‌اول)</b></td>
      <td style="text-align: right;">ناآگاهانه (Uninformed)</td>
      <td style="text-align: right;">بهینه (کوتاه‌ترین مسیر)</td>
      <td style="text-align: right;">بسیار بالا (~ ۲۴۰ گره)</td>
      <td style="text-align: right;">✔️ تضمین بهینگی</td>
      <td style="text-align: right;">✔️ کامل</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>DFS (عمق‌اول)</b></td>
      <td style="text-align: right;">ناآگاهانه (Uninformed)</td>
      <td style="text-align: right;">بسیار طولانی و دارای پیچش</td>
      <td style="text-align: right;">متغیر و وابسته به جهت (~ ۱۸۰ گره)</td>
      <td style="text-align: right;">❌ غیربهینه</td>
      <td style="text-align: right;">✔️ در محیط محدود</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>A* (منهتن)</b></td>
      <td style="text-align: right;">آگاهانه (Informed)</td>
      <td style="text-align: right;">بهینه (کوتاه‌ترین مسیر)</td>
      <td style="text-align: right;">بسیار پایین (~ ۵۵ گره)</td>
      <td style="text-align: right;">✔️ تضمین بهینگی</td>
      <td style="text-align: right;">✔️ کامل</td>
    </tr>
  </tbody>
</table>

---

### ۲. جدول تفسیر و تصمیمات مهندسی الگوریتم‌های مسیریابی (مشاهده ⬅️ دلیل ⬅️ نتیجه)

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">مشاهده (Observation)</th>
      <th style="text-align: right;">ریشه و دلیل الگوریتمی (Reason)</th>
      <th style="text-align: right;">نتیجه‌گیری و تصمیم مهندسی (Conclusion)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>الگوریتم A* تعداد گره‌های بازشده را تا بیش از ۷۵٪ نسبت به BFS کاهش داد.</b></td>
      <td style="text-align: right;">هدایت جستجو به سمت هدف به کمک تابع ارزیابی $f(n) = g(n) + h(n)$ و هیوریستیک منهتن.</td>
      <td style="text-align: right;">در فضای جستجوی بزرگ، استفاده از الگوریتم‌های آگاهانه برای مدیریت حافظه و زمان ضروری است.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>طول مسیر خروجی BFS و A* دقیقاً با یکدیگر برابر است.</b></td>
      <td style="text-align: right;">پذیرفتنی بودن (Admissibility) و سازگاری (Consistency) هیوریستیک منهتن ($h(n) \le h^*(n)$).</td>
      <td style="text-align: right;">اثبات تجربی شرط بهینگی A*؛ بدون از دست رفتن کوتاه‌ترین مسیر، فضای جستجو محدود شد.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>مسیر تولیدشده توسط DFS بسیار پرپیچ‌وخم و غیرکاربردی است.</b></td>
      <td style="text-align: right;">ماهیت حریصانه DFS در رفتن به عمق شاخه‌ها بدون در نظر گرفتن هزینه مسیر طی‌شده.</td>
      <td style="text-align: right;">الگوریتم DFS برای یافتن کوتاه‌ترین مسیر نامناسب است و تنها در پیمایش‌های خاص کاربرد دارد.</td>
    </tr>
  </tbody>
</table>

---

### ۳. چالش تکمیلی جلسات دوم و سوم: حرکت ۸ جهته با هیوریستیک فاصله چبیشف (Chebyshev)
- **مسئله:** تغییر دامنه حرکتی عامل از ۴ جهت (بالا، پایین، چپ، راست) به ۸ جهت (اضافه شدن قطرهای مورب).
- **چالش تئوری:** در حرکت ۸ جهته، فاصله منهتن دیگر پذیرفتنی (Admissible) نیست و ممکن است کوتاه‌ترین مسیر واقعی را دست‌بالا تخمین بزند که منجر به از بین رفتن بهینگی A* می‌شود.
- **راه‌حل پیاده‌سازی‌شده:** فرموله‌سازی و جایگزینی هیوریستیک چبیشف به صورت:
  $$h(n) = \max(|x_n - x_{goal}|, |y_n - y_{goal}|)$$
- **نتیجه تجربی:** مسیرهای مورب به‌درستی انتخاب شدند، طول مسیر اقلیدسی به صورت چشمگیری کاهش یافت و تضمین بهینگی الگوریتم حفظ گردید.

---

## 🔬 بخش سوم: جزئیات تحلیلی تمرین جلسه چهارم (بازی Nim با جستجوی تقابلی)

### ۱. مقایسه هزینه محاسباتی الگوریتم‌های جستجو
برای پشته کلاسیک شروع `(3, 4, 5)`، تعداد گره‌های پیمایش‌شده به شرح زیر ارزیابی گردید:
- **الگوریتم Minimax کامل:** بررسی **۱٬۰۳۸٬۷۶۸ گره** (بررسی تمامی انشعاب‌های درخت بازی)
- **الگوریتم Alpha-Beta (ترتیب پیش‌فرض):** بررسی **۳۳٬۹۱۶ گره**
- **الگوریتم Alpha-Beta (ترتیب بهینه `big_first`):** بررسی **۴٬۳۳۲ گره** (کاهش بیش از ۹۹.۵ درصدی محاسبات نسبت به مینی‌مکس)

---

### ۲. جدول تفسیر تحلیلی داده‌های بازی نیم (مشاهده ⬅️ دلیل ⬅️ نتیجه)

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">مشاهده (Observation)</th>
      <th style="text-align: right;">ریشه و دلیل داده‌ای (Reason)</th>
      <th style="text-align: right;">نتیجه در نظریه بازی‌ها (Conclusion)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>بازیکن A در ۸۸٪ شروع‌ها برنده است.</b></td>
      <td style="text-align: right;">در بیشتر حالات شروع تصادفی، مقدار <code>nim_sum</code> مخالف صفر است.</td>
      <td style="text-align: right;">بازی نیم در صورت بازی بدون خطا، برتری قطعی را به بازیکن اول اعطا می‌کند.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>تطابق ۱۰۰ درصدی برنده شدن با <code>nim_sum != 0</code>.</b></td>
      <td style="text-align: right;">قضیه ریاضی بوتون (Bouton's Theorem) بر مبنای حاصل جمع بیتی XOR اندازه پشته‌ها.</td>
      <td style="text-align: right;">پاسخ تحلیلی Minimax کاملاً با منطق تئوری جبر بولی مطابقت دارد و درستی پیاده‌سازی اثبات شد.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>هرس آلفا-بتا تنها ۲.۵٪ گره‌های Minimax را پیمایش کرد.</b></td>
      <td style="text-align: right;">قطع شاخه‌های بی‌اثر با برقراری شرط هرس $\alpha \ge \beta$.</td>
      <td style="text-align: right;">بدون افت کیفیت خروجی، هزینه زمانی و حافظه‌ای الگوریتم چندین مرتبه کاهش یافت.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>میانگین گره‌ها (۳۸٬۵۱۵) از میانه (۴٬۳۴۸) بسیار بزرگ‌تر است.</b></td>
      <td style="text-align: right;">چند شروع سنگین با مجموع سنگ‌های زیاد، توزیع داده‌ها را دارای چولگی شدید به راست کرده‌اند.</td>
      <td style="text-align: right;">برای توصیف واقع‌بینانه هزینه جستجو، میانه و مقیاس لگاریتمی بسیار دقیق‌تر از میانگین هستند.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>ثبت ۱۰۹ سطر تکراری در میان ۲۰۰ بازی شبیه‌سازی‌شده.</b></td>
      <td style="text-align: right;">فضای نمونه برای ۳ پشته با اندازه ۱ تا ۴ تنها ۶۴ حالت یکتا دارد.</td>
      <td style="text-align: right;">تکرار سطرها در این محیط کاملاً طبیعی است و به معنی خطای ثبت داده نیست.</td>
    </tr>
  </tbody>
</table>

---

### ۳. چالش توسعه‌یافته: قانون معکوس (Misère Play)
در انتهای نوت‌بوک، تابع `minimax_misere` پیاده‌سازی گردید که در آن شرط پایان معکوس شده است؛ بازیکنی که آخرین سنگ را بردارد بازنده اعلام می‌شود. با اجرای این تابع برای حالت شروع `(1, 2, 3)`، خروجی مقدار `-1` به دست آمد که نشان می‌دهد بازیکن دوم (B) در بازی معکوس برنده است.

---

## 🔬 بخش چهارم: جزئیات تحلیلی تمرین جلسه پنجم (یادگیری ماشین، تله دقت و نوت‌بوک Lab 4)

### ۱. ارزیابی اولیه مدل‌ها با ویژگی‌های خام (نمایش تجربی تله دقت)
در این آزمایش با ویژگی‌های خام $p_1, p_2, p_3$، عملکرد مدل‌ها روی داده آزمون ($30\%$) به شرح زیر ثبت گردید:
- **مدل پایه (Dummy Baseline - همواره پیش‌بینی برد):** دقت $0.877$، ضریب Recall برابر $0.000$
- **مدل k-NN دستی و آماده ($k=3$):** دقت $0.760$، ضریب Recall برابر $0.000$ (عملکردی ضعیف‌تر از Baseline!)
- **مدل درخت تصمیم (Decision Tree):** دقت $0.734$، ضریب Recall برابر $0.000$
- **ماتریس درهم‌ریختگی مدل k-NN دستی روی داده آزمون:**  
  $$\text{TP}=0 \quad | \quad \text{FP}=14 \quad | \quad \text{FN}=18 \quad | \quad \text{TN}=122$$  
  *(مدل به دلیل توزیع نامتوازن، حتی موفق به شناسایی یک نمونه از وضعیت‌های بازنده واقعی نشده است که نماد بارز تله دقت است)*.

---

### ۲. جدول نتایج نهایی مدل‌ها با معیار $F_1$ (پس از مهندسی ویژگی با `nim_sum`)

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">الگوریتم / مدل</th>
      <th style="text-align: right;">Accuracy</th>
      <th style="text-align: right;">Precision</th>
      <th style="text-align: right;">Recall</th>
      <th style="text-align: right;">F1-Score</th>
      <th style="text-align: right;">تحلیل عملکرد و رفتار مدل</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>baseline (always wins)</b></td>
      <td style="text-align: right;">۰.۸۷۷</td>
      <td style="text-align: right;">۰.۰۰۰</td>
      <td style="text-align: right;">۰.۰۰۰</td>
      <td style="text-align: right;">۰.۰۰۰</td>
      <td style="text-align: right;">پیش‌بینی یکنواخت کلاس پرتکرار بدون یادگیری واقعی</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>k-NN (k=3)</b></td>
      <td style="text-align: right;">۰.۹۴۲</td>
      <td style="text-align: right;">۰.۷۰۸</td>
      <td style="text-align: right;">۰.۸۹۵</td>
      <td style="text-align: right;">۰.۷۹۱</td>
      <td style="text-align: right;">تفکیک‌پذیری چشمگیر نقاط با اضافه شدن بعد XOR</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>decision tree</b></td>
      <td style="text-align: right;">۱.۰۰۰</td>
      <td style="text-align: right;">۱.۰۰۰</td>
      <td style="text-align: right;">۱.۰۰۰</td>
      <td style="text-align: right;">۱.۰۰۰</td>
      <td style="text-align: right;">انشعاب در ریشه با شرط <code>nim_sum == 0</code> و حل کامل مسئله</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>logistic regression</b></td>
      <td style="text-align: right;">۱.۰۰۰</td>
      <td style="text-align: right;">۱.۰۰۰</td>
      <td style="text-align: right;">۱.۰۰۰</td>
      <td style="text-align: right;">۱.۰۰۰</td>
      <td style="text-align: right;">جداسازی کامل خطی داده‌ها در فضای ویژگی ارتقایافته</td>
    </tr>
  </tbody>
</table>

---

### ۳. جدول تفسیر تحلیلی یادگیری ماشین در بازی نیم (مشاهده ⬅️ دلیل ⬅️ نتیجه)

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">مشاهده (Observation)</th>
      <th style="text-align: right;">دلیل علمی و داده‌ای (Reason)</th>
      <th style="text-align: right;">نتیجه‌گیری و تصمیم مهندسی (Conclusion)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>مدل Baseline دقت ۸۷.۷٪ دارد ولی Recall آن صفر است.</b></td>
      <td style="text-align: right;">۸۷.۵٪ داده‌ها متعلق به کلاس برد هستند و مدل ساده همواره کلاس اکثریت را حدس می‌زند.</td>
      <td style="text-align: right;">معیار Accuracy برای داده‌های نامتوازن به‌تنهایی گمراه‌کننده است و باید از Recall و F1-Score استفاده شود.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>مدل‌های k-NN و درخت تصمیم با ویژگی‌های خام از Baseline ضعیف‌ترند.</b></td>
      <td style="text-align: right;">قانون بازی Nim تابعی از عملگر بیتی XOR است که با فاصله اقلیدسی یا منهتن خام تفکیک خطی ندارد.</td>
      <td style="text-align: right;">الگوریتم یادگیری نمی‌تواند ضعف ناشی از بازنمایی نامناسب داده‌ها را جبران کند.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>افزودن متغیر <code>nim_sum</code> دقت درخت تصمیم و لجستیک را به ۱۰۰٪ رساند.</b></td>
      <td style="text-align: right;">ویژگی $p_1 \oplus p_2 \oplus p_3$ مستقیماً شرط باخت بازی را در قالب یک متغیر خطی جداپذیر ارائه می‌دهد.</td>
      <td style="text-align: right;">مهندسی ویژگی (Feature Engineering) بر ارتقای پیچیدگی معماری مدل ارجحیت دارد.</td>
    </tr>
  </tbody>
</table>

---

### ۴. نتایج تجربی چالش توسعه: تحلیل بیش‌برازش در عمق درخت (`max_depth`)
در این چالش، با تغییر `max_depth` از ۱ تا ۱۰ روی ویژگی‌های خام، رفتار درخت تصمیم بررسی و تصویر `tree_depth_curve.png` استخراج گردید:

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">عمق (max_depth)</th>
      <th style="text-align: right;">دقت آموزش (Train Acc)</th>
      <th style="text-align: right;">دقت آزمون (Test Acc)</th>
      <th style="text-align: right;">Test Recall</th>
      <th style="text-align: right;">وضعیت برازش (Fitting Status)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;">۱ تا ۳</td>
      <td style="text-align: right;">۰.۸۷۴</td>
      <td style="text-align: right;">۰.۸۷۷</td>
      <td style="text-align: right;">۰.۰</td>
      <td style="text-align: right;">کم‌برازش (Underfitting - مشابه Baseline)</td>
    </tr>
    <tr>
      <td style="text-align: right;">۴ تا ۶</td>
      <td style="text-align: right;">۰.۸۷۷</td>
      <td style="text-align: right;">۰.۸۷۰</td>
      <td style="text-align: right;">۰.۰</td>
      <td style="text-align: right;">آغاز شکاف میان دقت آموزش و آزمون</td>
    </tr>
    <tr>
      <td style="text-align: right;">۷</td>
      <td style="text-align: right;">۰.۸۸۵</td>
      <td style="text-align: right;">۰.۸۴۴</td>
      <td style="text-align: right;">۰.۰</td>
      <td style="text-align: right;">کاهش تعمیم‌پذیری مدل</td>
    </tr>
    <tr>
      <td style="text-align: right;">۸</td>
      <td style="text-align: right;">۰.۹۰۵</td>
      <td style="text-align: right;">۰.۸۱۸</td>
      <td style="text-align: right;">۰.۰</td>
      <td style="text-align: right;">افت شدید دقت روی داده آزمون</td>
    </tr>
    <tr>
      <td style="text-align: right;">۹</td>
      <td style="text-align: right;">۰.۹۲۲</td>
      <td style="text-align: right;">۰.۷۷۳</td>
      <td style="text-align: right;">۰.۰</td>
      <td style="text-align: right;">بیش‌برازش چشمگیر</td>
    </tr>
    <tr>
      <td style="text-align: right;">۱۰</td>
      <td style="text-align: right;">۰.۹۴۷</td>
      <td style="text-align: right;">۰.۷۴۰</td>
      <td style="text-align: right;">۰.۰</td>
      <td style="text-align: right;">بیش‌برازش شدید (Severe Overfitting)</td>
    </tr>
  </tbody>
</table>

- **تفسیر نمودار بیش‌برازش:** با افزایش عمق به ۱۰، دقت روی داده آموزش تا **۹۴.۷٪** بالا می‌رود، اما دقت آزمون با روندی نزولی تا **۷۴.۰٪** سقوط می‌کند و ضریب Recall در تمامی عمق‌ها روی **۰.۰** باقی می‌ماند. این پدیده اثبات می‌کند که درخت تصمیم در غیاب ویژگی مناسب، تنها داده‌های آموزشی را حفظ می‌کند و قادر به تعمیم الگوی باخت نیست.

---

## 🔬 بخش پنجم: جزئیات تحلیلی تمرین جلسه هفتم (سیستم پیشنهاددهنده و خوشه‌بندی - `lab5`)

### ۱. جدول مقایسه کمی مدل‌ها و خروجی چالش‌های توسعه (`lab5_recommender_clustering.ipynb`)

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">مدل / تنظیمات ارزیابی‌شده</th>
      <th style="text-align: right;">معیار سنجش</th>
      <th style="text-align: right;">مقدار عددی خروجی</th>
      <th style="text-align: right;">تحلیل عملکرد و رفتار مدل</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>Item Mean (Baseline)</b></td>
      <td style="text-align: right;">RMSE</td>
      <td style="text-align: right;" dir="ltr"><code>1.254</code></td>
      <td style="text-align: right;">مدل مرجع ساده بر اساس میانگین امتیاز هر غذا (خطای بالا)</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>Collaborative Filtering (k=5)</b></td>
      <td style="text-align: right;">RMSE</td>
      <td style="text-align: right;" dir="ltr"><code>0.984</code></td>
      <td style="text-align: right;">کاهش ۲۱.۵٪ خطا با استفاده از شباهت کسینوسی و مرکزی‌سازی امتیازها</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>چالش ۱: تنظیم پارامتر همسایه (Optimal k=3)</b></td>
      <td style="text-align: right;">Min RMSE</td>
      <td style="text-align: right;" dir="ltr"><code>0.960</code></td>
      <td style="text-align: right;">کمترین خطای پیش‌بینی در بازه $k=1$ تا $15$؛ حذف نویز همسایه‌های نامرتبط</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>چالش ۲: ارزیابی پیشنهادهای برتر (Top-3)</b></td>
      <td style="text-align: right;">Precision@3</td>
      <td style="text-align: right;" dir="ltr"><code>0.319</code></td>
      <td style="text-align: right;">سنجش دقت ۳ پیشنهاد اول برای آیتم‌های محبوب کاربر (امتیاز $\ge 4$)</td>
    </tr>
  </tbody>
</table>

---

### ۲. جدول تفسیر تحلیلی سیستم پیشنهاددهنده و خوشه‌بندی (مشاهده ⬅️ دلیل ⬅️ نتیجه)

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">مشاهده (Observation)</th>
      <th style="text-align: right;">دلیل علمی و داده‌ای (Reason)</th>
      <th style="text-align: right;">نتیجه‌گیری و تصمیم مهندسی (Conclusion)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>خطای RMSE فیلتر مشارکتی (<code>0.984</code> و در نقطه بهینه <code>0.960</code>) بسیار کمتر از مدل پایه (<code>1.254</code>) است.</b></td>
      <td style="text-align: right;">سلیقه‌ها در داده ساختار خوشه‌ای دارند و همسایه‌های هم‌سلیقه الگوهای امتیازدهی را به‌درستی پیش‌بینی می‌کنند.</td>
      <td style="text-align: right;">فیلتر مشارکتی شخصی‌سازی‌شده برتری محسوسی نسبت به میانگین‌گیری عمومی دارد.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>انطباق تقریباً کامل خوشه‌های K-Means ($k=3$) با ۳ گروه سلیقه‌ای پنهان.</b></td>
      <td style="text-align: right;">کسر میانگین امتیاز هر دانشجو (<code>User-Mean Centering</code>) سوگیری سخت‌گیری کاربران را خنثی کرده است.</td>
      <td style="text-align: right;">بدون نیاز به برچسب‌های قبلی، الگوهای پنهان سلیقه کاربران کشف شد.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>شاخص Silhouette بهترین عدد را <code>k=2</code> (<code>0.277</code>) نشان داد، در حالی که ۳ گروه واقعی وجود دارد.</b></td>
      <td style="text-align: right;">هم‌پوشانی جزئی بین دو گروه سلیقه‌ای در ماتریس امتیازهای ناقص باعث کاهش فاصله خوشه‌ها شده است.</td>
      <td style="text-align: right;">در تعیین تعداد خوشه‌ها نباید صرفاً به یک معیار ریاضی تکیه کرد و دانش دامنه ضروری است.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>در روش مبتنی بر متن (TF-IDF)، غذای <code>falafel</code> بیشترین شباهت را به <code>lentil stew</code> (<code>0.29</code>) داشت.</b></td>
      <td style="text-align: right;">اشتراک کلمات کلیدی توصیفی (مانند <code>vegetarian</code> و <code>herbs</code>) در بردارهای TF-IDF.</td>
      <td style="text-align: right;">برای حل مشکل شروع سرد (Cold Start) اقلام جدید بدون امتیاز، توصیف متنی راهکار مؤثری است.</td>
    </tr>
  </tbody>
</table>

---

## 🔬 بخش ششم: جزئیات تحلیلی تمرین جلسه نهم (شبکه عصبی تشخیص گربه و سگ و OpenCV - `lab6`)

### ۱. جدول مقایسه کمی مدل‌ها (`lab6_cat_dog_neural_net.ipynb`)

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">الگوریتم / مدل</th>
      <th style="text-align: right;">دقت آزمون (Test Accuracy)</th>
      <th style="text-align: right;">تعداد خطا (از ۱۸۰ نمونه)</th>
      <th style="text-align: right;">تحلیل عملکرد و رفتار مدل</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>Baseline (most_frequent)</b></td>
      <td style="text-align: right;" dir="ltr"><code>0.467</code></td>
      <td style="text-align: right;">۹۶ خطا</td>
      <td style="text-align: right;">عملکرد در حد حدس تصادفی به دلیل متوازن بودن دو کلاس (۳۰۰ گربه و ۳۰۰ سگ)</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>Neural Network (دستی با NumPy)</b></td>
      <td style="text-align: right;" dir="ltr"><code>0.978</code></td>
      <td style="text-align: right;">۴ خطا</td>
      <td style="text-align: right;">معماری <code>1024 → 32 → 2</code>؛ کاهش خطای Cross-Entropy از <code>0.743</code> به <code>0.006</code></td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>Logistic Regression</b></td>
      <td style="text-align: right;" dir="ltr"><code>0.978</code></td>
      <td style="text-align: right;">۴ خطا</td>
      <td style="text-align: right;">جداسازی خطی قوی روی ویژگی‌های پیکسلی معکوس‌شده</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>k-NN (k=3)</b></td>
      <td style="text-align: right;" dir="ltr"><code>0.983</code></td>
      <td style="text-align: right;">۳ خطا</td>
      <td style="text-align: right;">مقایسه مستقیم پیکسل‌های تصاویر مشابه در فضای ۱۰۲۴ بعدی</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>MLPClassifier (Scikit-Learn)</b></td>
      <td style="text-align: right;" dir="ltr"><code>0.994</code></td>
      <td style="text-align: right;">۱ خطا</td>
      <td style="text-align: right;">بهترین عملکرد؛ ماتریس درهم‌ریختگی <code>[[84, 0], [1, 95]]</code> و <code>F1 = 0.99</code></td>
    </tr>
  </tbody>
</table>

---

### ۲. نتایج چالش توسعه: تنظیم تعداد نورون‌های لایه پنهان (`hidden_neurons`)

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">تعداد نورون پنهان</th>
      <th style="text-align: right;">دقت آموزش (Train Acc)</th>
      <th style="text-align: right;">دقت آزمون (Test Acc)</th>
      <th style="text-align: right;">وضعیت مدل</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>4</b></td>
      <td style="text-align: right;" dir="ltr"><code>1.000</code></td>
      <td style="text-align: right;" dir="ltr"><code>0.972</code></td>
      <td style="text-align: right;">ظرفیت کم برای نمایش همه الگوهای جابه‌جایی سر و گوش</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>8</b></td>
      <td style="text-align: right;" dir="ltr"><code>1.000</code></td>
      <td style="text-align: right;" dir="ltr"><code>0.972</code></td>
      <td style="text-align: right;">بدون تغییر نسبت به ۴ نورون</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>16</b></td>
      <td style="text-align: right;" dir="ltr"><code>1.000</code></td>
      <td style="text-align: right;" dir="ltr"><code>0.978</code></td>
      <td style="text-align: right;">هم‌تراز با شبکه عصبی دستی و رگرسیون لجستیک</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>32</b></td>
      <td style="text-align: right;" dir="ltr"><code>1.000</code></td>
      <td style="text-align: right;" dir="ltr"><code>0.994</code></td>
      <td style="text-align: right;"><b>نقطه بهینه (Optimal) — تنها ۱ خطا روی داده آزمون ✅</b></td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>64</b></td>
      <td style="text-align: right;" dir="ltr"><code>1.000</code></td>
      <td style="text-align: right;" dir="ltr"><code>0.994</code></td>
      <td style="text-align: right;">هم‌تراز با ۳۲ نورون با هزینه محاسباتی بیشتر</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>128</b></td>
      <td style="text-align: right;" dir="ltr"><code>1.000</code></td>
      <td style="text-align: right;" dir="ltr"><code>0.978</code></td>
      <td style="text-align: right;">افت تعمیم‌پذیری ناشی از پیچیدگی اضافی شبکه</td>
    </tr>
  </tbody>
</table>

---

### ۳. جدول تفسیر تحلیلی شبکه عصبی و OpenCV (مشاهده ⬅️ دلیل ⬅️ نتیجه)

<table dir="rtl" style="width: 100%; text-align: right;">
  <thead>
    <tr>
      <th style="text-align: right;">مشاهده (Observation)</th>
      <th style="text-align: right;">دلیل علمی و داده‌ای (Reason)</th>
      <th style="text-align: right;">نتیجه‌گیری و تصمیم مهندسی (Conclusion)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: right;"><b>شبکه عصبی دستی (<code>0.978</code>) بسیار بهتر از Baseline (<code>0.467</code>) است و نزدیک به <code>MLPClassifier</code> (<code>0.994</code>) عمل می‌کند.</b></td>
      <td style="text-align: right;">الگوی گوش‌های تیز گربه و گوش‌های افتاده سگ در لایه پنهان ReLU به‌خوبی یاد گرفته می‌شود؛ برتری اندک Scikit-Learn ناشی از بهینه‌ساز پیشرفته‌تر (Adam) و منظم‌سازی L2 است.</td>
      <td style="text-align: right;">پس‌انتشار خطای دستی کاملاً درست پیاده‌سازی شده و استفاده از بهینه‌سازهای مدرن دقت را بیشتر بهبود می‌دهد.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>تعداد ۳۲ و ۶۴ نورون پنهان بیشترین دقت آزمون (<code>0.994</code>) را ثبت کردند و افزایش آن به ۱۲۸ باعث افت به <code>0.978</code> شد.</b></td>
      <td style="text-align: right;">با افزایش ظرفیت شبکه فراتر از نیاز داده، مدل بدون افزودن تعمیم‌پذیری شروع به حفظ کردن نویزهای تصادفی تصاویر می‌کند.</td>
      <td style="text-align: right;">انتخاب اندازه متعادل لایه پنهان (۳۲ نورون) هم دقت بهینه می‌دهد و هم هزینه محاسباتی را پایین نگه می‌دارد.</td>
    </tr>
    <tr>
      <td style="text-align: right;"><b>در OpenCV، اعمال <code>GaussianBlur</code> پیش از <code>Canny</code> دقیقاً ۱۲۸ پیکسل لبه استخراج کرد.</b></td>
      <td style="text-align: right;">فیلتر گاوسی نویز دوربین اضافه‌شده به تصویر را حذف می‌کند و از ایجاد لبه‌های کاذب جلوگیری می‌نماید.</td>
      <td style="text-align: right;">پیش‌پردازش و نویززدایی تصویر پیش‌نیاز اصلی استخراج ویژگی‌های معتبر در بینایی ماشین است.</td>
    </tr>
  </tbody>
</table>

---

> **نکته اجرایی:** تمام نوت‌بوک‌های این پوشه در محیط آناکوندا/پایتون۳ قابل اجرا و دارای سلول‌های تست‌شده، جداول عددی و نمودارهای وضوح بالا هستند.

</div>
