[English](README.md) | [中文](README_zh.md) | [日本語](README_ja.md) | [Français](README_fr.md) | [Русский](README_ru.md) | [Português](README_pt.md) | [한국어](README_ko.md) | العربية

[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](backend/pyproject.toml)
[![Node.js](https://img.shields.io/badge/Node.js-22%2B-339933?logo=node.js&logoColor=white)](Makefile)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<a href="https://trendshift.io/repositories/14699" target="_blank"><img src="https://trendshift.io/api/badge/repositories/14699" alt="bytedance%2Fdeer-flow | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>

<div dir="rtl">

> في 28 فبراير 2026، احتلّ DeerFlow المركز الأول 🏆 على GitHub Trending عقب إطلاق الإصدار 2. شكرًا جزيلًا لمجتمعنا الرائع — أنتم من صنع هذا الإنجاز! 💪🔥

DeerFlow (**D**eep **E**xploration and **E**fficient **R**esearch **Flow**) هو **إطار تشغيل للوكلاء الفائقين** (super agent harness) مفتوح المصدر، ينسّق بين **الوكلاء الفرعيين** و**الذاكرة** و**البيئات المعزولة** (sandboxes) لإنجاز أي مهمة تقريبًا — بدعم من **مهارات قابلة للتوسعة**.

</div>

https://github.com/user-attachments/assets/a8bcadc4-e040-4cf2-8fda-dd768b999c18

> [!NOTE]
> **DeerFlow 2.0 إعادة كتابة كاملة من الصفر.** فهو لا يشترك مع الإصدار 1 في أي شيفرة. وإن كنتم تبحثون عن إطار Deep Research الأصلي، فهو يُصان على [الفرع `1.x`](https://github.com/bytedance/deer-flow/tree/main-1.x) — ولا تزال المساهمات فيه موضع ترحيب. أما التطوير النشط فقد انتقل إلى الإصدار 2.0.

<div dir="rtl">

## الموقع الرسمي

تعرّفوا على المزيد وشاهدوا **عروضًا حقيقية** على [**موقعنا الرسمي**](https://deerflow.tech).
تُفتح دراسات الحالة في الصفحة الرئيسية كعروض استعراضية للقراءة فقط ضمن قائمة مسموح بها (allowlist)، دون الحاجة إلى تسجيل الدخول.

## المشاريع الشقيقة

<img width="446" height="280" alt="صورة" align="middle" src="https://github.com/user-attachments/assets/077edef4-d560-41af-bb0d-d0a5f14fcc20" />

- [**LLM Space**](https://github.com/deer-flow/llm-space) - تعرّفوا على سلاحنا السري وراء DeerFlow — أداة سطح مكتب واحدة لبناء نماذج أولية لأفكار الوكلاء، وفحص كل خطوة من خطوات إطار التشغيل، وإعادة تشغيل حالات الفشل، وقياس الأداء.

## BytePlus Agent Plan

- مفتاح واحد للنماذج اللغوية الكبيرة (LLMs) وصور وشرائح Seedream وفيديو Seedance 2.5
- [BytePlus Agent Plan](https://www.byteplus.com/en/activity/agentplan?utm_campaign=deer_flow&utm_content=deer_flow&utm_medium=devrel&utm_source=OWO&utm_term=deer_flow)
- [لمستخدمي البر الرئيسي للصين، اضغطوا هنا](https://www.volcengine.com/activity/codingplan?utm_campaign=deer_flow&utm_content=deer_flow&utm_medium=devrel&utm_source=OWO&utm_term=deer_flow)

## InfoQuest

أضاف DeerFlow حديثًا دمجًا لمجموعة أدوات البحث والزحف الذكية التي طوّرتها BytePlus بشكل مستقل — [InfoQuest (تدعم التجربة المجانية عبر الإنترنت)](https://docs.byteplus.com/en/docs/InfoQuest/What_is_Info_Quest)

<a href="https://docs.byteplus.com/en/docs/InfoQuest/What_is_Info_Quest" target="_blank">
  <img
    src="https://sf16-sg.tiktokcdn.com/obj/eden-sg/hubseh7bsbps/20251208-160108.png"   alt="لافتة InfoQuest"
  />
</a>

---

## إعداد الوكيل بسطر واحد

إذا كنتم تستخدمون Claude Code أو Codex أو Cursor أو Windsurf أو أي وكيل برمجة آخر، فيمكنكم تسليمه تعليمات الإعداد بجملة واحدة:

</div>

```text
Help me clone DeerFlow if needed, then bootstrap it for local development by following https://raw.githubusercontent.com/bytedance/deer-flow/main/Install.md
```

<div dir="rtl">

هذه التعليمة (prompt) موجّهة إلى وكلاء البرمجة. فهي تطلب من الوكيل استنساخ المستودع عند الحاجة، واختيار Docker متى كان متاحًا، ثم التوقف عند الأمر التالي بالضبط مع ذكر أي إعدادات ناقصة لا يزال على المستخدم توفيرها.

## البدء السريع

</div>

```bash
git clone https://github.com/bytedance/deer-flow.git
cd deer-flow
make setup          # interactive wizard: writes config.yaml and .env (about 2 minutes)
```

<div dir="rtl">

ثم شغّلوا DeerFlow باستخدام Docker (الخيار الموصى به) أو شغّلوه محليًا:

</div>

```bash
# Docker
make docker-init    # pull the sandbox image (once, or when the image updates)
make docker-start   # start services
```

```bash
# Local development
make check          # verifies Node.js 22+, pnpm, uv, nginx
make install
make dev
```

<div dir="rtl">

تستخدم الأوامر المحلية إصدار pnpm المثبّت في `frontend/package.json`. وإذا كان على `PATH` إصدار عام مختلف من pnpm، فإنها تستخدم Corepack متى كان متاحًا؛ وإلا فإنها تبلّغ عن عدم تطابق الإصدارات قبل تثبيت اعتماديات الواجهة الأمامية.

شغّلوا `make doctor` بعد ضبط بيانات اعتماد النماذج. فهو يبلّغ عن مفاتيح API الوهمية الواضحة (placeholders) على أنها إعداد غير مكتمل؛ استبدلوها بمفاتيح حقيقية قبل اختبار استدعاءات النماذج.

افتحوا http://localhost:2026 في المتصفح.

- جميع خيارات الإعداد والمزوّدين والإعداد اليدوي: [الإعدادات](docs/guide/configuration.md)
- تفاصيل Docker وتحديد الموارد والترقيات وأوضاع التشغيل والنشر في بيئة الإنتاج: [تشغيل التطبيق](docs/guide/deployment.md)
- ترقية بادئة مخصّصة لذاكرة Redis المؤقتة لنقاط الحفظ (checkpoints): [ترقية ذاكرة Redis المؤقتة لسجل نقاط الحفظ](docs/guide/deployment.md#redis-checkpoint-history-cache-upgrade)
- عند التشغيل على خادم أو إتاحته خارج localhost: اقرؤوا [إشعار الأمان](docs/guide/security.md) أولًا

## من البحث العميق إلى إطار تشغيل الوكلاء الفائقين

بدأ DeerFlow إطارًا للبحث العميق (Deep Research) — وتبنّاه المجتمع بحماس. ومنذ إطلاقه، دفعه المطوّرون إلى ما هو أبعد بكثير من البحث: بناء خطوط معالجة البيانات، وتوليد عروض الشرائح، وإنشاء لوحات المعلومات، وأتمتة سير عمل المحتوى. أمور لم نتوقعها قط.

وقد أخبرنا ذلك بأمر مهم: لم يكن DeerFlow مجرد أداة بحث، بل كان **إطار تشغيل** (harness) — بيئة تشغيل تمنح الوكلاء البنية التحتية اللازمة لإنجاز العمل فعلًا.

لذلك أعدنا بناءه من الصفر.

لم يعد DeerFlow 2.0 إطارًا تجمّع أجزاءه بنفسك، بل هو إطار تشغيل للوكلاء الفائقين — يأتي مزوّدًا بكل ما يلزم (batteries included) وقابلًا للتوسعة بالكامل. بُني على LangGraph وLangChain، ويأتي جاهزًا بكل ما يحتاجه الوكيل: نظام ملفات، وذاكرة، ومهارات، وتنفيذًا واعيًا بالبيئات المعزولة، والقدرة على التخطيط واستحداث وكلاء فرعيين للمهام المعقدة متعددة الخطوات.

استخدموه كما هو، أو فكّكوه واجعلوه ملكًا لكم.

## الأدلة

كل دليل هو المرجع الكامل لموضوعه. افتحوا الدليل الذي تحتاجونه.

| الموضوع | الدليل |
| --- | --- |
| النماذج والمزوّدون و`config.yaml` ومتغيرات البيئة | [الإعدادات](docs/guide/configuration.md) |
| بحث الويب في DeepSeek ووضع التفكير ومقتطفات الاستشهاد | [بحث الويب في DeepSeek](backend/docs/CONFIGURATION.md#deepseek-web-search) |
| Docker والتطوير المحلي والترقيات والنشر في بيئة الإنتاج | [تشغيل التطبيق](docs/guide/deployment.md) |
| أدوات ملفات مساحة العمل، ومزوّدو الصدفة (shell) المعزولة، وعمليات الرفع والمخرجات | [البيئة المعزولة (Sandbox)](docs/guide/sandbox.md) |
| آلات boxd، ونسخ المخرجات المحدودة، وإعادة محاولات التنظيف | [مزوّد البيئة المعزولة boxd](backend/packages/harness/deerflow/community/boxd_sandbox/README.md) |
| بيئات BytePlus veFaaS السحابية المعزولة، ومستوى التحكم SigV4، وتركيبات TOS الاختيارية | [مزوّد البيئة المعزولة veFaaS](backend/packages/harness/deerflow/community/vefaas_sandbox/README.md) |
| المهارات والأدوات المدمجة وسير العمل المعتمد على السكربتات والتكامل مع Claude Code | [المهارات والأدوات](docs/guide/skills-and-tools.md) |
| خوادم MCP والتعامل مع الصور بحسب النموذج | [خادم MCP](docs/guide/mcp.md)، [نتائج الصور](backend/docs/MCP_SERVER.md#image-results-and-model-capabilities) |
| الوكلاء الفرعيون وتفويض المهام وسجل نقاط الحفظ الاختياري عبر SQLite | [الوكلاء الفرعيون](docs/guide/subagents.md)، [فحص السجل الفرعي لخيط واحد (thread)](docs/guide/subagents.md#inspect-one-threads-child-history)، [قيود الأدوات](docs/guide/subagents.md#tool-restrictions) |
| فرق الوكلاء، والتخزين الدائم عبر SQLite/PostgreSQL، وسلوك الإيقاف | [امتداد فرق الوكلاء](examples/deerflow-extension-agent-teams/README.md) |
| الذاكرة طويلة الأمد | [الذاكرة طويلة الأمد](docs/guide/memory.md) |
| أهداف الجلسة، وضغط السياق، وعدّادات المهام، وملاحظات المهام، والقرارات المبنية على الأدلة | [السياق والأهداف وقرارات الوكيل](docs/guide/context.md) |
| استرجاع المعرفة الخاصة (RAGFlow) | [استرجاع المعرفة الخاصة](docs/guide/knowledge-retrieval.md) |
| التحكم في المتصفح عبر الوكلاء | [التحكم في المتصفح عبر الوكلاء](docs/guide/browser-control.md) |
| المشاريع والتعليمات ورفّ المستندات | [المشاريع](docs/guide/projects.md) |
| المهام المجدولة | [المهام المجدولة](docs/guide/scheduled-tasks.md) |
| Feishu وSlack وTelegram وDiscord وDingTalk وغيرها من قنوات المراسلة الفورية | [قنوات المراسلة الفورية](docs/guide/im-channels.md) |
| خطّافات GitHub (webhooks) وإعداد الأدوات | [وكلاء GitHub المدفوعون بالأحداث](backend/docs/GITHUB_AGENTS.md) |
| مرفقات الملفات والتنزيلات ومعاينات Office | [معاينة الملفات](docs/guide/file-previews.md) |
| لوحة استهلاك الرموز (tokens)، ومساحة العمل، وأرشيف المحادثات | [واجهة مساحة العمل](docs/guide/workspace.md) |
| منصة العمل عبر الطرفية | [منصة العمل عبر الطرفية (TUI)](docs/guide/tui.md) |
| رموز الوصول الشخصية، وإجراءات البث، وعميل Python المضمّن | [الوصول عبر API وعميل Python](docs/guide/api-and-client.md) |
| ربط التتبّعات، وLangSmith وLangfuse وMonocle | [التتبّع والمراقبة](docs/guide/observability.md) |
| مخاطر النشر، ونموذج المسؤول، وتوصيات الأمان | [إشعار الأمان](docs/guide/security.md) |

## النماذج الموصى بها

DeerFlow لا يرتبط بنموذج بعينه — فهو يعمل مع أي نموذج لغوي كبير (LLM) يطبّق واجهة API المتوافقة مع OpenAI. ومع ذلك، يقدّم أفضل أداء مع النماذج التي تدعم ما يلي:

- **نوافذ سياق طويلة** (أكثر من 100 ألف رمز) للبحث العميق والمهام متعددة الخطوات
- **قدرات الاستدلال** للتخطيط التكيّفي وتفكيك المهام المعقدة
- **المدخلات متعددة الوسائط** لفهم الصور وإدراك الفيديو
- **الاستخدام القوي للأدوات** لاستدعاء الدوال بموثوقية وإنتاج مخرجات منظّمة

## مزيد من التوثيق

- [Install.md](Install.md) - تعليمات الإعداد المكتوبة لوكلاء البرمجة
- [مرجع الإعدادات](backend/docs/CONFIGURATION.md) - كل خيار في `config.yaml`
- [بنية الواجهة الخلفية](backend/README.md) - بنية الواجهة الخلفية ومرجع API
- [مشاركة المحادثات](docs/guide/sharing.md) - لقطات تنتهي صلاحيتها، وروابط الملفات ومعاينتها، ونسخ مساحة العمل
- [نظرة عامة على البنية](docs/ARCHITECTURE.md) - كيف تتكامل الخدمات معًا
- [دليل المساهمة](CONTRIBUTING.md) - بيئة التطوير وسير العمل والاختبارات
- [سجل التغييرات](CHANGELOG.md) - ملاحظات الإصدارات

## ⚠️ إشعار الأمان

يستطيع DeerFlow تنفيذ الأوامر وقراءة الملفات وكتابتها. وقد صُمّم ليعمل في بيئة محلية موثوقة، كما أن حساب مسؤول Gateway يعادل تنفيذ شيفرة على المضيف. قبل نشره على خادم أو إتاحته على شبكة، اقرؤوا [إشعار الأمان](docs/guide/security.md) كاملًا وملف [SECURITY.md](SECURITY.md) أيضًا.

الموافقة على الأدوات وقت التشغيل معطّلة افتراضيًا، ويُصدر Gateway تحذيرًا عند بدء التشغيل حين تكون معطّلة. راجعوا [المهارات والأدوات](docs/guide/skills-and-tools.md) لمعرفة كيفية ضبطها.

## المساهمة

نرحّب بالمساهمات! يُرجى الاطلاع على [CONTRIBUTING.md](CONTRIBUTING.md) لمعرفة إعداد بيئة التطوير وسير العمل والإرشادات.

## الرخصة

هذا المشروع مفتوح المصدر ومتاح بموجب [رخصة MIT](LICENSE).

## الشكر والتقدير

بُني DeerFlow على العمل الرائع لمجتمع المصادر المفتوحة. ونحن ممتنون بعمق لكل المشاريع والمساهمين الذين جعلت جهودهم DeerFlow ممكنًا. وبحق، نقف على أكتاف العمالقة.

نتوجه بخالص التقدير إلى المشاريع التالية على إسهاماتها التي لا تُقدَّر بثمن:

- **[LangChain](https://github.com/langchain-ai/langchain)**: إطارهم الاستثنائي هو ما يشغّل تفاعلاتنا وسلاسلنا مع النماذج اللغوية الكبيرة، ويتيح تكاملًا ووظائف سلسة.
- **[LangGraph](https://github.com/langchain-ai/langgraph)**: كان نهجهم المبتكر في تنسيق الوكلاء المتعددين عاملًا حاسمًا في تمكين سير العمل المتطور في DeerFlow.

تجسّد هذه المشاريع القوة التحويلية للتعاون في المصادر المفتوحة، ويشرفنا أن نبني على أسسها.

### أبرز المساهمين

شكر من القلب للمؤلفين الأساسيين لـ`DeerFlow`، الذين أحيت رؤيتهم وشغفهم وتفانيهم هذا المشروع:

- **[Daniel Walnut](https://github.com/hetaoBackend/)**
- **[Henry Li](https://github.com/magiccube/)**

لقد كان التزامكم الراسخ وخبرتكم القوة الدافعة وراء نجاح DeerFlow. ويشرفنا أن تكونوا في مقدمة هذه الرحلة.

## تاريخ النجوم

[![مخطط تاريخ النجوم](https://star-history.dera.page/svg?repos=bytedance/deer-flow&type=Date)](https://star-history.dera.page/#bytedance/deer-flow&Date)

</div>

ترجمة: فريق مُشَيِّد
