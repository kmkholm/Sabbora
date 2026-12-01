<div align="center">

<img src="docs/logo.png" width="72" alt="Sabbora logo">

# Sabbora · سبّورة

**Classroom screen sharing and control for computer labs: share your screen or just your PowerPoint, watch every student, lock, message, send files, collect assignments. Students can also join from any phone browser by scanning a QR code, and your own phone becomes a slide remote. Arabic and English, offline, zero setup.**

[Download v1.4](https://github.com/kmkholm/Sabbora/releases/latest) · [العربية](#العربية) · MIT licence

<img src="docs/screenshots/teacher_en_modern.png" alt="Sabbora teacher console" width="900">

</div>

## Why Sabbora

Lab tools such as Veyon are powerful, but you have to set them up first: key pairs, a list of computers, and a background service on every PC. Sabbora needs none of that:

- **Two standalone `.exe` files.** One is for the teacher, one for the students. Nothing to install, no Python, no internet; the PCs only need to be on the same LAN.
- **Students find the teacher automatically** and join with a 4-digit class code.
- **Arabic and English.** One click switches the language, and the layout flips between right-to-left and left-to-right.

## Features

| Area | What you get |
|---|---|
| **Phones** | Students join from **any phone or browser** by scanning a QR code: no app, Android, iPhone, tablets and Chromebooks. They see the lecture, raise a hand, ask, vote, see the timer, and submit files or camera photos. **Your phone becomes a remote** (private PIN): next/previous slide, black screen, start/stop sharing, lock, timer, random pick, live hands and questions, and **take a photo and show it to the class** like a document camera |
| **Share** | **Whole screen**, **one window** (students see only that window even when others cover it), or **PowerPoint auto-follow**: the slide show while it runs (F5), otherwise the PowerPoint window. Three viewing modes: locked full screen (students only watch), a window, or **follow along** (your screen in a side panel that stays on top while students open the same programs and repeat each step on their own PC), freeze, laser pointer, 5 quality presets, multi-monitor, a console hidden from the broadcast, and a floating control bar |
| **Watch** | Live thumbnails of every student, plus the program each student is using right now. Double-click for a high-resolution live view and **remote control** (mouse and keyboard). Show one student's screen to the whole class |
| **Control** | Lock screens (keyboard blocked), message, open website, run program, close program, send files (up to 100 GB, streamed from disk; students' free space is checked first), shut down / restart / log off, Wake-on-LAN, disconnect |
| **Teach** | Pen and highlighter over any program (students see the ink), white/green whiteboard, countdown timer on student PCs, random student picker, quick polls with live results, text to the students' clipboard |
| **Collect** | "Collect assignment": students submit files (up to 100 GB), which are saved per course and date. Raised hands and student questions appear live |
| **Admin** | Attendance CSV with minutes present, snapshots of all screens, a saved room roster, auto-reconnect, lab autostart (`--auto`) and `--selftest` |
| **Look** | Material Design icons and three themes: Modern, Classic green and Dark |

<p align="center"><img src="docs/screenshots/phones_en.png" alt="Phones and browsers: QR codes" width="620"></p>

<p align="center">
<img src="docs/screenshots/teacher_en_dark.png" alt="Dark theme" width="620">
<img src="docs/screenshots/student_en_modern.png" alt="Student app" width="250">
</p>

## Quick start

1. **Teacher PC:** run `SabboraTeacher.exe`. The top bar shows the **class code** and the **teacher address**.
2. **Student PCs:** run `SabboraStudent.exe`, type a name, pick the lecture (found automatically), type the code and click **Join lecture**.
3. On first run, allow the app through Windows Firewall, or run `Firewall_Teacher.cmd` / `Firewall_Student.cmd` once as administrator.

Presenting PowerPoint: set **Share → PowerPoint — follows the slide show**, then **Share my screen**.

Lab autostart:

```
SabboraStudent.exe --auto --code 4821 --name "PC-01"
```

Check a PC: `SabboraStudent.exe --selftest` writes PASS or FAIL to `%LOCALAPPDATA%\Sabbora\selftest_student.txt`.

## Requirements

- Windows 10 or 11 (64-bit).
- Network ports: TCP 47000 (class connection), TCP 47080 (phone/browser page) and UDP 47001 (auto-discovery).
- Students are always told, in the window and the tray icon, that the teacher can see their screen while connected.
- Ctrl+Alt+Del is never blocked.

## Build from source

```
pip install -r requirements.txt
python run_teacher.py          # or run_student.py
python -m pytest tests -q      # 42 tests: every feature, phones and remote included, in live sessions
Build_EXE.cmd                  # dist\SabboraTeacher.exe and dist\SabboraStudent.exe
```

The project is about 5,900 lines (Python plus two built-in web pages): PyQt5, QtWebSockets and Pillow. Frames use a latest-frame-wins JPEG stream with acknowledgements, so a slow PC never slows the others, and unchanged screens are not resent.

| Path | Contents |
|---|---|
| `sabbora/common.py` | Protocol, capture (screen and window), input, language, themes |
| `sabbora/teacher.py`, `sabbora/teacher_tools.py` | Teacher console, pen overlay, window picker |
| `sabbora/student.py` | Student agent |
| `sabbora/icons.py` | Themed icons |
| `sabbora/webserver.py`, `sabbora/webpages.py`, `sabbora/qr.py` | Phone/browser student page, teacher remote, built-in QR encoder |

---

<div dir="rtl">

## العربية

**سبّورة** برنامج لإدارة قاعات الحاسوب. يبث شاشة المحاضر، أو عرض PowerPoint وحده، إلى أجهزة الطلاب، ويعرض كل شاشات الطلاب أمام المحاضر مع تحكم كامل. يعمل بلا إنترنت وبلا تثبيت وبلا أي إعداد.

<p align="center"><img src="docs/screenshots/teacher_ar_modern.png" alt="لوحة المحاضر بالعربية" width="900"></p>

### التشغيل

1. **جهاز المحاضر:** شغّل `SabboraTeacher.exe`. يظهر في الأعلى **رمز الصف** و**عنوان المحاضر**.
2. **أجهزة الطلاب:** شغّل `SabboraStudent.exe`. يكتب الطالب اسمه، ويختار المحاضرة التي تظهر تلقائيًا، ثم يكتب الرمز ويضغط «دخول المحاضرة».
3. عند أول تشغيل اسمح للبرنامج في جدار الحماية، أو شغّل `Firewall_Teacher.cmd` و`Firewall_Student.cmd` مرة واحدة.

**عرض PowerPoint:** من «مصدر البث» اختر «PowerPoint — يتبع العرض تلقائيًا» ثم اضغط «بث شاشتي». يرى الطلاب الشرائح فقط.

### الميزات

- **الهواتف:** يدخل الطلاب من أي هاتف أو متصفح بمسح رمز QR، بلا تثبيت أي تطبيق.
  - ويصبح هاتفك جهاز تحكم: يقلّب الشرائح ويتحكم بالبث والقفل والمؤقت.
  - ومنه «صوّر واعرض على الصف»، فتظهر الصورة على كل الأجهزة.
- **البث:** يمكنك بث الشاشة كاملة، أو نافذة واحدة، أو PowerPoint تلقائيًا.
  - طريقة العرض عند الطالب: ملء الشاشة مقفلًا (يشاهد فقط)، أو نافذة، أو «تطبيق مع المحاضر»: شاشتك في لوحة جانبية فوق كل النوافذ، والطالب يفتح البرامج ويطبّق الخطوات على جهازه في الوقت نفسه.
  - تتوفر أيضًا خيارات تجميد الصورة، ومؤشر ليزر، وخمسة مستويات للجودة.
- **المراقبة:** صورة حية لكل طالب مع اسم البرنامج المفتوح عنده.
  - تشاهد أي طالب بدقة عالية وتتحكم بجهازه عن بعد.
  - تستطيع عرض شاشة أي طالب على الصف كله.
- **التحكم:** القفل، والرسائل، وفتح المواقع، وتشغيل البرامج وإغلاقها، وإرسال الملفات حتى 100 غيغابايت، والطاقة، وتشغيل الأجهزة عن بعد (Wake-on-LAN).
- **أدوات الشرح:** قلم وتظليل فوق أي برنامج، وسبورة بيضاء أو خضراء، ومؤقت تنازلي، واختيار طالب عشوائي، وتصويت سريع، وإرسال نص إلى حافظة الطلاب.
- **الواجبات:** «طلب تسليم واجب»، وتُحفظ التسليمات حسب المقرر والتاريخ. ويستطيع الطلاب رفع أيديهم وإرسال أسئلة.
- **الإدارة:** كشف حضور CSV فيه مدة الحضور، ولقطات لكل الشاشات، وعودة تلقائية للاتصال، وتشغيل تلقائي في المختبر.
- **المظهر:** العربية والإنجليزية، وأيقونات احترافية، وثلاثة أنماط ألوان.

### الخصوصية والشفافية

يرى الطالب دائمًا تنبيهًا بأن المحاضر يستطيع رؤية شاشته أثناء الاتصال، ولا يُحجب Ctrl+Alt+Del أبدًا.

</div>

---

**Developed by Dr. Mohammed Tawfik** · kmkhol01@gmail.com · ORCID [0009-0004-7622-5991](https://orcid.org/0009-0004-7622-5991)
