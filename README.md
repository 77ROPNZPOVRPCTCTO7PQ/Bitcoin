# 🕹️ Arcade — Bitcoin Block Explorer

เว็บแอปพลิเคชันสำหรับสำรวจข้อมูลบนเครือข่ายบล็อกเชนของ Bitcoin (Bitcoin Block Explorer) ที่ช่วยให้ผู้ใช้สามารถตรวจสอบรายละเอียดของบล็อก ธุรกรรม และที่อยู่กระเป๋าเงิน (Addresses) ได้อย่างรวดเร็วและเข้าใจง่าย

---

## ✨ ฟีเจอร์หลัก (Features)

* **Dashboard:** ภาพรวมสถานะล่าสุดของเครือข่าย Bitcoin
* **Universal Search:** ค้นหาข้อมูลได้ทันทีด้วย **Block Height**, **Block Hash**, **Transaction ID (TXID)** หรือ **Bitcoin Address**
* **Block Details:** แสดงข้อมูลเชิงลึกของแต่ละบล็อก เช่น:
  * ความสูงของบล็อก (Height) และสถานะการยืนยัน (Confirmations)
  * เวลาที่ขุดสำเร็จ (Timestamp)
  * ขนาดข้อมูล (Size, Virtual size, Weight units)
  * ข้อมูลทางเทคนิค (Version, Merkle root, Bits, Difficulty, Nonce)
* **Transaction Breakdown:** แสดงรายการธุรกรรมทั้งหมดภายในบล็อก พร้อมรายละเอียดของ Inputs, Outputs (รวมถึง `OP_RETURN`), จำนวนเงิน (BTC) และยอดยืนยัน (Confirmations)

---

## 🛠️ เทคโนโลยีที่ใช้ (Tech Stack)

* **Frontend:** `[ระบุ เช่น React / Next.js / Vue]`
* **Styling:** `[ระบุ เช่น Tailwind CSS]`
* **Blockchain Data / API:** `[ระบุ เช่น Bitcoin Core RPC / Mempool.space API / Blockstream API]`

---

## 🚀 การติดตั้งและใช้งาน (Getting Started)

ทำตามขั้นตอนด้านล่างเพื่อรันโปรเจกต์บนเครื่องของคุณ:

### 1. โคลนโปรเจกต์ (Clone Repository)
```bash
git clone https://github.com
cd arcade-btc-explorer
