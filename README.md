# رفيق الطالب | Student Success Platform

<p align="center"><strong>منصة جامعية لدعم نجاح الطالب أكاديمياً ومهنياً، من بداية الرحلة الجامعية حتى الاستعداد للحياة العملية.</strong></p>

<p align="center"><a href="README.en.md">English documentation</a></p>

<p align="center">
<img src="https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white" alt="PHP 8.2+">
<img src="https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white" alt="Laravel 12">
<img src="https://img.shields.io/badge/Architecture-Modular%20DDD-243B7C" alt="Modular DDD">
<img src="https://img.shields.io/badge/Tests-PHPUnit%2011-6C9F2E" alt="PHPUnit 11">
<img src="https://img.shields.io/badge/License-Proprietary-64748b" alt="Proprietary">
</p>

---

## 1. نظرة عامة

**رفيق الطالب** (Student Success Platform) مشروع منصة جامعية يهدف إلى توفير بيئة رقمية مترابطة تساعد الطالب على متابعة رحلته الأكاديمية، وتنظيم أعماله، وتطوير مهاراته، والاستعداد لمساره المهني. ويتضمن المشروع نطاقات لدعم خدمات الجامعات ومتابعة مؤشرات نجاح الطلاب.

يحتوي هذا المستودع على تطبيق خلفي مبني باستخدام Laravel 12، وواجهات ويب مبنية باستخدام Blade وVite وTailwind CSS، إضافة إلى واجهات API ضمن وحدات محددة.

> **حالة التنفيذ:** وجود وحدة أو مسار أو خدمة في الشيفرة لا يعني تلقائياً اكتمالها أو جاهزيتها للإنتاج. تختلف درجة نضج الوحدات، ويجب التحقق من التنفيذ والاختبارات قبل وصف أي وظيفة بأنها مكتملة.

## 2. المجالات والوحدات

تضم بنية المشروع 14 وحدة/نطاقاً مسجلاً:

| الوحدة | المجال |
| --- | --- |
| Shared | المستخدمون والمصادقة والخدمات المشتركة |
| Academic | بيانات الطالب والمسار الأكاديمي والمقررات والتسجيل والدرجات |
| Productivity | المهام والأهداف والتذكيرات والتقويم |
| Guidance | الإرشاد الأكاديمي والتوجيه |
| Skills | المهارات وتطويرها |
| CareerProfile | الملف المهني والخبرات |
| Opportunities | الفرص الوظيفية والتدريبية |
| Community | مجتمع الطلاب والتواصل |
| Analytics | التحليلات ومؤشرات الأداء |
| Administration | الإدارة والصلاحيات |
| UI | مكونات الواجهة ونظام التصميم |
| Career | التطوير المهني والاستعداد الوظيفي |
| Notifications | الإشعارات |
| StudentServices | خدمات الطالب والمستندات والمعرفة والمساعد الذكي |

هذه قائمة بالنطاقات الموجودة في المستودع، وليست شهادة بأن جميعها مكتملة أو متاحة للمستخدم النهائي.

### أبرز مسارات المنتج

- **المسار الأكاديمي:** بيانات الطالب والمقررات والخطط والتسجيل والدرجات والتقدم.
- **الإنتاجية الشخصية:** المهام والأهداف والتذكيرات والتقويم والواجبات والاختبارات والمشاريع.
- **التطوير المهني:** الملف المهني والمهارات والسيرة الذاتية والاستعداد للمقابلات والفرص.
- **خدمات الطالب:** كتالوج الخدمات والطلبات والمستندات وقاعدة المعرفة والأسئلة الشائعة.
- **المساعد الذكي:** المحادثات وسجلها والاقتراحات، مع تكامل OpenAI قابل للإعداد.
- **الإشعارات:** إشعارات التطبيق وربطها بالأحداث ومسارات الخدمات.
- **التحليلات والإدارة والمجتمع:** نطاقات منفصلة ضمن التصميم المعياري، وتختلف حالة تنفيذها.

## 3. العمارة والتصميم

يعتمد المشروع توجهاً معمارياً من نوع **Modular Monolith** مع مبادئ **Domain-Driven Design (DDD)** وفصل المسؤوليات إلى طبقات:

```text
src/Modules/{Module}/
├── Domain/          Entities, ValueObjects, Events, Contracts
├── Application/     UseCases, Commands, Queries, DTOs
├── Infrastructure/  Persistence, Repositories, Integrations
├── Presentation/    Controllers, Requests, Resources, Routes
└── Tests/           Unit, Feature, Integration
```

المبادئ الأساسية:
- إبقاء منطق المجال مستقلاً قدر الإمكان عن Laravel وEloquent.
- وضع حالات الاستخدام في طبقة التطبيق.
- عزل تفاصيل قواعد البيانات والخدمات الخارجية داخل البنية التحتية.
- استخدام العقود والأحداث للتواصل بين الوحدات.
- توثيق القرارات المعمارية وقواعد الحدود بين الوحدات.

راجع [نظرة العمارة](docs/architecture/overview.md) و[سجلات القرارات المعمارية](docs/adr/).

## 4. التقنيات

| الطبقة | التقنية |
| --- | --- |
| لغة الخادم | PHP 8.2+ |
| إطار العمل | Laravel 12 |
| قاعدة البيانات المستهدفة | MySQL 8.0+، مع SQLite للاختبارات وفق إعداد PHPUnit |
| المصادقة وواجهات API | Laravel Sanctum |
| واجهة الويب | Laravel Blade |
| بناء الأصول | Vite 7 |
| التنسيق | Tailwind CSS 4 |
| الذكاء الاصطناعي | OpenAI API عبر openai-php/laravel |
| إنشاء PDF | barryvdh/laravel-dompdf |
| الاختبارات | PHPUnit 11 |
| تنسيق الكود | Laravel Pint |
| التحليل الثابت | PHPStan |

الإصدارات الدقيقة موثقة في composer.lock وpackage-lock.json.

## 5. المتطلبات

- PHP متوافق مع القيد ^8.2.
- Composer 2.x.
- Node.js وnpm متوافقان مع اعتماديات Vite المثبتة.
- MySQL 8.0+ لبيئة قاعدة البيانات المستهدفة، أو قاعدة البيانات المضبوطة محلياً.
- متغيرات البيئة المطلوبة للخدمات الخارجية عند استخدام ميزاتها، مثل مفتاح OpenAI.

قد تتطلب بيئة الإنتاج خدمات إضافية مثل Redis وعاملاً لمعالجة الطوابير، وفق إعدادات النشر. راجع [دليل النشر](docs/deployment/production.md).

## 6. التثبيت والتشغيل

1. استنساخ المستودع:

```bash
git clone https://github.com/Alomary-Ali/student-frind.git
cd student-frind
```

2. تثبيت الاعتماديات:

```bash
composer install
npm install
```

3. إعداد البيئة ومفتاح التطبيق:

```bash
cp .env.example .env
php artisan key:generate
```

4. ضبط قاعدة البيانات والخدمات المطلوبة داخل ملف البيئة، ثم تنفيذ الترحيلات:

```bash
php artisan migrate
```

5. تشغيل Laravel وVite في نافذتين منفصلتين:

```bash
php artisan serve
npm run dev
```

لبناء أصول الواجهة:

```bash
npm run build
```

لا ترفع ملف البيئة أو مفاتيح API أو أسرار الخدمات إلى Git.

## 7. الاختبارات وجودة الكود

تشغيل الاختبارات:

```bash
php artisan test
./vendor/bin/phpunit
```

تشغيل مجموعات محددة:

```bash
./vendor/bin/phpunit --testsuite=StudentServices-Unit
./vendor/bin/phpunit --testsuite=Career-Unit
```

فحص تنسيق الكود والتحليل الثابت:

```bash
./vendor/bin/pint --test
./vendor/bin/phpstan analyse --memory-limit=512M
composer audit
```

يعرّف ملف CI في .github/workflows/ci.yml بوابات لفحص Pint وPHPStan والاختبارات والتغطية وأمان الاعتماديات وفحوصات إضافية. وجود الأوامر هنا لا يعني أنها نُفذت أو نجحت على آخر commit.

## 8. تنظيم المسارات وواجهات API

تُعرّف بعض الوحدات مسارات API داخل مجلدات العرض الخاصة بها، وليس في ملف مركزي واحد. من الأمثلة:

- المصادقة والتسجيل ضمن وحدة Shared.
- واجهات المجال الأكاديمي تحت البادئة /api/v1/academic، وتتضمن مسارات محمية بـ Sanctum.
- واجهات الويب لخدمات الطالب تحت /student-services، مع حماية مسارات الطالب بالمصادقة والدور.

راجع ملفات المسارات داخل src/Modules/*/Presentation/ لمعرفة المسارات الفعلية ووسائط الحماية والتحقق.

## 9. هيكل المستودع

```text
app/                    تكامل Laravel ومزودو الخدمات
bootstrap/              تهيئة التطبيق
config/                 إعدادات Laravel
database/               الترحيلات والمصانع والبذور
docs/                   التوثيق المعماري والهندسي
resources/css/          أنماط الواجهة
resources/js/           JavaScript وتهيئة Vite
resources/views/        قوالب Blade
routes/                 مسارات التطبيق الأساسية
src/Modules/            وحدات المجال المعيارية
tests/                  الاختبارات العامة
```

## 10. التوثيق الهندسي

- [العمارة](docs/architecture/overview.md)
- [القرارات المعمارية](docs/adr/)
- [معايير API](docs/api/standards.md)
- [قواعد البرمجة](docs/engineering/coding-rules.md)
- [قواعد قاعدة البيانات](docs/engineering/database-rules.md)
- [قواعد الأمان](docs/engineering/security-rules.md)
- [استراتيجية الاختبار](docs/testing/test-strategy.md)
- [نظام التصميم](docs/design-system/)
- [دليل النشر](docs/deployment/production.md)

اقرأ أيضاً [AGENTS.md](AGENTS.md) و[AI_INSTRUCTIONS.md](AI_INSTRUCTIONS.md) و[ENGINEERING_RULEBOOK.md](ENGINEERING_RULEBOOK.md) قبل إجراء تغييرات هندسية.

## 11. المساهمة

1. افهم حدود الوحدة قبل تعديلها.
2. اقرأ القواعد الهندسية والقرارات المعمارية ذات الصلة.
3. تجنب تجاوز العقود أو طبقات المجال للوصول المباشر إلى تفاصيل الوحدات الأخرى.
4. أضف الاختبارات أو حدّثها عند تغيير السلوك.
5. حدّث الوثائق عند تغيير الواجهات أو العقود أو العمارة.
6. وضح ما تم تنفيذه وما تم التحقق منه في طلب الدمج.

## 12. الأمان والخصوصية

- لا ترفع ملفات البيئة أو مفاتيح API أو بيانات الاعتماد أو بيانات الطلاب الحقيقية.
- اضبط APP_DEBUG=false في الإنتاج.
- طبّق المصادقة والصلاحيات المناسبة لكل مسار.
- أبلغ عن الثغرات الأمنية بشكل خاص لمالك المستودع، ولا تنشر تفاصيلها في القضايا العامة.

## 13. الترخيص

يعلن ملف `composer.json` أن ترخيص المشروع هو `proprietary`. لكن المستودع لا يحتوي على ملف `LICENSE` في الجذر، ولذلك لا يتعرف GitHub على ترخيص منشور للمستودع. للاستفسار عن أذونات الاستخدام أو إعادة التوزيع أو إنشاء أعمال مشتقة، تواصل مع مالك المشروع قبل الاستخدام.

---

<p align="center"><strong>رفيق الطالب</strong><br><sub>منصة لدعم الرحلة الأكاديمية والمهنية للطالب.</sub></p>
