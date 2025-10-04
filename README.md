پروژه لیست ساده (PHP / MySQL)

این پروژه یک لیست ساده آیتم‌ها با PHP و MySQL است که امکان افزودن، مشاهده و حذف آیتم‌ها را فراهم می‌کند.

نحوه کار

افزودن آیتم: متن آیتم را در فرم وارد و ثبت می‌کنیم.

نمایش لیست: ۱۰ آیتم آخر همراه با تاریخ ثبت نمایش داده می‌شوند.

تعداد کل آیتم‌ها: زیر لیست نشان داده می‌شود.

حذف آیتم‌ها (اختیاری): با کلیک روی لینک حذف، آیتم از جدول پاک می‌شود.

دیتابیس و جدول

دیتابیس my_list را بسازید:
<!-- CREATE DATABASE my_list; -->
جدول items_aaz را داخل دیتابیس بسازید:
<!-- CREATE TABLE `items_aaz` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `title` VARCHAR(120) NOT NULL,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4; -->

فایل‌های پروژه

db_aaz.php: اتصال به دیتابیس با mysqli

index.php: فرم افزودن آیتم، نمایش ۱۰ آیتم آخر، نمایش تعداد کل و حذف آیتم‌ها

نحوه اجرا

XAMPP را روشن کنید (Apache + MySQL).

دیتابیس و جدول را بسازید.

پوشه پروژه را داخل htdocs قرار دهید.

مرورگر را باز کرده و آدرس زیر را وارد کنید:
http://localhost/catalog-aaz/
