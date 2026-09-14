<div dir='rtl'>

# צד שרת ומסד נתונים - מודול חופשות

מסמך זה מתעד את הסכמות ב-MongoDB ואת נתיבי ה-API ב-Express שיפותחו בספרינט הנוכחי.

## 1. מודלים נתונים (Mongoose Schemas)

**מודל Vacation (חדש):**
* `studentId`: (ObjectId, Ref: 'User') - מזהה התלמיד.
* `startDate`: (Date) - תאריך תחילת החופשה.
* `endDate`: (Date) - תאריך סיום.
* `status`: (String, Enum: ['Pending', 'Approved', 'Rejected']) - סטטוס ברירת מחדל 'Pending'.
* `createdByAdmin`: (Boolean) - מציין האם החופשה הוזנה ישירות על ידי מנהל (לצורך מעקב).

**מודל SystemSettings (חדש / עדכון קריאתי):**
* `defaultVacationDays`: (Number) - ברירת מחדל 11. (ניתן גם לשמור כמשתנה סביבה או במסמך הגדרות יחיד ב-DB).

## 2. לוגיקה עסקית - Endpoints (Express)

### נתיבי תלמיד (Student Routes)
* `POST /api/vacations/request`
  * **לוגיקה:** מקבל תאריכים. בודק מול מסד הנתונים כמה ימים אושרו לתלמיד השנה. אם בקשת הימים + הימים שכבר אושרו גדולה מהמכסה המותרת, מחזיר שגיאה (400 Bad Request) והבקשה נדחית אוטומטית. אם תקין, יוצר רשומה עם סטטוס Pending.
* `GET /api/vacations/my-requests`
  * **לוגיקה:** מחזיר את כל החופשות של התלמיד (לפי ה-Token שלו), כולל חישוב של ימים שנוצלו וימים שנותרו.

### נתיבי הנהלה (Manager Routes - Middleware Auth: Rosh Yeshiva / Mashgiach)
* `GET /api/vacations/all`
  * **לוגיקה:** שולף את כל הבקשות במערכת (מאושרות, ממתינות).
* `PUT /api/vacations/:id/status`
  * **לוגיקה:** עדכון סטטוס בקשה (אישור או דחייה).
* `POST /api/vacations/admin-create`
  * **לוגיקה:** הזנת חופשה יזומה לתלמיד. מקבל בנוסף משתנה ב-Body (למשל `overrideLimit: true`) שאם הוא מועבר, השרת מאפשר חריגה ממכסת הימים, אחרת מחזיר שגיאה להתראה בצד הלקוח.
* `PUT /api/settings/vacations`
  * **לוגיקה:** עדכון מספר ימי החופשה הגלובליים במערכת (משנה את ברירת המחדל מ-11).

</div>