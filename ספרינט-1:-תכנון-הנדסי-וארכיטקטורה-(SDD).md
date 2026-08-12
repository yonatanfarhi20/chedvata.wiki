<div dir="rtl">

# ספרינט 1: תכנון הנדסי וארכיטקטורה (SDD)

## 1. תכנון מסד הנתונים (MongoDB Schema - מודל User)
הטבלה תשמור את כל פרטי המשתמש, כולל ניהול הרשאות וסטטוס הרשמה.

* firstName (String, Required) - שם פרטי.

* lastName (String, Required) - שם משפחה.

* idNumber (String, Required, Unique) - תעודת זהות.

* phone (String, Required) - מספר טלפון.

* email (String, Required, Unique) - דואר אלקטרוני.

* address (String, Required) - כתובת מגורים.

* password (String, Required) - סיסמה (תישמר מוצפנת באמצעות bcrypt).

* role (String, Enum) - הרשאת המשתמש. ערכים אפשריים: ['student', 'rabbi', 'mashgiach', 'rosh_yeshiva']. (ברירת מחדל: student).

* classId (ObjectId, Optional) - מזהה כיתה/שיעור (רלוונטי לתלמיד ולרב כיתה, כדי להגביל גישה).

* status (String, Enum) - סטטוס החשבון. ערכים: ['pending_email_verification', 'pending_admin_approval', 'active'].

* createdAt (Date) - תאריך ושעת הרשמה (לצורך חישוב זמני התפוגה של האימות).

* verificationToken (String) - טוקן זמני לאימות מייל.

* resetPasswordToken (String) / resetPasswordExpires (Date) - שדות לניהול תהליך שכחתי סיסמה.

## 2. ממשק התקשורת (API Endpoints)
כל הראוטים יחזירו תשובות בפורמט JSON ויכללו טיפול בשגיאות (קוד 400/500).

* התחברות והרשמה:

  * POST /api/auth/register - מקבל את שדות ההרשמה, יוצר משתמש בסטטוס pending_email_verification, שולח מייל עם קישור אימות.

  * GET /api/auth/verify-email/:token - מאמת את המייל, מעביר את הסטטוס ל-pending_admin_approval.

  * POST /api/auth/login - מקבל מייל וסיסמה. מוודא סטטוס active. מחזיר אסימון גישה (JWT Token).

* שחזור סיסמה:

  * POST /api/auth/forgot-password - מקבל מייל, מייצר טוקן זמני ושולח למייל.

  * POST /api/auth/reset-password/:token - מקבל סיסמה חדשה ומעדכן במסד הנתונים.

* ניהול משתמשים (דורש הרשאת senior_management):

  * GET /api/admin/users/pending - מחזיר רשימה של כל התלמידים בסטטוס pending_admin_approval.

  * PUT /api/admin/users/:id/approve - מעביר סטטוס ל-active ושולח מייל אישור לתלמיד.

  * DELETE /api/admin/users/:id/reject - מוחק את המשתמש ושולח מייל דחייה.

## 3. משימות מתוזמנות ברקע (Cron Jobs)
יופעלו בשרת (Node.js) תהליכים אוטומטיים לשמירה על נקיון מסד הנתונים:

* מנקה אימותי מייל (ירוץ פעם בשעה):

  * יאתר משתמשים בסטטוס pending_email_verification שדה ה-createdAt שלהם קטן מהזמן הנוכחי פחות 12 שעות.

  * פעולה: מחיקת הרשומה משליחת מייל: "זמן אימות החשבון פג".

* מנקה ממתינים להנהלה (ירוץ פעם ביום בחצות):

  * יאתר משתמשים בסטטוס pending_admin_approval שדה ה-createdAt שלהם קטן מהזמן הנוכחי פחות 7 ימים.

  * פעולה: מחיקת הרשומה ושליחת מייל: "בקשת ההרשמה פגה כיוון שלא אושרה בזמן".

## 4. אבטחה (Security)

* אימות יתבצע באמצעות JWT (JSON Web Tokens) - הטוקן יכיל את ה-ID וה-role של המשתמש.

* מידלוור (Middleware) יבדוק בכל בקשה מוגנת גם את תקינות הטוקן וגם את ה-role (כדי למנוע מתלמיד לגשת לנתיב של רב, או מרב לגשת לנתיב של הנהלה בכירה).


</div>