# Rhythm Sorter Linux

## בעברית
יישום שולחני קטן ל־Linux שסורק תיקיית מוזיקה, מנתח את הרצועות באמצעות מנוע Rhythm ומעתיק אותן לתיקיות לפי האווירה. הקבצים המקוריים אינם מועברים או משתנים.

### שימוש
1. בחרו תיקיית מקור ובה קובצי מוזיקה.
2. בחרו תיקיית יעד נפרדת.
3. לחצו על **מיין מוזיקה**.
4. התוכנה תיצור תיקיות כגון רגוע, קצבי, שמח, מרגש, ריכוז, אימון ולילה. קבצים שלא ניתן לנתח יועתקו אל לא נותח.

קובץ קיים אינו נדרס. כאשר יש שם כפול, נוצר שם חלופי.

### בנייה
תהליך GitHub Actions משתמש במנוע Rhythm הנעול ל־commit `13f7f3ec0ceb01ff34446a09988cf852492ca230`, מוסיף את מנתח השמע ואת קובצי המודל, מריץ בדיקות ובונה חבילת Debian עצמאית למערכת Linux x86-64.

תוצר צפוי: `rhythm-sorter_1.0.1-1_amd64.deb`.

## English
A small Linux desktop application that scans a music folder, analyzes tracks with the Rhythm audio-analysis engine, and **copies** them into mood folders. Original files are not moved or changed.

### Use
1. Choose a source folder containing audio files.
2. Choose a separate destination folder.
3. Click **מיין מוזיקה** (Sort Music).
4. The app creates mood folders such as רגוע, קצבי, שמח, מרגש, ריכוז, אימון and לילה. Tracks that cannot be analyzed are copied to לא נותח.

Existing destination files are never overwritten. A unique filename is used when a name already exists.

### Build
The GitHub Actions workflow pins the Rhythm engine source to commit `13f7f3ec0ceb01ff34446a09988cf852492ca230`, supplies its analyzer and models to this module, runs engine tests, and creates a self-contained Debian package for x86-64 Linux.

Expected output: `rhythm-sorter_1.0.1-1_amd64.deb`.
