## تفاوت <span dir="ltr">D&amp;C</span> و <span dir="ltr">DP</span> — تفاوت اصلی

هر دو پارادایم مسئله را به زیرمسئله‌های کوچک‌تر می‌شکنند و از بازگشت/رابطه بازگشتی استفاده می‌کنند. مرز تمایز این است که آن زیرمسئله‌ها **مستقل** هستند یا **هم‌پوشان**.

> **<span dir="ltr">Divide and Conquer</span>:** تقسیم به زیرمسئله‌های **مجزا** → حل هرکدام یک‌بار → ترکیب.
>
> **<span dir="ltr">Dynamic Programming</span>:** تقسیم به زیرمسئله‌های **هم‌پوشان** → حل هرکدام یک‌بار و **ذخیره** → استفاده مجدد.



## ۱. ویژگی تعیین‌کننده: هم‌پوشانی زیرمسئله‌ها

| | <span dir="ltr">Divide and Conquer</span> | <span dir="ltr">Dynamic Programming</span> |
| :--- | :--- | :--- |
| زیرمسئله‌ها | **مستقل** — هیچ زیرمسئله‌ای دوبار ظاهر نمی‌شود | **هم‌پوشان** — یک زیرمسئله مکرراً لازم می‌شود |
| درخت بازگشت | درختی با **گره‌های تکراری نداشته** | درختی با **گره‌های تکراری زیاد** |
| راه‌حل | چیزی لازم نیست؛ هر گره طبیعتاً یک‌بار حل می‌شود | **<span dir="ltr">Memoization / tabulation</span>** درخت را به یک <span dir="ltr">DAG</span> فرو می‌کاهد |
| شرط اضافی | <span dir="ltr">Optimal substructure</span> | <span dir="ltr">Optimal substructure</span> **+** زیرمسئله‌های هم‌پوشان |

اگر زیرمسئله‌ها هم‌پوشان باشند و نتایج را ذخیره نکنید، انفجار نمایی رخ می‌دهد. <span dir="ltr">DP</span> دقیقاً راه‌حل همین مشکل است.



## ۲. مثال کلاسیک: فیبوناچی

**بازگشت ساده‌لوحانه (سبک <span dir="ltr">D&amp;C</span>، بدون ذخیره‌سازی):**

```text
fib(n) = fib(n-1) + fib(n-2)
```

درخت فراخوانی به دو شاخه تقسیم می‌شود و `fib(n-2)` در هر شاخه دوباره محاسبه می‌شود. تعداد فراخوانی‌ها مانند \(O(2^n)\) رشد می‌کند — درخت **گره‌های تکراری نمایی** دارد.

**<span dir="ltr">DP</span> (ذخیره نتایج):**

- <span dir="ltr">Top-down</span> (<span dir="ltr">memoization</span>): قبل از بازگشت، کش را بررسی کن.
- <span dir="ltr">Bottom-up</span> (<span dir="ltr">tabulation</span>): `fib[0]=0, fib[1]=1, fib[i]=fib[i-1]+fib[i-2]`.

هر مقدار **یک‌بار** محاسبه می‌شود → زمان \(O(n)\)، فضا \(O(n)\) (یا \(O(1)\)).

رابطه بازگشتی یکسان است. تنها تفاوت این است که <span dir="ltr">DP</span> **به یاد می‌آورد**.



## ۳. معنی «تقسیم» در هرکدام

- **<span dir="ltr">D&amp;C</span>** **ورودی** را به برش‌های مجزا تقسیم می‌کند: نیمه چپ/راست، اندیس‌های زوج/فرد، ارقام کم/زیاد. زیرمسئله‌ها عملا تکه‌هایی از داده اصلی هستند.
- **<span dir="ltr">DP</span>** زیرمسئله‌ها را با **حالت** تعریف می‌کند، مثلاً \((i, w)\) = «اولین \(i\) آیتم، ظرفیت \(w\)»، یا \((i, j)\) = «پیشوندهای دو رشته». این حالت‌ها **تکه‌های مجزای ورودی نیستند** — به‌طور دلخواه هم‌پوشانی دارند.



## ۴. گام ترکیب

- **<span dir="ltr">D&amp;C:</span>:** معمولاً یک فاز **ادغام/ترکیب** صریح وجود دارد که کار واقعی انجام می‌دهد: ادغام دو نیمه مرتب، جمع‌کردن نتایج ربع‌ها، بررسی نوارِ عبوری از خط تقسیم.
- **<span dir="ltr">DP</span>:** «ترکیب» درون **رابطه بازگشتی** نهفته است: گرفتن <span dir="ltr">min/max/sum</span> روی انتخاب‌ها. اغلب فاز ادغام جداگانه‌ای وجود ندارد — خانه جدول *خودش* پاسخ ترکیب‌شده است.



## ۵. جهت و پیاده‌سازی

| | <span dir="ltr">Divide and Conquer:</span> | <span dir="ltr">Dynamic Programming</span> |
| :--- | :--- | :--- |
| جهت طبیعی | بازگشت **<span dir="ltr">Top-down</span>** | **<span dir="ltr">Top-down</span>** (با <span dir="ltr">memoization</span>) **یا** **<span dir="ltr">Bottom-up</span>** (با <span dir="ltr">tabulation</span>) |
| ساختار داده اضافی | ندارد (فقط <span dir="ltr">call stack</span>) | کش/جدول (آرایه، <span dir="ltr">hash map</span>، ماتریس) |
| ترتیب وابستگی | زیرمسئله‌ها مستقل‌اند → هر ترتیبی | حالت‌ها به حالت‌های قبلی وابسته‌اند → ترتیب مهم است (<span dir="ltr">bottom-up</span> باید آن را رعایت کند) |
| موازی‌سازی | آسان — زیرمسئله‌های مستقل روی هسته‌های مختلف | سخت‌تر — حالت‌ها به هم وابسته‌اند |



## ۶. تحلیل پیچیدگی

- **<span dir="ltr">D&amp;C</span>:** رابطه بازگشتی به شکل

\[
T(n) = a\,T(n/b) + f(n)
\]

که با **<span dir="ltr">Master Theorem</span>** حل می‌شود. نتیجه معمول: \(O(n \log n)\).

- **<span dir="ltr">DP</span>:** پیچیدگی =

\[
(\text{تعداد حالت‌ها}) \times (\text{کار هر حالت})
\]

مثلاً <span dir="ltr">0/1 Knapsack</span>: \(O(nW)\) حالت × کار \(O(1)\) = \(O(nW)\). <span dir="ltr">LCS</span>: \(O(mn)\). <span dir="ltr">Floyd–Warshall</span>: \(O(V^3)\).



## ۷. حافظه

- **<span dir="ltr">D&amp;C</span>:** عمق پشته معمولاً \(O(\log n)\) (مثل <span dir="ltr">merge sort</span>) به‌علاوه آرایه‌های موقت. همه پاسخ‌های زیرمسئله‌ها ذخیره نمی‌شوند.
- **<span dir="ltr">DP</span>:** جدولی به اندازه تعداد حالت‌ها ذخیره می‌شود. اغلب قابل بهینه‌سازی است (آرایه‌های غلتان، مثلاً فیبوناچی با فضای \(O(1)\)، کوله‌پشتی با \(O(W)\) به‌جای \(O(nW)\)).



## ۸. چه زمانی از کدام استفاده کنیم

**از <span dir="ltr">Divide and Conquer</span> استفاده کن وقتی:**

- مسئله طبیعتاً به بخش‌های **مستقل** تقسیم می‌شود.
- بازگشت <span dir="ltr">brute-force</span> همان زیرمسئله را **دوباره محاسبه نمی‌کند**.
- نیاز به موازی‌سازی آسان.
- مثال‌ها: مرتب‌سازی، <span dir="ltr">FFT</span>، <span dir="ltr">Karatsuba</span>، <span dir="ltr">Strassen</span>، نزدیک‌ترین جفت، بیشینه زیرآرایه.

**از <span dir="ltr">Dynamic Programming</span> استفاده کن وقتی:**

- بازگشت <span dir="ltr">brute-force</span> **همان حالت‌ها را بارها بازمحاسبه می‌کند**.
- مسئله **<span dir="ltr">optimal substructure</span>** دارد (پاسخ بهینه از پاسخ‌های بهینه زیرمسئله‌ها ساخته می‌شود) **و** زیرمسئله‌های هم‌پوشان دارد.
- می‌توان فضای حالت متناهی و یک رابطه بازگشتی تعریف کرد.
- مثال‌ها: فیبوناچی، کوله‌پشتی، <span dir="ltr">LCS</span>، <span dir="ltr">edit distance</span>، <span dir="ltr">matrix chain</span>، <span dir="ltr">Floyd–Warshall</span>، <span dir="ltr">Bellman–Ford</span>.



## ۹. جدول خلاصه

| معیار | <span dir="ltr">Divide and Conquer</span> | <span dir="ltr">Dynamic Programming</span> |
| :--- | :--- | :--- |
| زیرمسئله‌ها | مجزا، مستقل | هم‌پوشان |
| درخت بازگشت | گره تکراری ندارد | گره‌های تکراری زیاد |
| ذخیره‌سازی | لازم نیست | کش/جدول لازم است |
| رویکرد | بازگشت <span dir="ltr">Top-down</span> | <span dir="ltr">Top-down</span> با <span dir="ltr">memo</span> یا <span dir="ltr">Bottom-up</span> با <span dir="ltr">tabulation</span> |
| ترکیب | فاز ادغام صریح | نهفته در رابطه بازگشتی |
| زمان معمول | \(O(n \log n)\) با <span dir="ltr">Master Theorem</span> | \(O(\text{states} \times \text{transitions})\) |
| موازی‌سازی | آسان | محدود به وابستگی‌ها |
| مثال‌های کلاسیک | <span dir="ltr">Merge Sort</span>، <span dir="ltr">Quick Sort</span>، <span dir="ltr">FFT</span>، <span dir="ltr">Karatsuba</span>، <span dir="ltr">Strassen</span> | فیبوناچی، کوله‌پشتی، <span dir="ltr">LCS</span>، <span dir="ltr">Floyd–Warshall</span> |



## ۱۰. تمایز در یک خط

**<span dir="ltr">D&amp;C</span> ورودی را به تکه‌های مستقل تقسیم می‌کند و پاسخ‌ها را ادغام می‌کند؛ <span dir="ltr">DP</span> مسئله را به حالت‌های هم‌پوشان تقسیم می‌کند و پاسخ‌ها را کش می‌کند تا هر حالت فقط یک‌بار حل شود.**

هر گاه تابع بازگشتی یک آرگومان یکسان را دوبار محاسبه کند، از قلمروی <span dir="ltr">D&amp;C</span> خارج و وارد قلمروی <span dir="ltr">DP</span> شده‌ایم.
