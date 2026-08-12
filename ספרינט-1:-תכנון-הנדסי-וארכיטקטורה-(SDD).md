<div dir="rtl">

# ספרינט 1: תכנון הנדסי וארכיטקטורה (SDD)

## 1. תכנון מסד הנתונים (MongoDB Schema - מודל User)
הטבלה תשמור את כל פרטי המשתמש, כולל ניהול הרשאות וסטטוס הרשמה.

* username (String, Required) - שם מלא.

* idNumber (String, Required, Unique) - תעודת זהות.

* phone (String, Required) - מספר טלפון.

* email (String, Required, Unique) - דואר אלקטרוני.

* address (String, Required) - כתובת מגורים.

* password (String, Required) - סיסמה (תישמר מוצפנת באמצעות bcrypt).

* role (String, Enum) - הרשאת המשתמש. ערכים אפשריים: ['student', 'rabbi', 'senior_management']. (ברירת מחדל: student).

* classId (ObjectId, Optional) - מזהה כיתה/שיעור (רלוונטי לתלמיד ולרב כיתה, כדי להגביל גישה).

* status (String, Enum) - סטטוס החשבון. ערכים: ['pending_email_verification', 'pending_admin_approval', 'active'].

* createdAt (Date) - תאריך ושעת הרשמה (לצורך חישוב זמני התפוגה של האימות).

* verificationToken (String) - טוקן זמני לאימות מייל.

* resetPasswordToken (String) / resetPasswordExpires (Date) - שדות לניהול תהליך שכחתי סיסמה.



</div>