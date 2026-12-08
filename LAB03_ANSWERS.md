# Lab 03 คำตอบ
ชื่อ-สกุล: นายธนเกียรติ เปรมมุณี  รหัสนักศึกษา: 367402360022

## Q0
git version 2.56.1.windows.1
user.name=Thanakiad Premmuni
user.email=thanakiad.p@rmutsvmail.com
init.defaultbranch=main
pull.rebase=false
core.editor=code --wait

## Q1.1
Answer : มีค่า b เท่ากับ 7 เพราะ ได้นำ b เท่ากับ 5 ออกไป นำ b เท่ากับ 7 เข้ามาแทน
## Q1.2
Answer : patch ไม่ตรงกับเนื้อหาในไฟล์ต้นฉบับ และ ตรวจสอบเวอร์ชันของไฟล์ต้นฉบับก่อน เพราะ เพราะ patch ต้องอ้างอิงกับไฟล์เวอร์ชันที่ถูกต้อง จึงจะนำการเปลี่ยนแปลงไปใช้ได้
## Q2.1
Answer : ?? คือ ไฟล์หรือโฟลเดอร์ใหม่ที่สร้างขึ้นใน Working Directory แต่ยังไม่เคยถูกเพิ่มเข้าสู่การติดตามของ Git
A คือ ไฟล์ใหม่ที่ถูกเพิ่มเข้าสู่ Staging Area ด้วยคำสั่ง git add แล้ว และพร้อมที่จะถูกบันทึกเป็น commit ถัดไป 
## Q2.2
Answer : git diff แสดงความแตกต่างของการเปลี่ยนแปลงใน Working Directory เทียบกับ Staging Area คือส่วนที่แก้ไขไฟล์ไปแล้ว แต่ยังไม่ได้ git add 
Git diff –staged แสดงความแตกต่างของการเปลี่ยนแปลงใน Staging Area เทียบกับ Commit ล่าสุด คือ ส่วนที่ git add เตรียมไว้แล้ว แต่ยังไม่ได้ git commit
## Q2.3
Answer : เกิดจากอะไร : เกิดจากการคำนวณค่าแฮชจากเนื้อหาไฟล์/โครงสร้าง Snapshot , parent , comit message ทำให้แต่ละ commit มีรหัสเฉพาะที่ไม่ซ้ำกัน 
ใช้ทำอะไรใน CI/CD : ใช้ระบุโค้ดเวอร์ชันที่เจาะจงเพื่อผูกกับการ build,test,artifact และ deploy รวมถึงใช้อ้างอิงย้อนกลับหรือตรวจสอบย้อนหลังเมื่อเกิดปัญหา
## Q3.1
Answer : git restore : ใช้ยกเลิกการแก้ไขไฟล์ใน Working directory หรือ staging area ที่ ยังไม่ได้ commit ให้กลับไปเป็นสถานะที่ต้องการ
git revert : ใช้ย้อนการเปลี่ยนแปลงของ commit ที่ commit ไปแล้ว โดยสร้าง commit ใหม่ขึ้นมาหักล้าง เพื่อให้ประวัติการแก้ไขยังคงอยู่ 
## Q3.2
Answer : ยังอยู่ใน git log หรือไม่ : ยังคงอยู่โดยจะมี commit ใหม่ของ revert เพิ่มเข้ามาต่อท้ายประวัติ
ทำไมนิยม revert มากกว่า git reset –hard บน branch ที่แชร์กัน : เพราะ revert ไม่เขียนทับหรือลบประวัติเก่า จึงไม่ทำให้ประวัติของเพื่อนร่วมทีมขัดแย้งหรือพังเวลา pull / push งานร่วมกัน
## Q4.1
Answer : 4.1 : main ไม่ได้มี commit ใหม่ไปข้างหน้าจากจุดที่แตก branch ออกมาจาก git จึงแค่เคลื่อน HEAD/main ไปข้างหน้าตรงๆ
4.2 : main และ branch ที่ merge มีประวัติแยกออกจากกัน git จึงสร้าง commit ใหม่เพื่อรวมสองสายเข้าด้วยกัน 
## Q4.2
Answer :   <<<<<<< HEAD: จุดเริ่มของโค้ดฝั่งปัจจุบัน (main)
 =======: เส้นแบ่งระหว่างโค้ดฝั่ง HEAD กับฝั่งที่นำเข้ามา
 >>>>>>> fix/title: จุดสิ้นสุดของโค้ดฝั่ง branch fix/title
ทำไม Git ไม่รวมให้เอง: เพราะทั้งสอง branch แก้ไขในบรรทัดหรือจุดเดียวกันของไฟล์ด้วยค่าที่ต่างกัน Git จึงตัดสินใจแทนไม่ได้ว่าต้องเก็บค่าไหน 
## Q4.3
Answer :   Push branch feature/*: รัน lint, unit test และ build เพื่อตรวจสอบคุณภาพโค้ดเบื้องต้นก่อน merge
Merge เข้า main: รัน test suite เต็มรูปแบบ สร้าง artifact/release และ deploy (เช่น staging หรือ production ตามนโยบายของทีม)
## Q5.1
Answer :  ความแตกต่างของผลลัพธ์: ในข้อ 5.3 ของ Git เมื่อเครื่อง A push แล้วถูกปฏิเสธ (rejected) งานของเครื่อง A ไม่ได้หายไป แต่จะค้างอยู่ในเครื่องและสามารถใช้ git pull --no-edit เพื่อดึงงานจากเครื่อง B มารวม (merge) แล้ว git push ขึ้น GitHub ได้สำเร็จ ส่วนในสไลด์ Local VCS ที่ User B check-in ทับงาน User A จนหาย เกิดจากการเขียนทับไฟล์/สถานะโดยไม่มีการรวมการเปลี่ยนแปลง (merge) หรือตรวจจับการขัดแย้งที่ดี ทำให้ของ User A หายไป
งานของทั้งสองเครื่องอยู่ครบหรือไม่ : ในแล็บ 5.3 งานของทั้งสองเครื่องอยู่ครบ (ทั้งฟังก์ชัน power ใน calculator.py จากเครื่อง B และข้อความอัปเดตเวอร์ชันใน README.md จากเครื่อง A) และถูก merge รวมกันใน main เรียบร้อย
## Q5.2
Answer :  หลัง git clone โฟลเดอร์ computerB มี tag และประวัติ commit ครบทุกอัน หมายความว่าอะไรตามนิยาม Distributed VCS : หมายความว่าแต่ละเครื่อง (local repository) เป็นสำเนาที่สมบูรณ์และเทียบเท่ากันของทั้งโปรเจกต์ ไม่ได้เก็บแค่ไฟล์ปัจจุบันหรือพึ่งพาเซิร์ฟเวอร์กลางเพียงจุดเดียว ทำให้สามารถดูประวัติย้อนหลัง, ทำงานกับ branch/tag และจัดการเวอร์ชันในเครื่องได้เต็มรูปแบบ
 ถ้า GitHub ล่ม นักศึกษายัง commit ได้หรือไม่ : ได้ เพราะ git commit บันทึกลงที่ repository ในเครื่องของเราเอง (local) ไม่จำเป็นต้องเชื่อมต่อกับ GitHub ก่อน ส่วนการส่งขึ้น GitHub (git push) ค่อยทำทีหลังเมื่อระบบกลับมาใช้งานได้ปกติ


## Q6.1 ผล git log --oneline --graph --all --decorate
git log --oneline --graph --all --decorate
*   4ba6474 (HEAD -> main, origin/main, origin/HEAD) Merge branch 'main' of https://github.com/thanakiadp-boop/devops-lab03-367402360022
|\
| * d7ca34e feat: เพิ่มฟังกืชัน power (จากเครื่อง B)
* | baa01cf docs: ระบุเวอร์ชันล่าสุดใน README (จากเครื่อง A)
|/
* 6389f07 initial commit


## Q6.2
Answer : commit ที่ทำให้เทสต์พังจะถูกตรวจพบเมื่อไร: จะถูกตรวจพบทันที (อัตโนมัติ) เมื่อมีการ push โค้ดขึ้นไปยัง repository บน GitHub แล้ว GitHub Actions ทำงานรัน python -m unittest ตาม workflow ที่ตั้งไว้ และพบว่ามี unit test ไม่ผ่าน (build/test fail)

ทีมจะรู้ได้อย่างไรว่าใครเป็นผู้ commit: สามารถตรวจสอบได้จากข้อมูล metadata ที่ติดมากับ commit ใน Git และ GitHub (เช่น ชื่อผู้เขียน Author และอีเมลจาก user.name / user.email ที่ตั้งไว้ใน Git config ซึ่งเชื่อมกับบัญชี GitHub) รวมถึงดูได้จากหน้าประวัติ commit บน GitHub / GitHub Actions run นั้นๆ หรือใช้คำสั่งอย่าง git log / git blame เพื่อดูว่า commit ใดและบรรทัดใดถูกแก้ไขโดยใคร
