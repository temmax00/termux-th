# คู่มือ Termux ภาษาไทย

Termux คือ terminal emulator + สภาพแวดล้อม Linux ที่รันบน Android โดยไม่ต้อง root ใช้ติดตั้งเครื่องมืออย่าง git, python, ssh, node ได้ในมือถือ

## สารบัญ

- [ติดตั้ง](#ติดตั้ง)
- [คำสั่งพื้นฐาน](#คำสั่งพื้นฐาน)
- [เข้าถึงไฟล์ในเครื่อง](#เข้าถึงไฟล์ในเครื่อง)
- [เปลี่ยน mirror](#เปลี่ยน-mirror)
- [SSH เข้า Termux](#ssh-เข้า-termux)
- [ใช้ Git บน Termux](#ใช้-git-บน-termux)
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

## ใช้ Git บน Termux

ติดตั้งและตั้งค่าตัวตน (ครั้งเดียวพอ):

```bash
pkg install git
git config --global user.name "ชื่อที่แสดง"
git config --global user.email "อีเมล@example.com"
git config --global init.defaultBranch main
```

โคลน repo และลำดับงานประจำวัน:

```bash
git clone https://github.com/<user>/<repo>.git
cd <repo>

git status              # ดูไฟล์ที่เปลี่ยน
git add .               # เก็บการเปลี่ยนแปลงทั้งหมด
git commit -m "ข้อความอธิบาย"
git push                # ส่งขึ้น GitHub
git pull                # ดึงของใหม่จาก remote
```

**ล็อกอิน GitHub ง่ายสุด** — ใช้ `gh` แทนการเก็บ token เอง:

```bash
pkg install gh
gh auth login --web --git-protocol https
gh auth status
```

`gh` จะตั้ง credential helper ให้ git ด้วย → `git push/pull` ไม่ต้องพิมพ์รหัสผ่านหรือ token ซ้ำ

ถ้าอยากใช้ SSH แทน HTTPS:

```bash
ssh-keygen -t ed25519 -C "อีเมล@example.com"
cat ~/.ssh/id_ed25519.pub   # เอาไปใส่ GitHub → Settings → SSH and GPG keys
git remote set-url origin git@github.com:<user>/<repo>.git
```

| อาการ | แก้ไข |
|---|---|
| `Author identity unknown` | ตั้ง `git config --global user.name` และ `user.email` |
| `could not read Username` | รัน `gh auth login` ใหม่ |
| `Permission denied (publickey)` | ยังไม่ได้เพิ่ม public key ใน GitHub หรือ remote ยังเป็น HTTPS |
| โหลดเช้า/ช้า | เปลี่ยน mirror ด้วย `termux-change-repo` |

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
