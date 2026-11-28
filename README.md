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

## Before and after
**Before:** a thread with 300 messages. Every reply drags the whole history along, Claude re-reads old files, and answers get slower and less accurate.

**After:** a new thread with the same title that starts with a summary of about 10 lines (done, waiting for review, waiting for you, scheduled) plus your standing rules. Same context that matters, a fraction of the tokens.

## Install
Copy the `token-saver` folder into your skills folder (for example `~/.claude/skills/token-saver/`) or upload `SKILL.md` as a custom skill.

## Ask for it manually
You don't have to wait for the automatic trigger. Paste this any time:

```
Renew this thread using the token-saver skill.
```

## Notes
Renewal works best where Claude can open new threads and save memory. Where it can't, Claude will give you the summary to paste into a new conversation yourself.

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

## قبل وبعد
**قبل:** خيط من 300 رسالة. كل ردّ يحمل التاريخ كله، ويعيد Claude قراءة الملفات القديمة، فتبطؤ الإجابات وتقلّ دقتها.

**بعد:** خيط جديد بنفس العنوان يبدأ بملخص من نحو 10 أسطر (المنجز، ما ينتظر الفحص، ما ينتظر كلمتك، المجدول) مع قواعدك الدائمة. نفس السياق المهم بجزء صغير من التوكن.

## التثبيت
انسخ مجلد `token-saver` إلى مجلد المهارات (مثل `~/.claude/skills/token-saver/`) أو ارفع `SKILL.md` كمهارة مخصصة.

## اطلبها يدويًا
لا تحتاج لانتظار التشغيل التلقائي. الصق هذا في أي وقت:

```
جدّد هذا الخيط بمهارة token-saver.
```

## ملاحظة
يعمل التجديد بأفضل صورة حيث يستطيع Claude فتح خيوط جديدة وحفظ الذاكرة. وإن لم يستطع، سيعطيك الملخص لتلصقه في محادثة جديدة بنفسك.

## الترخيص
MIT
