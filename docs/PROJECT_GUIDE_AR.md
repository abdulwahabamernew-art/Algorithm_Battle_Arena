# دليل مشروع Algorithm Battle Arena

## تعريف المشروع

**Algorithm Battle Arena** مختبر تفاعلي لعلوم الحاسوب يربط بين تحليل التعقيد النظري والقياس التجريبي على بيانات قابلة للتحكم. صُمم المشروع للتعلم والمقارنة، وليس لإثبات أن نتيجة زمنية واحدة تنطبق على كل الأجهزة أو توزيعات البيانات.

## ما الذي يقدمه؟

يحتوي المشروع على ستة مختبرات مترابطة:

1. **Sorting Visualizer:** عرض Merge Sort وQuick Sort و3-way Quick Sort وHeap Sort وInsertion Sort وSelection Sort.
2. **Sorting Benchmark Arena:** مقارنة زمن التنفيذ، وعدد المقارنات، وعمليات التبديل والكتابة، والمساحة المساعدة.
3. **Asymptotic Scaling Lab:** تشغيل التجارب على أحجام متضاعفة وحساب Doubling Ratios لرؤية سلوك النمو عملياً.
4. **Searching Arena:** مقارنة Linear Search وBinary Search وJump Search وInterpolation Search.
5. **Graph Pathfinding Arena:** مقارنة BFS وDFS وDijkstra وA* على شبكات تحتوي على عوائق وأوزان.
6. **Smart Advisor & Quiz:** تحليل خصائص البيانات واقتراح خوارزمية مناسبة مع بنك أسئلة تعليمي.

## المعمارية

```text
app.py
  └── واجهة المختبر التفاعلية
arena/
  ├── algorithms       # خوارزميات الترتيب والبحث والمسارات
  ├── benchmark        # القياس والتجارب التجريبية
  ├── metrics          # المقارنات والكتابات والمساحة
  ├── advisor          # التوصية حسب خصائص البيانات
  └── cli              # التشغيل من سطر الأوامر

tests/                 # اختبارات الوحدات والسلوك
examples/              # أمثلة قابلة للمراجعة
```

## التشغيل السريع

```bash
python -m venv .venv
source .venv/bin/activate        # Linux/macOS
# .venv\Scripts\activate       # Windows
python -m pip install -e .
python app.py
```

لتشغيل الاختبارات:

```bash
python -m unittest discover -s tests -v
python -m compileall -q arena app.py
```

ولتجربة CLI:

```bash
python -m arena \
  --values "8,3,5,1,3,-2" \
  --all-algorithms \
  --trace \
  --output outputs/demo
```

## منهجية القياس

يستخدم Benchmark Arena إعدادات قابلة للتوثيق، منها Warm-up Runs، وترتيب تنفيذ عشوائي، وMedian Timing، ومدخلات ذات أنماط مختلفة. يجب تسجيل إصدار Python ونظام التشغيل والعتاد وحجم الإدخال وSeed وعدد التكرارات وCommit Hash عند مقارنة النتائج.

القيم التجريبية تساعد على فهم السلوك، لكنها لا تستبدل تحليل Big-O النظري. قد تختلف النتائج بسبب المعالج، وإصدار Python، وحالة النظام، وطبيعة البيانات.

## الاختبارات والجودة

يحتوي المستودع على اختبارات تغطي الخوارزميات، والقياس، والواجهة المساعدة، ومسارات الاستخدام الرئيسية. يتم تشغيل الفحوصات عبر GitHub Actions في:

```text
.github/workflows/ci.yml
```

## الملفات المهمة

- [`README.md`](../README.md): التشغيل والنطاق باللغة الإنجليزية.
- [`README_AR.md`](../README_AR.md): الشرح العربي المختصر.
- [`METRICS_AR.md`](METRICS_AR.md): تعريف المقاييس.
- [`SCOPE_AR.md`](SCOPE_AR.md): تطور النطاق والمختبرات.
- [`TEST_REPORT.txt`](TEST_REPORT.txt): تقرير الاختبارات.
- [`CITATION.cff`](../CITATION.cff): بيانات الاقتباس الأكاديمي.

## الاستخدام التعليمي

يناسب المشروع مقررات Algorithms وData Structures وExperimental Benchmarking. يمكن استخدامه لشرح الفرق بين أفضل حالة ومتوسط الحالة وأسوأ حالة، ثم مقارنة ذلك بقياس فعلي على مدخلات مختلفة.

## القيود

- النتائج الزمنية مرتبطة ببيئة التشغيل.
- بعض الخوارزميات تعتمد على خصائص الإدخال أو اختيار Pivot محدد.
- التجارب التعليمية لا تمثل بديلاً عن تصميم Benchmark متخصص لتطبيق إنتاجي.
- خوارزميات المسارات تعمل ضمن نموذج الشبكة والقيود الذي يحدده المستخدم.

## الترخيص

الكود منشور تحت ترخيص MIT. راجع ملف [`LICENSE`](../LICENSE) قبل إعادة الاستخدام أو التوزيع.
