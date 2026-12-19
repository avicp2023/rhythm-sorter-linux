# Rhythm Sorter Linux

כלי שולחני בעברית ל־Linux שמנתח קובצי מוזיקה מקומיים ומעתיק כל שיר לתיקיית אווירה מתאימה. קובצי המקור אינם מועברים, נמחקים או משתנים.

## בעברית

### מה התוכנה עושה?
התוכנה סורקת תיקיית מוזיקה, מנתחת את רצועות השמע באמצעות מנוע Rhythm, ומעתיקה כל קובץ לתיקייה אחת לפי האווירה שזוהתה.

תיקיות האווירה כוללות בין היתר: **רגוע**, **קצבי**, **שמח**, **מרגש**, **ריכוז**, **אימון** ו־**לילה**. קבצים שלא ניתן לנתח מועתקים לתיקיית **לא נותח**.

### כלל המיון
אם שיר מתאים לכמה קטגוריות וביניהן **קצבי**, הוא יועתק לקטגוריה קצבי בלבד. אחרת נבחרת הקטגוריה בעלת עוצמת ההתאמה הגבוהה ביותר. כל שיר מועתק לתיקייה אחת בלבד.

### שמירה על הקבצים
- בוחרים תיקיית מקור ותיקיית יעד נפרדת.
- התוכנה מעתיקה קבצים ואינה מעבירה או משנה את קובצי המקור.
- קובץ קיים בתיקיית היעד אינו נדרס; במקרה של שם כפול נוצר שם קובץ חלופי.
- אם תיקיות המקור והיעד חופפות, התוכנה אינה מתחילה את המיון.

### הורדה והתקנה
1. היכנסו לעמוד [Releases](https://github.com/avicp2023/rhythm-sorter-linux/releases).
2. הורידו את קובץ ה־`.deb` העדכני למערכת Linux של 64 סיביות (x86-64).
3. התקינו את החבילה, למשל בלחיצה כפולה דרך מנהל התוכנות או באמצעות:
   ```bash
   sudo apt install ./rhythm-sorter_1.0.1-1_amd64.deb
   ```
4. הפעילו את **Rhythm Sorter** מתפריט היישומים.

החבילה כוללת סביבת Java, ולכן אין צורך להתקין Java בנפרד.

### מצב הבנייה
הקוד של רכיב המיון נמצא במאגר זה. מנוע Rhythm וקובצי המודל נלקחים ממאגר חיצוני הנעול לגרסה מסוימת. כרגע המאגר החיצוני אינו נגיש לבנייה אנונימית, ולכן לא ניתן לבצע ממנו בנייה חדשה אוטומטית.

עמוד Releases מכיל את חבילת v1.0.1 האחרונה שנבנתה בהצלחה בעבר. החבילה הועתקה ללא שינוי מהפרסום הקודם ונבדקה מול טביעת SHA-256 המקורית. תהליך הפרסום הנוכחי רק מעתיק את החבילה המאומתת; הוא אינו מהווה בנייה חדשה של קוד המקור.

### רישוי
פרטי רכיבי צד שלישי מופיעים בקובץ [NOTICE.md](NOTICE.md). לחלק מנכסי המודל יש תנאי רישוי נפרדים, ובפרט CC BY-NC-SA 4.0 שאינו מתיר שימוש מסחרי. יש לעיין בהודעות הרישוי המלאות לפני הפצה או שימוש שאינו אישי.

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

### Build status
The sorter component's source code is in this repository. The Rhythm engine and model assets are retrieved from a separate upstream repository pinned to a specific revision. That upstream repository is currently unavailable for anonymous checkout, so a fresh automated source build cannot be completed.

The Releases page contains the last previously successful v1.0.1 package. It was copied unchanged from the earlier release and checked against its original SHA-256 digest. The current publishing workflow only republishes this verified package; it does not compile a new binary from source.

### Licensing
Third-party components and license information are documented in [NOTICE.md](NOTICE.md). Some model assets have separate license terms. In particular, the CC BY-NC-SA 4.0 terms do not permit commercial use. Review the complete upstream notices before redistribution or non-personal use.
