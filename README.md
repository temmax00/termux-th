# คู่มือ Termux ภาษาไทย

Termux คือ terminal emulator + สภาพแวดล้อม Linux ที่รันบน Android โดยไม่ต้อง root ใช้ติดตั้งเครื่องมืออย่าง git, python, ssh, node ได้ในมือถือ

## สารบัญ

- [ติดตั้ง](#ติดตั้ง)
- [คำสั่งพื้นฐาน](#คำสั่งพื้นฐาน)
- [เข้าถึงไฟล์ในเครื่อง](#เข้าถึงไฟล์ในเครื่อง)
- [เปลี่ยน mirror](#เปลี่ยน-mirror)
- [SSH เข้า Termux](#ssh-เข้า-termux)
- [Termux:API](#termuxapi)
- [แต่งหน้าตา](#แต่งหน้าตา)
- [ปัญหาที่เจอบ่อย](#ปัญหาที่เจอบ่อย)
- [สำรองข้อมูล](#สำรองข้อมูล)

## ติดตั้ง

แนะนำให้โหลดจาก **F-Droid** หรือ **GitHub Releases** (ไม่ใช่ Play Store เพราะเวอร์ชันที่เก่าและไม่ได้รับการอัปเดต)

- F-Droid: https://f-droid.org/packages/com.termux/
- GitHub: https://github.com/termux/termux-app/releases

เปิดแอปครั้งแรกแล้วรอ `pkg update` เสร็จก่อนเริ่มใช้งาน

## คำสั่งพื้นฐาน

```bash
pkg update && pkg upgrade   # อัปเดตรายการแพ็กเกจ
pkg search <ชื่อ>            # ค้นหาแพ็กเกจ
pkg install <ชื่อ>           # ติดตั้ง
pkg uninstall <ชื่อ>         # ถอน
pkg list-installed          # แสดงแพ็กเกจที่ติดตั้งแล้ว
```

ตัวอย่างที่ควรมีติดไว้:

```bash
pkg install git curl wget python nodejs openssh termux-api
```

## เข้าถึงไฟล์ในเครื่อง

```bash
termux-setup-storage   # ขอสิทธิ์เข้าถึงที่เก็บข้อมูล (กด Allow)
ls ~/storage/shared    # โฟลเดอร์ Download, DCIM, Pictures ฯลฯ
```

## เปลี่ยน mirror

ถ้า `pkg update` ช้าหรือโหลดไม่ได้:

```bash
termux-change-repo
```

เลือก mirror ที่อยู่ใกล้ และรัน `pkg update` ใหม่

## SSH เข้า Termux

Termux ใช้พอร์ต **8022** ไม่ใช่ 22

```bash
pkg install openssh
passwd              # ตั้งรหัสผ่านสำหรับล็อกอิน
sshd                # เริ่มเซิร์ฟเวอร์
whoami              # ดูชื่อผู้ใช้
ip addr | grep inet # ดู IP ของเครื่อง (หรือใช้ ifconfig)
```

จากเครื่องอื่นใน network เดียวกัน:

```bash
ssh -p 8022 <ชื่อผู้ใช้>@<IP>
```

## Termux:API

ต้องติดตั้งแอป **Termux:API** เพิ่มจาก F-Droid แล้ว:

```bash
pkg install termux-api
```

คำสั่งที่ใช้ได้บ่อย:

```bash
termux-battery-status
termux-notification --title "ทดสอบ" --content "สวัสดีจาก Termux"
termux-camera-photo photo.jpg
termux-sms-list
```

## แต่งหน้าตา

เพิ่มปุ่มแถวล่างใน `~/.termux/termux.properties`:

```properties
extra-keys = [['ESC','/','-','HOME','UP','END'],['TAB','CTRL','ALT','LEFT','DOWN','RIGHT']]
```

จากนั้นรัน `termux-reload-settings`

ของเล่นเสริม:

```bash
pkg install figlet toilet neofetch zsh
chsh -s zsh
```

## ปัญหาที่เจอบ่อย

| อาการ | แก้ไข |
|---|---|
| `E: Unable to locate package` | รัน `pkg update` ก่อนติดตั้ง |
| `Permission denied` ตอนเขียนไฟล์ใน `/sdcard` | รัน `termux-setup-storage` แล้วอนุญาต |
| โปรเซสโดนฆ่าตอนทิ้งไว้นาน | `termux-wake-lock` และปิด Battery optimization ของ Termux |
| ติดตั้งจาก Play Store แล้วแพ็กเกจไม่มี | ถอนออกแล้วลงใหม่จาก F-Droid |
| `sshd` เชื่อมไม่ได้ | เช็ก `sshd` ยังรันอยู่, ใช้พอร์ต 8022, เช็ก IP และ firewall |

## สำรองข้อมูล

```bash
cd ~ && tar -zcf /sdcard/termux-backup.tar.gz .
```

คืนค่า (ระวังไฟล์เดิมจะถูกทับ):

```bash
cd ~ && tar -zxf /sdcard/termux-backup.tar.gz
```

## แหล่งข้อมูล

- https://termux.dev
- https://wiki.termux.com
- https://github.com/termux/termux-app

---

เขียนด้วย ❤️ จาก Termux บน Android
