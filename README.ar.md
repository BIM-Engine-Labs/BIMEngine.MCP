# دليل BIMEngine MCP بالعربية

تتيح لك الإضافات استخدام عميل MCP مع **Revit وAutoCAD وPlant 3D إصدار 2027**. تشتغل كل إضافة داخل البرنامج الخاص بها، ويمكنك تثبيت إضافة واحدة أو أكثر.

**[تحميل المثبّت الشامل لويندوز 64 بت](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/download/v1.3.3/BIMEngine.Setup.exe)**

[English](README.md) · [شرح التثبيت والصيانة بالتفصيل](INSTALL.md) · [ملاحظات الإصدار وبصمات الملفات](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/tag/v1.3.3)

## ما الجديد في 1.3.3؟

يحافظ AutoCAD وPlant 3D على مكان الرسم عند تصدير PDF بالمقاس الأفقي المكافئ. يدعم البحث أشكال اللام والألف، ويمكن تفعيل `pdfiumSearch` للعبارات العربية المختلطة بأكواد إنجليزية في PDFium. يحدّد Revit المناظر التي لا تدعم تحويل إحداثيات النموذج إلى الورقة. يظل إنشاء السلالم متعددة القلبات `MultiFlight` تجريبيًا.

يثبّت **Setup 1.3.3.1** الإضافات الثلاث دون اتصال بالإنترنت ودون PowerShell. للتحديث اختر **Update**. راجع اسم المستند وقيمة dryRun في الأوامر المحفوظة، وجرّبها على نسخ مستقلة أولًا.

## التثبيت

تحتاج إلى ويندوز 64 بت و‎.NET Framework 4.8 أو أحدث، مع تثبيت برنامج Autodesk المطلوب بإصدار 2027. المثبّت غير موقّع رقميًا. راجع سياسة شركتك وقارن بصمة SHA-256 بالقيمة المنشورة في [ملاحظات الإصدار](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/tag/v1.3.3).

1. احفظ عملك وأغلق البرنامج المطلوب. عند تثبيت إضافة AutoCAD أو Plant 3D أغلق البرنامجين معًا.
2. افتح `BIMEngine.Setup.exe` من حساب ويندوز الذي تستخدمه مع Autodesk. يحتاج الحساب إلى صلاحية الكتابة في مجلد المستخدم و`C:\bim-engine-labs`.
3. اختر **Install** للتثبيت الجديد أو **Update** لترقية نسخة أقدم. حدّد البرامج المطلوبة فقط.
4. اضغط **Review install** وراجع الاختيارات ثم اضغط **Install**. انتظر التحقق من الملفات واضغط **Done**.

<p align="center">
  <img src="images/setup.png" width="640" alt="اختيار إضافات ريفيت وأوتوكاد وبلانت ثري دي من المثبت">
</p>

## أول اتصال

1. افتح البرنامج وملفًا تجريبيًا. في Plant 3D افتح مشروعًا تجريبيًا.
2. من تبويب **Add-Ins** أو **Plug-ins** ابحث عن **BIMEngine MCP** وافتح **Settings**.
3. اختر **This computer** إذا كان عميل MCP على نفس الجهاز. احفظ أي تغييرات بزر **Save & Apply**. إذا كانت الخدمة متوقفة فاضغط **Start Service** من الشريط.
4. تأكد من ظهور **Running**، وانسخ **Endpoint URL** من الزر المجاور له. أضف العنوان في عميل MCP كخادم HTTP وحدّث قائمة الأدوات. اترك برنامج Autodesk مفتوحًا.

<p align="center">
  <img src="images/connection.png" width="510" alt="مثال لإعدادات ريفيت وحالة الخدمة وزر نسخ عنوان الاتصال">
</p>

| البرنامج | العنوان الافتراضي | طلب تجريبي للقراءة فقط |
| --- | --- | --- |
| Revit | `http://127.0.0.1:8085/mcp` | اعرض أسماء ملفات ريفيت المفتوحة. |
| AutoCAD | `http://127.0.0.1:8086/mcp` | اعرض الرسومات المفتوحة في أوتوكاد. |
| Plant 3D | `http://127.0.0.1:8087/mcp` | ما اسم مشروع بلانت النشط؟ |

إذا غيّرت المنفذ، استخدم العنوان الظاهر في الإعدادات. راجع [مثال إعداد عميل MCP بصيغة TOML](INSTALL.md#connect-an-mcp-client).

## التحكم في السكربتات والتحديثات

- تشغيل السكربتات مفعّل افتراضيًا بصلاحيات حساب ويندوز. استخدم عملاء موثوقين فقط. اضغط **Stop Scripts** لتعطيله. يحتفظ كل برنامج باختياره بعد إعادة التشغيل.
- سياسة **Native First** تعطي الأولوية للأدوات الأصلية وتطلب توضيح سبب اللجوء إلى سكربت. اختر **Native Only** إذا أردت الاقتصار على الأدوات الأصلية.
- تعمل أداة التعامل مع نوافذ ويندوز داخل الإضافات باستخدام ‎.NET.
- للاتصال من جهاز آخر، راجع [إعدادات الشبكة والمفتاح](INSTALL.md#scripts-and-network-access). الاتصال عبر HTTP غير مشفّر. لا تنشر العنوان على الإنترنت ولا تشارك المفتاح في الصور أو تقارير الأعطال.
- افتح المثبّت واضغط **Check for updates** للبحث عن إصدار أحدث. استخدم **Repair** لإصلاح الملفات أو **Uninstall** لإزالة إضافة محددة مع الاحتفاظ بالإعدادات.

## التثبيت اليدوي

يكفي ملف EXE للتثبيت المعتاد. للتثبيت اليدوي فقط، اختر ملف البرنامج واتبع التعليمات في `INSTALL.txt`.

[Revit ZIP](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/download/v1.3.3/BIMEngine.Revit.MCP-2027-1.3.3.zip) · [AutoCAD ZIP](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/download/v1.3.3/BIMEngine.AutoCAD.MCP-2027-1.3.3.zip) · [Plant 3D ZIP](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/releases/download/v1.3.3/BIMEngine.Plant3D.MCP-2027-1.3.3.zip)

ملفات **Source code** التي يضيفها GitHub تلقائيًا تحتوي على وثائق المستودع العام فقط.

[حل المشكلات](INSTALL.md#troubleshooting) · [الإبلاغ عن مشكلة](https://github.com/BIM-Engine-Labs/BIMEngine.MCP/issues)
