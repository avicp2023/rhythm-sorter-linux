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
קוד רכיב המיון נמצא כאן, אך מנוע Rhythm וקובצי המודל נשלפים ממאגר חיצוני הנעול ל־commit `13f7f3ec0ceb01ff34446a09988cf852492ca230`. המאגר החיצוני אינו נגיש כרגע לבנייה אנונימית. לכן חבילת v1.0.1 שב־Releases היא החבילה האחרונה שנבנתה בהצלחה בעבר והועתקה ללא שינוי; היא נבדקה מול טביעת SHA-256 המקורית.

## English
A small Linux desktop application that scans a music folder, analyzes tracks with the Rhythm audio-analysis engine, and **copies** them into mood folders. Original files are not moved or changed.

### Use
1. Choose a source folder containing audio files.
2. Choose a separate destination folder.
3. Click **מיין מוזיקה** (Sort Music).
4. The app creates mood folders such as רגוע, קצבי, שמח, מרגש, ריכוז, אימון and לילה. Tracks that cannot be analyzed are copied to לא נותח.

Existing destination files are never overwritten. A unique filename is used when a name already exists.

### Build
The sorter component is in this repository. The Rhythm engine and model assets are fetched from an upstream repository pinned to commit `13f7f3ec0ceb01ff34446a09988cf852492ca230`, but that upstream repository is currently unavailable for anonymous checkout. The v1.0.1 package on Releases is the last previously successful build, republished unchanged and checked against its original SHA-256 digest.
