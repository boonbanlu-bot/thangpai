# ทางไป – โปรเจกต์สร้าง APK (Capacitor + GitHub Actions)

1. สร้าง repo ใหม่บน GitHub (เช่น `thangpai`) แล้วอัปโหลด **ทุกไฟล์รวมโฟลเดอร์ซ่อน `.github`** ขึ้นไปที่ branch `main`
   (ผ่านเว็บ: Add file → Upload files, หรือ `git init && git add . && git commit -m init && git push`)
2. เปิดแท็บ **Actions** → workflow "Build APK" จะรันเอง (หรือกด Run workflow)
3. รอ ~5-10 นาที เปิดรันที่เสร็จแล้ว → ส่วน **Artifacts** → ดาวน์โหลด `thangpai-apk` (zip) → แตกได้ `app-debug.apk`
4. ส่งไฟล์เข้ามือถือ เปิดเพื่อติดตั้ง (อนุญาต "ติดตั้งจากแหล่งที่ไม่รู้จัก") แล้วอนุญาตตำแหน่ง GPS

แก้โค้ดที่ `www/index.html` แล้ว push ใหม่ → ได้ APK ใหม่อัตโนมัติ
หมายเหตุ: เป็น debug APK ใช้ติดตั้งเองได้ ถ้าจะขึ้น Play Store ต้อง build release + เซ็นคีย์

## หมายเหตุการใช้งาน
- GPS ใช้ผ่าน WebView: เมื่อล็อกหน้าจอ GPS จะหยุดทำงาน ระหว่างนำทางแอปจะกันหน้าจอดับให้ (wake lock) แต่ถ้าล็อกเอง การนำทางจะหยุด
- การแชร์/บันทึกไฟล์ GPX ในแอป APK ใช้ปลั๊กอิน @capacitor/share + @capacitor/filesystem (เมนูแชร์ของ Android → เลือก Dropbox ได้)
- ป้ายจำกัดความเร็วดึงจาก OSM ทีละถนนใกล้ตำแหน่ง อาจไม่ตรงบนถนนที่ไม่มีข้อมูล หรือตรงจุดตัดถนน
