# Praziquantel Dose Atlas 🪱

เครื่องคำนวณขนาดยาพราซิควอนเทล (Praziquantel) จากน้ำหนักตัว สำหรับพยาธิชนิดต่างๆ ที่พบในประเทศไทยและภูมิภาคเอเชียตะวันออกเฉียงใต้ อ้างอิงสูตรขนาดยาจากแนวทางเวชปฏิบัติและงานวิจัยที่เกี่ยวข้อง (ยาเม็ดขนาด 600 มก./เม็ด)

**⚠️ เครื่องมือนี้เพื่อการศึกษา/อ้างอิงเท่านั้น ไม่ใช่คำสั่งแพทย์ ไม่ทดแทนการวินิจฉัยและสั่งยาโดยแพทย์หรือเภสัชกร**

## พยาธิที่คำนวณได้

| ชนิดพยาธิ | สูตรขนาดยา |
|---|---|
| พยาธิใบไม้ตับ (Opisthorchis viverrini / Clonorchis sinensis) | 25 มก./กก. × 3 มื้อ/วัน × 1 วัน |
| พยาธิใบไม้เลือดสายพันธุ์เอเชีย (S. mekongi / S. japonicum) | 20 มก./กก. × 3 มื้อ/วัน × 1 วัน |
| พยาธิใบไม้เลือดชนิดอื่น (S. haematobium / S. mansoni) | 40 มก./กก. ครั้งเดียว |
| พยาธิตัวตืด (Taenia spp. / D. latum) | 5–10 มก./กก. ครั้งเดียว |
| พยาธิตืดแคระ (Hymenolepis nana) | 15–25 มก./กก. ครั้งเดียว |
| พยาธิใบไม้ปอด/ลำไส้ (Paragonimus / Fasciolopsis / Heterophyes) | 25 มก./กก. × 3 มื้อ/วัน × 2 วัน |
| ซิสติเซอร์โคซิส/ตืดหมูขึ้นสมอง | ไม่คำนวณให้ — ต้องพบแพทย์เฉพาะทาง |

## ใช้งาน

เปิดไฟล์ `index.html` ในเบราว์เซอร์ได้เลย ไม่ต้องติดตั้งอะไรเพิ่ม (ไม่มี build step, ไม่มี dependency)

## Deploy ขึ้น GitHub Pages

1. สร้าง repository ใหม่บน GitHub (public)
2. push โค้ดชุดนี้ขึ้น repo:
   ```bash
   git init
   git add .
   git commit -m "Praziquantel dose calculator"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. ไปที่ repo → **Settings → Pages** → Source เลือก branch `main` โฟลเดอร์ `/ (root)` → Save
4. รอสักครู่ เว็บจะอยู่ที่ `https://<your-username>.github.io/<repo-name>/`

## แหล่งอ้างอิง

- MSF Medical Guidelines — Praziquantel oral
- Lovis L, et al. *Efficacy of Praziquantel against Schistosoma mekongi and Opisthorchis viverrini.* PLoS Negl Trop Dis. 2012.
- แนวทางการรักษาโรคพยาธิใบไม้ตับ, กระทรวงสาธารณสุข
- เอกสารกำกับยาพราซิควอนเทล, สำนักงานคณะกรรมการอาหารและยา (อย.)

## License

MIT
