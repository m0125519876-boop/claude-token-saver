# claude-token-saver

A small Claude skill that saves tokens by renewing long conversation threads with a compact handoff summary.

## What it does
When a thread gets long (about 150 messages, context compacted twice, or it feels slow or confused), the skill tells Claude to:
1. Skim the old thread.
2. Summarize it by headings only (done, waiting for review, waiting for the user, scheduled).
3. Open a new thread with the same title, the summary and the standing rules.
4. Archive the old thread and tell you in one line.
5. Save the renewal to memory.

It also adds a few general habits: don't re-read big files, read only the parts you need, keep summaries short.

## Install
Copy the `token-saver` folder into your skills folder (for example `~/.claude/skills/token-saver/`) or upload `SKILL.md` as a custom skill.

## License
MIT

---

# claude-token-saver (بالعربية)

مهارة صغيرة لـ Claude توفّر التوكن بتجديد الخيوط الطويلة بملخص مختصر.

## ماذا تفعل
عندما يطول الخيط (نحو 150 رسالة، أو ضغط السياق مرتين، أو بطء/ارتباك) تُوجّه Claude إلى:
1. قراءة الخيط القديم باختصار.
2. تلخيصه بالعناوين فقط (المنشور، ما ينتظر الفحص، ما ينتظر كلمتك، المجدول).
3. فتح خيط جديد بنفس العنوان مع الملخص والقواعد الدائمة.
4. أرشفة الخيط القديم وإبلاغك بسطر واحد.
5. حفظ التجديد في الذاكرة.

وتضيف نصائح عامة: لا تعد قراءة الملفات الكبيرة، اقرأ الأجزاء المطلوبة فقط، اجعل الملخصات قصيرة.

## التثبيت
انسخ مجلد `token-saver` إلى مجلد المهارات (مثل `~/.claude/skills/token-saver/`) أو ارفع `SKILL.md` كمهارة مخصصة.

## الترخيص
MIT
