# Rhythm Sorter Linux

כלי שולחני בעברית ל־Linux שמנתח קובצי מוזיקה מקומיים ומעתיק כל שיר לתיקיית אווירה מתאימה. קובצי המקור אינם מועברים, נמחקים או משתנים.

## בעברית

### מה התוכנה עושה?
התוכנה סורקת תיקיית מוזיקה, מנתחת את רצועות השמע באמצעות מנוע Rhythm, ומעתיקה כל קובץ לתיקייה אחת לפי האווירה שהמערכת זיהתה.

תיקיות האווירה כוללות בין היתר: **רגוע**, **קצבי**, **שמח**, **מרגש**, **ריכוז**, **אימון** ו־**לילה**. קבצים שלא ניתן לנתח מועתקים לתיקיית **לא נותח**.

### כלל המיון
אם שיר מתאים לכמה קטגוריות וביניהן **קצבי**, הוא יועבר לקטגוריה קצבי בלבד. אחרת נבחרת הקטגוריה בעלת עוצמת ההתאמה הגבוהה ביותר. כל שיר מועתק לתיקייה אחת בלבד.

### שמירה על הקבצים
- בוחרים תיקיית מקור ותיקיית יעד נפרדת.
- התוכנה מעתיקה קבצים ואינה מעבירה או משנה את קובצי המקור.
- קובץ שכבר קיים בתיקיית היעד לעולם אינו נדרס; במקרה של שם כפול נוצר שם קובץ חלופי.
- אם תיקיות המקור והיעד חופפות, התוכנה לא מתחילה את המיון.

### הורדה והתקנה
1. היכנסו לעמוד [Releases](https://github.com/avicp2023/rhythm-sorter-linux/releases).
2. הורידו את קובץ ה־`.deb` העדכני למערכת Linux של 64 סיביות (x86-64).
3. התקינו את החבילה, למשל בלחיצה כפולה דרך מנהל התוכנות או באמצעות:
   ```bash
   sudo apt install ./rhythm-sorter_1.0.1-1_amd64.deb
   ```
4. הפעילו את **Rhythm Sorter** מתפריט היישומים.

החבילה כוללת סביבת Java, ולכן אין צורך להתקין Java בנפרד.

### בנייה מקוד המקור
GitHub Actions בונה חבילת Debian באופן אוטומטי. תהליך הבנייה משתמש במנוע Rhythm ובקובצי המודל מהגרסה המקורית הנעולה ל־commit מסוים, מריץ בדיקות ובונה חבילה למערכת Linux x86-64. פרטי רישיונות ורכיבי צד שלישי מופיעים בקובץ [NOTICE.md](NOTICE.md).

**הערת רישוי:** לחלק מנכסי המודל יש תנאי רישוי נפרדים, ובפרט CC BY-NC-SA 4.0 שאינו מתיר שימוש מסחרי. יש לעיין בהודעות הרישוי המלאות לפני הפצה או שימוש שאינו אישי.

---

## English

A Hebrew-language desktop utility for Linux. It analyzes local audio files and copies each track into one matching mood folder. Original files are never moved, deleted or modified.

### What it does
The application scans a music folder, analyzes each track with the Rhythm audio-analysis engine, and copies it into a single mood folder.

Mood folders include **רגוע** (calm), **קצבי** (energetic), **שמח** (happy), **מרגש** (emotional), **ריכוז** (focus), **אימון** (workout) and **לילה** (night). Tracks that cannot be analyzed are copied to **לא נותח** (not analyzed).

### Sorting rule
If a track matches multiple categories and **קצבי** is among them, that category takes priority. Otherwise, the strongest matching category is selected. Each track is copied into exactly one folder.

### File safety
- Select separate source and destination folders.
- Files are copied; originals are not moved or changed.
- Existing destination files are never overwritten. A unique alternative filename is created when needed.
- The app refuses to start if the source and destination folders overlap.

### Download and install
1. Open the [Releases](https://github.com/avicp2023/rhythm-sorter-linux/releases) page.
2. Download the latest `.deb` package for 64-bit Linux (x86-64).
3. Install it, for example by double-clicking it in the software manager or running:
   ```bash
   sudo apt install ./rhythm-sorter_1.0.1-1_amd64.deb
   ```
4. Launch **Rhythm Sorter** from the applications menu.

The Debian package bundles a Java runtime, so a separate Java installation is not required.

### Build from source
GitHub Actions builds a Debian package automatically. The workflow uses the Rhythm engine and model assets pinned to a specific upstream commit, runs the engine tests, and packages the Linux x86-64 application. Third-party components and license information are documented in [NOTICE.md](NOTICE.md).

**Licensing note:** Some model assets have separate license terms. In particular, the CC BY-NC-SA 4.0 terms do not permit commercial use. Review the complete upstream notices before redistribution or non-personal use.
