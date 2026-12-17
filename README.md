# SearchRust

**A fast, standalone Windows File Explorer paired with instant bilingual (English & Arabic) full-text desktop search — packaged in a single portable `.exe` with zero external DLLs.**

[⬇️ Download Latest Release (`SearchRust.exe`)]([[[DOWNLOAD_LINK](https://github.com/4drmoon/SearchRust/releases/latest/download/SearchRust.exe)] · [💬 Support & Contact](4drmoon@gmail.com) · [العربية](#-العربية)

---

## Overview

**SearchRust** combines a full-featured Windows File Explorer on the left with a real-time full-text Search workspace on the right — always synchronized. Built in Rust for speed and responsiveness, it indexes filenames across your drives via the NTFS USN Journal while indexing document contents in the background without blocking your workflow.

---

## Key Features

- **Dual-Pane Windows File Explorer + Instant Search**
  Switch between **Explorer**, **Explorer + Search**, and **Search** layouts with a resizable split divider, native file icons, Quick Preview (Word, Excel, PDF, text, code, images), Dark/Light themes, and a built-in Interactive Visual Guide & Spotlight Tour (`F1`).
- **Instant Bilingual Search (English & Arabic)**
  Search filenames across all drives in milliseconds and search inside **Word (`.docx`)**, **Excel (`.xlsx`, `.xls`, `.xlsm`, `.xlsb`, `.ods`)**, **PowerPoint (`.pptx`)**, **PDF**, and **text/code** files as you type. Arabic search automatically normalizes tashkeel (diacritics), tatweel, Alif variants (`أ إ آ → ا`), Alif Maqsura (`ى → ي`), and Ta Marbuta (`ة → ه`).
- **Smart Explorer Tabs & Virtual Smart Scope**
  Combine any mix of folders and individual files across multiple drives into a single **Smart Explorer Tab** to browse and search only your chosen items. Includes native Windows Shell right-click menus, undo, and a fast Rust Copy/Cut/Paste engine with live speed, ETA, and cancel controls.
- **3-Tab Search Studio**
  - **Scope Explorer:** Multi-drive basket picker for building custom search scopes.
  - **Advanced Search:** Visual IF-rule builder with Smart Patterns (Emails, Phone Numbers, Medical/Record IDs, Dates, URLs, Numbers), Before/After context, file type/date/size filters, and Saved Presets.
  - **Advanced Analysis:** Live KPIs, format/category/folder breakdowns, cross-tab comparison, and one-click exports to **HTML Dashboard**, **CSV**, **Markdown**, and **JSON**.
- **Pathway Diagrams, Line Editor & File Tracking Audit**
  Hover **Pathway** on any match for an interactive staircase folder diagram, open zoomable **Pathway Flow** trees (exportable to `.html`), edit matched text/code lines directly, and **Track** critical files or specific lines with live change badges, inline word diffs, and a timestamped **Acknowledge** audit trail.
- **100% Local & Portable Single-File Executable**
  Zero installation and zero external DLLs required. Optional Windows Explorer right-click integration (`Search with SearchRust`), System Tray background indexing, and global toggle shortcut (`Alt + Shift + F`).

---

## Download & Quick Start (Windows 10 / 11)

1. **Download `SearchRust.exe`** from the latest release:
   👉 **[Download SearchRust.exe]([DOWNLOAD_LINK](https://github.com/4drmoon/SearchRust/releases/latest/download/SearchRust.exe)])**
2. **Save it in a regular folder (Important):**
   Place `SearchRust.exe` on your **Desktop** or in a regular folder such as `Documents\SearchRust` or `C:\Tools\SearchRust`.
   > ⚠️ **Do NOT save `SearchRust.exe` inside `C:\Program Files` or `C:\Program Files (x86)`** — those folders are protected by Windows UAC and are not needed for a standalone portable app.
3. **Run `SearchRust.exe`:**
   Double-click `SearchRust.exe` to launch immediately — no installer or extra DLLs needed (uses the Microsoft Edge WebView2 Runtime built into Windows 10/11).
   - If Windows SmartScreen displays a prompt on first launch, click **More info → Run anyway**.
4. **Start Searching:**
   - Filenames across your drives become searchable quickly, while full document content indexing completes smoothly in the background (check the status pill in the bottom-right corner).
   - Your local index and settings are stored safely in `%LOCALAPPDATA%\SearchRust-V4`.
   - Press **`F1`** (or click **`?`** in the top bar) anytime for the built-in Visual Guide and Interactive Tour.

---

## Support & Feedback

Need help, want to report an issue, or have a feature request?
👉 **[Contact Support / Open an Issue]([4drmoon@gmail.com])**

---

<div dir="rtl">

## 🇸🇦 العربية

**SearchRust** هو مستكشف ملفات متكامل لنظام Windows مدمج مع محرك بحث فوري شامل باللغتين **العربية والإنجليزية** في ملف تشغيل واحد مستقل (`SearchRust.exe`) بدون تثبيت أو ملفات DLL خارجية.

### أبرز المميزات
- **واجهة ثنائية متزامنة:** مستكشف ملفات Windows كامل على اليسار مع جدول بحث فوري على اليمين، ومعاينة سريعة للملفات، ووضع داكن وفاتح، ودليل تفاعلي مدمج (`F1`).
- **بحث فوري باللغتين العربية والإنجليزية:** بحث فائق السرعة في أسماء الملفات وداخل محتوى ملفات **Word وExcel وPowerPoint وPDF** والنصوص والأكواد، مع معالجة وتوحيد تلقائي للحروف العربية (التشكيل، التطويل، الألف `أ إ آ ← ا`، الألف المقصورة `ى ← ي`، والتاء المربوطة `ة ← ه`).
- **النطاق الذكي واستوديو البحث:** اجمع أي مجلدات أو ملفات من أقراص مختلفة في تبويب ذكي واحد، واستخدم قواعد البحث المتقدمة والأنماط الذكية وتحليل النتائج وتصديرها إلى `HTML` و`CSV` و`Markdown` و`JSON`.
- **تتبّع الملفات والأسطر وسجل التعديلات:** راقب أي ملف أو سطر مهم مع إشعارات فورية للفروقات النصية وسجل توثيق مؤرّخ (`Acknowledge`)، بالإضافة إلى مخططات مسار الملفات (`Pathway Flow`) ومحرر أسطر مدمج.
- **خصوصية تامة وتشغيل محلي:** جميع الفهارس تُحفظ محلياً على جهازك فقط، مع خيار إضافته إلى قائمة النقر بالزر الأيمن في Windows Explorer والتشغيل في شريط النظام (`Alt + Shift + F`).

### طريقة التحميل والتشغيل (Windows 10 / 11)
1. **حمّل الملف المستقل `SearchRust.exe`** من رابط الإصدارات:
2. **احفظ الملف في مجلد عادي (مهم جداً):**
   ضع `SearchRust.exe` على **سطح المكتب (Desktop)** أو داخل مجلد مستخدم عادي مثل `Documents\SearchRust`.
   > ⚠️ **لا تضع الملف داخل مجلد `Program Files` أو `Program Files (x86)`** لتجنب قيود صلاحيات نظام Windows.
3. **شغّل التطبيق مباشرة:**
   انقر نقراً مزدوجاً على `SearchRust.exe` للبدء فوراً بدون أي تثبيت. إذا ظهرت رسالة Windows SmartScreen عند التشغيل الأول، اختر **More info** ثم **Run anyway**.
4. **الدليل والدعم:**
   اضغط **`F1`** داخل التطبيق لفتح الدليل المرئي والجولة التفاعلية، وللمساعدة أو التواصل:

</div>

---

## License & Copyright

**Copyright © 2027 Dr.Mohammed Mugahed (4drmoon). All rights reserved.**

This software is proprietary. No part of this application may be copied, modified, redistributed, reverse-engineered, or resold without explicit prior written permission from the copyright holder.

