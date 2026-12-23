# Cube Survival – Android APK project

โปรเจกต์นี้นำไฟล์ HTML เกม Cube Survival มาบรรจุเป็นแอป Android ด้วย Capacitor

## สิ่งที่มีในโปรเจกต์
- `www/index.html` — ไฟล์เกมต้นฉบับที่ได้รับจากผู้ใช้
- `package.json` — dependencies ของ Capacitor
- `capacitor.config.json` — ชื่อแอป, App ID และตำแหน่งไฟล์เว็บ
- `.github/workflows/build-apk.yml` — สคริปต์สร้าง APK บน GitHub Actions

## วิธีสร้าง APK โดยใช้ iPad

การคอมไพล์ Android APK ต้องใช้ Android SDK และ Java ซึ่งไม่สามารถทำได้โดยตรงใน iPadOS แบบปกติ โปรเจกต์นี้จึงเตรียม GitHub Actions ไว้ให้สร้าง APK บนเครื่องคลาวด์

1. แตกไฟล์ ZIP นี้
2. สร้าง repository ใหม่บน GitHub และอัปโหลดไฟล์/โฟลเดอร์ทั้งหมดเข้า repository (อย่าอัปโหลดไฟล์ ZIP ซ้อนเป็นไฟล์เดียว)
3. ตั้ง repository เป็น `main` branch
4. เปิดแท็บ **Actions** ของ repository
5. เลือก workflow ชื่อ **Build Cube Survival APK**
6. กด **Run workflow** แล้วรอให้ทำงานสำเร็จ
7. เปิดรายการ workflow run ที่สำเร็จ แล้วดาวน์โหลด Artifact ชื่อ `Cube-Survival-debug-APK`
8. แตกไฟล์ artifact จะได้ `app-debug.apk`
9. ส่งไฟล์ APK ไปยังโทรศัพท์ Android แล้วติดตั้ง โดยอนุญาตการติดตั้งจากแหล่งที่เชื่อถือได้ตามการตั้งค่าของเครื่อง

## หมายเหตุสำคัญ

- APK ที่ workflow สร้างเป็น **debug APK** สำหรับทดสอบและติดตั้งส่วนตัว ไม่ใช่ signed release APK สำหรับเผยแพร่ใน Play Store
- ไฟล์ HTML เดิมโหลด Three.js r128 จาก CDNJS: `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js` ดังนั้นเกมต้องเชื่อมต่ออินเทอร์เน็ตเพื่อโหลดไลบรารีนี้ในครั้งที่เปิดเกม หากต้องการเล่นออฟไลน์ ต้องนำไฟล์ Three.js มาไว้ใน `www` และเปลี่ยน `<script src>` ให้ชี้ไปยังไฟล์ภายในแอปก่อน
- App ID ตั้งต้นคือ `com.cubesurvival.game` ควรตรวจสอบและเปลี่ยนก่อนเผยแพร่จริง หากต้องการใช้รหัสอื่น
- ยังไม่ได้ตรวจสอบการเล่นจริงบนอุปกรณ์ Android; ควรทดสอบหน้าจอสัมผัส ประสิทธิภาพ และการบันทึกโลกบนเครื่องจริงก่อนแจกจ่าย
