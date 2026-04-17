# System Knowledge — LEDGIO AI

> ฐานความรู้กลางสำหรับ System Agents ของ [LEDGIO AI (BossBoard)](https://github.com/bosocmputer/BossBoard)

---

## นี่คืออะไร?

Repository นี้เก็บ **ไฟล์ความรู้** ที่ System Agents (DBD / RD) ใช้เป็นฐานข้อมูลในการประชุม AI

BossBoard จะดึงไฟล์จาก repo นี้ผ่าน **GitHub Raw URL** โดยอัตโนมัติ — ไม่ต้อง clone หรือ install อะไร

---

## ความเชื่อมโยงกับ BossBoard

```
┌─────────────────────────────────┐
│  system-knowledge-ledgio-ai     │  ← repo นี้ (GitHub)
│  ├── manifest.json              │
│  ├── dbd/                       │
│  │   ├── business-registration.txt
│  │   └── company-types.txt      │
│  └── rd/                        │
│      ├── tax-overview.txt       │
│      └── vat-guide.txt          │
└──────────────┬──────────────────┘
               │ fetch via GitHub Raw URL
               ▼
┌─────────────────────────────────┐
│  BossBoard                      │  ← main app
│  syncSystemKnowledge()          │
│  POST /api/team-agents/sync-knowledge
│           │                     │
│           ▼                     │
│  ~/.bossboard/system-knowledge/ │  ← local cache
│  ├── dbd/*.txt                  │
│  └── rd/*.txt                   │
│           │                     │
│           ▼                     │
│  System Agents ใช้เป็น context  │
│  ในการประชุม AI                 │
└─────────────────────────────────┘
```

### Flow การ sync

1. ผู้ใช้กดปุ่ม **"🔄 อัพเดทข้อมูล"** บนหน้า `/agents` ของ BossBoard
2. BossBoard เรียก `POST /api/team-agents/sync-knowledge`
3. `syncSystemKnowledge()` ดึง `manifest.json` จาก `https://raw.githubusercontent.com/bosocmputer/system-knowledge-ledgio-ai/main/manifest.json`
4. อ่านรายการไฟล์จาก manifest แล้ว fetch ทีละไฟล์
5. เขียนลง `~/.bossboard/system-knowledge/{agentType}/` เป็น local cache
6. System Agents (DBD/RD) ใช้ไฟล์เหล่านี้เป็นฐานความรู้ในการประชุม

---

## โครงสร้างไฟล์

```
manifest.json          ← กำหนด version + รายการไฟล์ต่อ agent
dbd/                   ← กรมพัฒนาธุรกิจการค้า
  ├── business-registration.txt  ← คู่มือจดทะเบียนธุรกิจ
  └── company-types.txt          ← เปรียบเทียบประเภทนิติบุคคล
rd/                    ← กรมสรรพากร
  ├── tax-overview.txt           ← ภาพรวมระบบภาษีไทย
  └── vat-guide.txt              ← คู่มือ VAT โดยละเอียด
```

### manifest.json

```json
{
  "version": "1.0.0",
  "agents": {
    "system-dbd": {
      "files": ["dbd/business-registration.txt", "dbd/company-types.txt"]
    },
    "system-rd": {
      "files": ["rd/tax-overview.txt", "rd/vat-guide.txt"]
    }
  }
}
```

- `version` — ใช้ตรวจสอบว่า knowledge อัปเดตหรือยัง
- `agents` — map agent ID → รายการไฟล์ความรู้

---

## วิธีเพิ่ม/แก้ไขความรู้

### เพิ่มไฟล์ใหม่ให้ agent ที่มีอยู่

1. สร้างไฟล์ `.txt` ใน folder ที่ต้องการ เช่น `rd/withholding-tax.txt`
2. อัปเดต `manifest.json` เพิ่มไฟล์ในรายการ:
   ```json
   "system-rd": {
     "files": ["rd/tax-overview.txt", "rd/vat-guide.txt", "rd/withholding-tax.txt"]
   }
   ```
3. Commit + Push ไป `main` branch
4. กดปุ่ม "🔄 อัพเดทข้อมูล" บน BossBoard

### เพิ่ม System Agent ใหม่

1. สร้าง folder ใหม่ เช่น `sec/` (สำนักงาน ก.ล.ต.)
2. ใส่ไฟล์ความรู้ เช่น `sec/investment-rules.txt`
3. อัปเดต `manifest.json`:
   ```json
   "system-sec": {
     "files": ["sec/investment-rules.txt"]
   }
   ```
4. **ต้องเพิ่ม agent definition** ใน BossBoard — `lib/agents-store.ts` > `SYSTEM_AGENTS_DEF` ด้วย

### แนวทางเขียนไฟล์ความรู้

- ใช้ plain text (`.txt`) — อ่านง่าย, token ต่ำ
- เขียนเป็นภาษาไทย + อ้างอิงมาตรา/กฎหมายที่เกี่ยวข้อง
- แบ่งหัวข้อชัดเจน (ใช้ `===`, `---`, หรือ numbered list)
- ขนาดไฟล์ไม่ควรเกิน ~50KB ต่อไฟล์ (เพื่อประหยัด tokens)

---

## Related

| Repository | Description |
|------------|-------------|
| [BossBoard](https://github.com/bosocmputer/BossBoard) | Main application — LEDGIO AI ห้องประชุม AI |
| **system-knowledge-ledgio-ai** (repo นี้) | ฐานความรู้กลางสำหรับ System Agents |

---

## License

MIT
