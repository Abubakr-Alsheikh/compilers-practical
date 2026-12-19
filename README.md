# تصميم المترجمات: القسم العملي

صفحات دراسة تفاعلية بالعربية للقسم العملي من المادة.

**افتح الموقع: https://abubakr-alsheikh.github.io/compilers-practical/**

| عملي | الموضوع |
|---|---|
| 1 | [المترجم ومراحله](https://abubakr-alsheikh.github.io/compilers-practical/practical/1-intro.html) |
| 2 | [التعابير المنتظمة والغموض](https://abubakr-alsheikh.github.io/compilers-practical/practical/2-regex.html) |
| 3 | [أداة Flex](https://abubakr-alsheikh.github.io/compilers-practical/practical/3-flex.html) |

قبل الامتحان:

- [الملخص والامتحان التجريبي](https://abubakr-alsheikh.github.io/compilers-practical/exams/practice-exam.html). أسئلته من تأليفنا وليست دورات سابقة.
- [دورات سابقة محلولة](https://abubakr-alsheikh.github.io/compilers-practical/exams/past-papers.html): 2025-2026 نموذج A، والدفعة 24 نموذج C. كل جواب مفحوص مع flex و bison الحقيقيين.

كل صفحة فيها شرح، ومحاكي Flex تمشي معه خطوة بخطوة، واختبار، وبطاقات حفظ، وقسم للأخطاء الموجودة بالملف الداعم. كل خرج في المحاكي تم فحصه مع flex 2.6.4 الحقيقي. تقدمك يُحفظ في متصفحك فقط.

## المصدر

المادة مبنية على الملفات الداعمة لفريق [Blue Bits](https://www.bluebitsteam.com). هذه الصفحات غير رسمية ولا تمثل الفريق أو الجامعة. ملفات PDF الأصلية غير موجودة هنا.

وجدت خطأ؟ افتح [issue](https://github.com/Abubakr-Alsheikh/compilers-practical/issues).

## For editors

The published pages are self-contained HTML. Open `index.html` in a browser to preview.

- `src/` and `site.json`: the page sources.
- `index.html`, `practical/`, `exams/`: generated from `src/` by a build kit that is not in this repo.

GitHub Pages publishes every push to `main`.
