# Quiz Q1 + Q2 · ส่วนปฏิบัติ · คำตอบ

ชื่อ-สกุล: สรียา นาคาพิศ
รหัสนักศึกษา: 67121368
ค่าของฉัน (จาก lib/config.dart): minTitle = 5 · maxPages = 400

ทุกข้อต้องอ้างโค้ดของตัวเองเป็น `ไฟล์:บรรทัด` และใช้ภาพจากแอปของตัวเอง
คำตอบที่ไม่ตรงกับโค้ดที่ส่ง ข้อนั้นได้ 0

## A1 · validation (Q1)
- วางโค้ด validateTitle ของฉัน (ไฟล์:บรรทัด): `lib/validators.dart:5` — ตรวจข้อความหลัง `.trim()` ว่าไม่ว่างและมีความยาว `>= minTitle` (5 ตัวอักษร) หากไม่ผ่านให้คืนข้อความ error
- input ที่ถูกปฏิเสธ (ยาว minTitle − 1 หลัง trim) คือ `"abcd"` ข้อความ error ที่ขึ้น: `ชื่อหนังสือต้องยาวอย่างน้อย 5 ตัวอักษร` → screenshots/s2_error.png (ในภาพ S2 ใช้ `"su"` พร้อม `499` หน้า เป็นตัวอย่างผิดเกณฑ์เช่นกัน)
- input ที่ผ่านพอดีขอบ (ยาว minTitle มีช่องว่างหน้า/หลัง) คือ `"  abcde  "`
- ทำไมช่องว่างหน้า/หลังไม่ทำให้ผลผิด: เรียก `.trim()` ตัดช่องว่างหัวท้ายออกก่อนตรวจความยาวและก่อนนำไปสร้าง `Book`

## A2 · setState (Q1)
- บรรทัดที่เรียก setState หลังกด "อ่านจบแล้ว" (ไฟล์:บรรทัด): `lib/screens/home_screen.dart:33` (`setState(() => book.finished = true);`)
- ลองลบ setState ออกเฉพาะบรรทัดนั้น (เปลี่ยน b.finished = true ตรง ๆ) แล้วรันใหม่ เห็นอะไรบนจอ และทำไม: ค่า `book.finished` ในหน่วยความจำเปลี่ยนเป็น `true` แต่หน้าจอไม่ยอมอัปเดต (ตัวนับและไอคอนไม่เปลี่ยน) เพราะ Flutter ไม่ได้รับแจ้งว่า State เปลี่ยนจึงไม่เรียก `build()` ใหม่
- (ใส่ setState กลับคืนก่อนส่ง)

## A3 · รับผลลัพธ์จาก Add (Q2)
- วางโค้ดใน Home ที่รอผลจาก AddScreen (ไฟล์:บรรทัด): `lib/screens/home_screen.dart:19` (`final Book? newBook = await Navigator.push<Book>(context, MaterialPageRoute(builder: (_) => const AddScreen()));`)
- ในแอปของฉัน ถ้ากด Back ที่หน้าเพิ่มหนังสือ ค่าที่ได้คืออะไร และบรรทัดไหนจัดการ: ได้ `null` และถูกจัดการโดย `if (!mounted || newBook == null) return;` ก่อนเรียก `setState`
- ทำไมต้องตรวจ mounted หลัง await: เพราะระหว่างรอ `Navigator.push` ผู้ใช้หรือระบบอาจออกจากหน้า/ทำลาย State ไปแล้ว ถ้าเรียก `setState` โดยไม่เช็ก `mounted` อาจเกิดข้อผิดพลาด

## A4 · ข้อมูลระหว่างหน้า (Q2)
- Home ส่งอะไรให้ DetailScreen และส่งทางไหน (ไฟล์:บรรทัด): ส่ง `book` (`Book`) ผ่านพารามิเตอร์ `DetailScreen(book: book)` ใน `MaterialPageRoute` (`lib/screens/home_screen.dart:30`)
- DetailScreen ส่งอะไรกลับ (ไฟล์:บรรทัด): ส่ง `bool?` (`true` เมื่อกด "อ่านจบแล้ว") กลับผ่าน `Navigator.pop(context, true)` (`lib/screens/detail_screen.dart:30`)
- list ของหนังสืออยู่ที่ไหน ทำไมไม่เก็บใน AddScreen: อยู่ที่ `_HomeScreenState` (`_books`) เพราะหน้าหลักต้องใช้แสดงรายการและนับจำนวนเล่มที่อ่านจบ ส่วน `AddScreen` มีหน้าที่แค่รับฟอร์มแล้วคืน `Book` กลับไป
- controller ถูก dispose ที่ไหน (ไฟล์:บรรทัด): ใน `dispose()` ของ `_AddScreenState` (`lib/screens/add_screen.dart:19`) โดยเรียก `_titleController.dispose();` และ `_pagesController.dispose();` ที่บรรทัด `lib/screens/add_screen.dart:20` และ `lib/screens/add_screen.dart:21`

## การใช้ AI และแหล่งข้อมูล (ต้องกรอก ไม่หักคะแนนที่ใช้)
- ใช้อะไร (เช่น docs.flutter.dev, โค้ด Lab L4, ChatGPT, Copilot) และใช้ทำส่วนไหน: ใช้ผู้ช่วย AI ช่วยแก้ UI ของ `HomeScreen` และ `AddScreen` ปิด debug banner และร่างคำตอบใน `ANSWERS.md`
- ตรวจหรือแก้อะไรเองหลังได้คำตอบ: ตรวจรหัสนักศึกษา `67121368` ค่า `minTitle`/`maxPages` ทดสอบรันบน Chrome แคปภาพเอง และตรวจเลขบรรทัดจริงจากไฟล์ต้นฉบับก่อน `git add` / `commit` / `push`