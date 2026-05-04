# 🤖 Meta Marketing Agent

> وكيل ذكاء اصطناعي مختص في الترويج التلقائي عبر منصات Meta (Facebook, Instagram, WhatsApp)

---

## 🌟 ما يفعله هذا الوكيل

- ✅ ينشر تلقائياً على **Facebook** (صفحات + مجموعات)
- ✅ ينشر على **Instagram** (صور + ريلز + ستوري)
- ✅ يرسل رسائل ترويجية عبر **WhatsApp Business**
- ✅ يولّد نصوص إعلانية احترافية بالذكاء الاصطناعي
- ✅ يجدول المنشورات في أوقات الذروة تلقائياً
- ✅ يحلل الأداء ويرسل تقارير يومية
- ✅ يستهدف الجمهور المناسب لكل منصة

---

## 🚀 طريقة التشغيل

### 1. إعداد المتغيرات السرية (GitHub Secrets)

اذهب إلى: `Settings > Secrets and variables > Actions` وأضف:

```
FACEBOOK_PAGE_TOKEN     = رمز صفحتك على فيسبوك
FACEBOOK_PAGE_ID        = معرف الصفحة
INSTAGRAM_ACCOUNT_ID    = معرف حساب الانستقرام
INSTAGRAM_ACCESS_TOKEN  = رمز الوصول للانستقرام
WHATSAPP_TOKEN          = رمز WhatsApp Business API
WHATSAPP_PHONE_ID       = معرف رقم الهاتف
GEMINI_API_KEY          = مفتاح Gemini AI لتوليد المحتوى
META_APP_ID             = معرف تطبيق Meta
META_APP_SECRET         = السر الخاص بالتطبيق
```

### 2. تشغيل الوكيل عبر GitHub Issue

أنشئ Issue جديدة بالصيغة التالية:

```
العنوان: [PROMOTE] وصف المهمة

المحتوى:
المنتج: اسم المنتج أو الخدمة
المنصات: facebook, instagram, whatsapp
الجمهور: وصف الجمهور المستهدف
اللغة: العربية / الفرنسية / الإنجليزية
النبرة: رسمية / ودية / تحفيزية
ملاحظات: أي تعليمات إضافية
```

### 3. أو تشغيله يدوياً

```bash
cd agent
python core.py --task "روّج لمنتج جديد" --platforms facebook,instagram
```

---

## 📁 هيكل المشروع

```
smart-agent-workspace/
├── .github/workflows/
│   └── meta-agent.yml          ← تشغيل تلقائي عبر Issues
├── agent/
│   ├── core.py                 ← نواة الوكيل (ReAct Loop)
│   ├── memory.py               ← ذاكرة الوكيل
│   └── planner.py              ← مخطط المحتوى الذكي
├── tools/
│   ├── facebook_tool.py        ← Facebook Graph API
│   ├── instagram_tool.py       ← Instagram Graph API
│   ├── whatsapp_tool.py        ← WhatsApp Business API
│   ├── caption_writer.py       ← كاتب النصوص بالذكاء الاصطناعي
│   ├── image_generator.py      ← مولّد الصور
│   └── analytics_tool.py       ← تحليل الأداء
├── skills/
│   └── meta_marketing_skills.json
├── prompts/
│   └── system_prompt.txt       ← الشخصية والمهارات الأساسية
├── config/
│   └── settings.yml
└── README.md
```

---

## 📊 مثال على تقرير الوكيل

```
✅ تم النشر بنجاح!

📘 Facebook: https://fb.com/post/...
   👍 التفاعل الأولي: 24 إعجاب، 3 تعليقات

📸 Instagram: https://instagram.com/p/...
   ❤️ التفاعل الأولي: 47 إعجاب

💬 WhatsApp: تم الإرسال لـ 150 جهة اتصال
   📬 معدل الفتح: 89%

⏱️ وقت التنفيذ: 12.3 ثانية
```

---

## 🛠️ التقنيات المستخدمة

- **Python 3.11+** - لغة البرمجة الأساسية
- **Meta Graph API v21** - التواصل مع منصات Meta
- **Google Gemini AI** - توليد المحتوى الذكي
- **GitHub Actions** - التشغيل التلقائي
- **ReAct Pattern** - نمط التفكير والتنفيذ

---

*تم إنشاؤه بواسطة Perplexity AI Agent*
