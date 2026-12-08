# Technix Ar

## معلومات الموقع 
1. تم إنشاء هذا الموقع بتاريخ 8/12/2026 بمساعدة clude 
2. اضغط Add file ثم Create new file.
3. اكتب اسم الملف بحروف إنجليزية وشرطات، مثل: `ssh-for-beginners.md`
4. الصق محتوى `ARTICLE-TEMPLATE.md` واكتب مقالك.
5. اضغط Commit changes. يظهر المقال على الموقع خلال دقيقة تقريباً.

## تعديل أو حذف مقال
افتح ملفه واضغط أيقونة القلم للتعديل، أو أيقونة النقاط الثلاث ثم Delete file للحذف.

## إخفاء مقال دون حذفه
ضع `draft: true` في أعلاه.

## الصور
ضع الصورة داخل مجلد `public/images/` ثم اكتب في المقال: `![وصف](/images/name.png)`

## إعدادات Cloudflare Pages
- Framework preset: Astro
- Build command: `npm run build`
- Build output directory: `dist`
- إن فشل البناء، أضف متغيراً في Settings ثم Variables: `NODE_VERSION` = `22`
