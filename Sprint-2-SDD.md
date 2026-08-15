<div dir="rtl">

# ספרינט 2: תכנון הנדסי וארכיטקטורה (SDD) - ממשק ניהול מרכזי

## 1. הרחבת מסד הנתונים (MongoDB Schemas)
בספרינט זה נבנה קולקציות חדשות המתממשקות למודל ה-User הקיים מספרינט 1 באמצעות קישור מזהים (ObjectId Reference). כך נשמרת המודולריות של המערכת ולא נפגעת תשתית ההזדהות הקיימת.

### מודל נוכחות (Attendance)
ניהול נוכחות תפילה ושיעורים.  
* studentId (ObjectId, Ref: 'User', Required) - מזהה התלמיד.
* date (Date, Required) - תאריך הדיווח.
* activityType (String, Enum) - סוג הפעילות: ['lesson', 'prayer'].
* status (String, Enum) - מצב נוכחות: ['present', 'absent', 'late', 'on_leave'].
* reportedBy (ObjectId, Ref: 'User') - מזהה איש הצוות שדיווח.

### מודל חופשות (Leave)
מעקב וניהול דינמי אחר חופשות התלמיד.  
* studentId (ObjectId, Ref: 'User', Required) - מזהה התלמיד.
* startDate (Date, Required) - תאריך תחילת חופשה.
* endDate (Date, Required) - תאריך סיום חופשה.
* reason (String) - סיבת החופשה או הערת הנהלה.
* addedByAdmin (Boolean, Default: true) - מציין שהחופשה הוזנה באופן יזום על ידי המנהל.  

###  מודל הודעות (Message)
מאפשר תקשורת ממוקדת וישירה.  
* senderId (ObjectId, Ref: 'User', Required) - מזהה השולח (מנהל/רב).
* recipientId (ObjectId, Ref: 'User', Optional) - מזהה הנמען (תלמיד בודד).
* classId (ObjectId, Optional) - תמיכה בשליחת הודעה קולקטיבית לשיעור שלם.
* subject (String, Required) - נושא ההודעה.
* content (String, Required) - תוכן ההודעה.
* isRead (Boolean, Default: false) - חיווי קריאה לתיבת הדואר של התלמיד.  

### מודל הפקדת טלפונים (Phone Deposit Log)
תיעוד ושמירת היסטוריית הפקדות יומיות ולא רק החלפת סטטוס זמני.
* studentId (ObjectId, Ref: 'User', Required) - מזהה התלמיד.
* date (Date, Required) - תאריך ההפקדה (מנורמל ללא שעות כדי לאפשר חיפוש יומי נוח).
* isDeposited (Boolean, Default: false) - מצב ההפקדה הנוכחי.
* depositTime (Date) - חותמת זמן מדויקת (Timestamp) של רגע ההפקדה בפועל.
* reportedBy (ObjectId, Ref: 'User') - המנהל שתיעד את ההפקדה (לצורכי בקרה).


## 2. ממשק התקשורת (API Endpoints)
כל הראוטים המפורטים כאן יעטפו ב-Middleware של ספרינט 1 (אימות JWT ובדיקת הרשאות תפקיד, כגון rabbi, mashgiach).
* ניהול נוכחות:
  * POST /api/admin/attendance - קבלת מערך נתונים מהקליינט (Bulk Save) כדי לשמור נוכחות לכיתה שלמה בבקשה אחת.
  * GET /api/admin/attendance - שליפת נתוני נוכחות לפי תאריך מבוקש וסוג הפעילות.
* הפקדת טלפונים:
  * POST /api/admin/phones/deposit - עדכון סטטוס הפקדה לתלמיד ספציפי (Toggle).
  * GET /api/admin/phones/status - שליפת תמונת המצב היומית להצגת התרעות חכמות בממשק הניהול. 
* חופשות ותקשורת:
  *  POST /api/admin/leaves - הוספת ימי חופשה יזומים. הקונטרולר ייצר גם רשומת הודעה (Message) באופן אוטומטי שתישלח ותייצר התראה אצל התלמיד.  
  * POST /api/admin/messages - יצירת הודעה חדשה ושליחתה לערוץ התקשורת של התלמיד.  
* חיפוש תלמידים וטיפול בשגיאות (Edge Cases):
  * GET /api/admin/users/search?name={query} - הראוט יבדוק האם המשתמש קיים במסד הנתונים:\
    * נמצא: יחזיר את פרטי המשתמש.
    * לא נמצא: במקום להחזיר שגיאת שרת או רשימה ריקה, יחזיר השרת אובייקט JSON מדויק עם קוד 404: { error: "תלמיד זה אינו מופיע במערכת" }, אשר יוצג למנהל במסך.  



## 3. ארכיטקטורה ולוגיקה עסקית (Business Logic)
* חישובי רקע להתרעות: בלוגיקת השרת של שליפת נתוני הטלפונים, תופעל פונקציית עזר (Helper) שתשווה בין השעה הנוכחית לבין שעת יעד ההפקדה שהוגדרה בישיבה. במידה ו-isDeposited עומד על false והשעה עברה, יתווסף לתשובה דגל (Flag) להדלקת התרעה חזותית אצל המנהל.
* אבטחה מפני מחיקת נתונים: כדי לעמוד בדרישה של מניעת מחיקה בטעות, כל בקשת מחיקה של נתונים (למשל מחיקת חופשה או היעדרות) לראוט מסוג DELETE, תחייב צירוף פרמטר מפורש confirm=true (שיישלח רק לאחר אישור אקטיבי של המנהל בחלונית הקופצת). ללא הפרמטר, השרת ידחה את הבקשה.  

</div>