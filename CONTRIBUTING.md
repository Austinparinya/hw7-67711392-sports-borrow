# 🤝 Contribution Guidelines

## 📝 Naming Conventions
- **Variables**: ใช้ `camelCase` (เช่น `$userData`, `$isAvailable`)
- **Functions**: ใช้ `snake_case` (เช่น `get_user_info()`)
- **Database Fields**: ใช้ `snake_case` (เช่น `created_at`)
- **CSS Classes**: ใช้ Tailwind Utility First

## 🚀 Git Commit Messages
- `feat:` เพิ่มฟีเจอร์ใหม่
- `fix:` แก้ไข Bug
- `docs:` แก้ไขเอกสาร
- `style:` แก้ไขความสวยงาม (ไม่กระทบ Logic)

## 🔒 Security Standards
- ใช้ **Prepared Statements (PDO)** ทุกครั้งที่ Query
- ข้อมูลที่ส่งกลับจาก API ต้องเป็น **JSON** เท่านั้น
- ใช้ `password_hash()` สำหรับรหัสผ่าน
