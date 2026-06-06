================================================
Discord Medic Bot — Setup Guide
================================================

โฟลเดอร์นี้พร้อมรันบน Windows 10/11 (64-bit)
ไม่ต้องติดตั้ง Python หรืออะไรเพิ่ม

====================================================
🚀  Quick Start (สรุปสั้น ๆ — ดูรายละเอียดด้านล่าง)
====================================================

1. Rename `.env.example` เป็น `.env` แล้วกรอก DISCORD_TOKEN + channel IDs
2. (ถ้าใช้ Google Sheets) Rename `credentials.json.example` เป็น `credentials.json`
   แล้ววางไฟล์ service account key ของคุณทับ
3. Double-click `medic_bot.exe`
4. ใน Discord พิมพ์ `!setup` สร้างกระดานเข้าเวร — แล้วพิมพ์ `!setbotop` สร้าง dashboard

ถ้า bot ขึ้น "✅ บอทออนไลน์: ..." ใน console = พร้อมใช้

💡  Tip: ใช้ Windows Terminal แทน cmd.exe (rendering เร็วกว่ามาก) — หรือถ้าใช้
        cmd ต้องปิด QuickEdit Mode (คลิกขวา title bar → Properties) ไม่งั้น
        เผลอคลิกใน window ก็จะ pause bot



====================================================
📋  สิ่งที่ต้องเตรียมก่อน
====================================================

A. Discord Bot
B. Google Sheets + Service Account  (optional)
C. Channel IDs ในเซิร์ฟเวอร์ Discord ของคุณ
D. User IDs ของ admin/tester


====================================================
A. สร้าง Discord Bot
====================================================

1. ไปที่ https://discord.com/developers/applications
2. กด "New Application" → ตั้งชื่อ (เช่น "Medic Bot")
3. ไปที่ tab "Bot" ทางซ้าย
4. กด "Reset Token" → Copy token เก็บไว้ (ใส่ใน .env DISCORD_TOKEN=...)

⚠️  สำคัญ: ใน tab "Bot" เลื่อนลงไปหา "Privileged Gateway Intents"
   เปิด ✅ ทั้ง 2 อันนี้:
   - ✅ MESSAGE CONTENT INTENT
   - ✅ SERVER MEMBERS INTENT

   ถ้าไม่เปิด → bot login ไม่ได้ (จะ error)

5. ไปที่ tab "OAuth2" → "URL Generator"
   เลือก scope:
   - ✅ bot
   - ✅ applications.commands

   เลือก Bot Permissions (อย่างน้อย):
   - ✅ View Channels
   - ✅ Send Messages
   - ✅ Embed Links
   - ✅ Manage Messages  (ลบข้อความ !setup หลังรัน)
   - ✅ Read Message History
   - ✅ Use External Emojis
   - ✅ Add Reactions

6. Copy URL ที่ generate → เปิดในเบราว์เซอร์ → invite bot เข้าเซิร์ฟเวอร์ของคุณ


====================================================
B. ตั้ง Google Sheets (Optional — ถ้าไม่ใช้ ข้ามได้)
====================================================

ถ้าไม่ตั้ง bot จะ log warning แต่ feature อื่นยังใช้งานได้ตามปกติ
ส่วนที่จะหายไป: บันทึกชั่วโมงรันเคสลง Sheets, auto-create Week tab รายสัปดาห์

1. ไปที่ https://console.cloud.google.com/
2. สร้าง Project ใหม่ (หรือใช้อันเดิม)
3. APIs & Services → Library → enable:
   - Google Sheets API
   - Google Drive API
4. APIs & Services → Credentials → "Create Credentials" → "Service Account"
   - ตั้งชื่อ (เช่น "medic-bot")
   - กด Create → Done
5. คลิก service account ที่สร้าง → tab "Keys" → "Add Key" → "Create new key"
   - เลือก JSON → กด Create → ไฟล์ JSON จะถูกดาวน์โหลด
6. Rename ไฟล์เป็น `credentials.json` แล้วเอามาวางที่ folder นี้ (ทับ credentials.json.example)

7. สร้าง Google Spreadsheet สำหรับเก็บข้อมูล
   - สร้าง sheet (tab) ชื่อ "Week 1" (bot จะ duplicate เป็น "Week 2", "Week 3", ... ทุกเสาร์)
   - สร้าง sheet ชื่อ "Template" — bot จะ duplicate template นี้ตอนสร้าง Week ใหม่
   - แชร์ spreadsheet กับ service account email (`client_email` ใน credentials.json) สิทธิ์ "Editor"

8. เอา Spreadsheet ID จาก URL (ตัวยาว ๆ ระหว่าง /d/ และ /edit) ใส่ใน .env: SPREADSHEET_ID=...
9. คลิก tab "Template" → ดู URL → copy ตัวเลขหลัง `gid=` ใส่ใน .env: TEMPLATE_SHEET_GID=...


====================================================
C. หา Channel IDs
====================================================

เปิด Developer Mode ใน Discord:
  User Settings → Advanced → ✅ Developer Mode

แล้วคลิกขวาที่แต่ละห้องในเซิร์ฟ → "Copy Channel ID" → ใส่ใน .env:

- LOG_CHANNEL_ID         ห้องที่จะ log ▶️ รันเคส / ⏹️ จบเคส / 🔧 ดึงคิว
- LOG_STATUS_CHANNEL_ID  ห้อง log 💤 เหม่อ / ↩️ กลับมา / 💨 แคช / ⚔️ สตอรี่ / 📝 สอบ
- AFK_ALERT_CHANNEL_ID   ห้องแจ้งเตือนเมื่อเหม่อเกิน 15 นาที
- RECALL_CHANNEL_ID      ห้อง ping คน off_duty กลับมาเมื่อหมอน้อย


====================================================
D. หา User IDs ของ admin/tester
====================================================

ใน Discord (Developer Mode เปิดแล้ว) คลิกขวาที่ user → "Copy User ID"
ใส่ใน .env: TESTER_IDS=123456789,987654321  (comma-separated ถ้ามีหลายคน)

User เหล่านี้จะ bypass guard ของปุ่ม + ใช้ !hours !debug !setbotop ได้



====================================================
📁  ไฟล์ในโฟลเดอร์
====================================================

medic_bot.exe              ตัวบอท (รันได้)
_internal\                 libs (ห้ามย้าย/ลบ)
.env.example               template — copy เป็น .env แล้วกรอกค่า
credentials.json.example   template — replace ด้วย service account JSON จริง
README.txt                 ไฟล์นี้

ไฟล์ที่ bot จะสร้างเองตอนรัน:
- data.json                state กระดานเข้าเวร/ออกเวร
- panel_state.json         message IDs ของ medic panel/dashboard
- identity_map.json        name → user_id (กัน spoof)



====================================================
🎮  คำสั่ง (พิมพ์ใน Discord)
====================================================

— กระดานเข้าเวร/ออกเวร —
!setup              สร้างกระดานในช่องนี้ (alias: !panel !board)
!status / !s        ดูสถานะ (ลบใน 30 วิ)
!refresh / !r       รีเฟรชหน้ากระดาน
!help_duty / !h     ดูคำสั่งทั้งหมดของกระดาน

— Medic Panel (admin/tester เท่านั้น) —
!setbotop                     สร้าง dashboard + run panel (= PANEL_COMMAND ใน .env)
!setbotop config              ดู ID config ทั้งหมด
!setbotop config <key> <id>   แก้ ID จาก Discord ไม่ต้องแก้ .env
!setbotop sheets reconnect    re-auth Google Sheets
!setbotop sheets test         ทดสอบ flow Sheets แบบปลอดภัย
!setbotop sheets schedule     ดูตารางตัดรอบ (daily_cut + weekly_create)
!hours                        สรุปชั่วโมงรันเคส
!debug                        debug embed



====================================================
❓  Troubleshooting
====================================================

"DISCORD_TOKEN ไม่เจอ"
  → ตรวจไฟล์ .env (ต้องเป็น .env ตัวจุดข้างหน้า ไม่ใช่ .env.example)
  → ห้ามมี space ก่อน/หลัง = และห้ามใส่ quotes รอบ token

"PrivilegedIntentsRequired"
  → กลับไปที่ Discord Developer Portal > Bot
  → เปิด MESSAGE CONTENT + SERVER MEMBERS intents

"Shard ID None heartbeat blocked for more than 10 seconds"
  → Console (cmd.exe) เขียน log ช้า → block bot
  → ใช้ Windows Terminal แทน หรือปิด QuickEdit Mode ของ cmd
  → bot นี้มี async logger แล้ว อาการนี้น่าจะหายไปแล้ว

"ไม่มีสิทธิ์ edit dashboard"
  → message เก่าเป็นของบอทอื่น
  → ลบ panel_state.json แล้วรัน !setbotop ใหม่

"Google Sheets เชื่อมต่อไม่ได้"
  → ตรวจ credentials.json (ต้องเป็นไฟล์จริง ไม่ใช่ .example)
  → ตรวจว่าได้แชร์ spreadsheet กับ client_email ใน credentials.json (สิทธิ์ Editor)
  → ลอง !setbotop sheets reconnect

"ชื่อในคิวไม่ตรงกัน / กดปุ่มไม่ทำงาน"
  → display_name ใน Discord อาจเปลี่ยน
  → ลบ identity_map.json แล้วให้ user กดปุ่มใหม่

"bot ออนไลน์แต่ scrape ไม่เจอชื่อ"
  → ตรวจว่ารัน !setup สร้างกระดาน Botinout ในช่องที่ถูกต้องแล้ว
  → ถ้ามีหลายกระดาน ตั้ง DUTY_CHANNEL_ID ใน .env ระบุช่องที่จะใช้
