Welcome to the java-tdd-workshop wiki!

## Run java on cmd
* ตั้งค่า PATH ที่ติดตั้ง JDK

```
      set JAVA_HOME=<your installation path>
```
เช่น
```
      set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_131
```
```
      set PATH=.;%JAVA_HOME%\bin;%PATH%
```

* สร้าง folder เพื่อเก็บไฟล์ที่ผ่านการ compile แล้ว
```
      mkdir classes1
```

* Set CLASSPATH เพื่อระบุตำแหน่งของไฟล์ที่ผ่านการ compile 
```
      set CLASSPATH=.;C:\Users\<user>\Desktop\classes1;%CLASSPATH%
```

* Compile โปรแกรมไฟล์เป็น byte code
```
      javac -d classes1 Hello.java
```

* เมื่อ compile แล้วเข้าไปใน folder นั้นจะพบไฟล์ .class ซึ่งเป็นไฟล์ที่ผ่านการ compile เป็น byte code แล้วจากนั้นรันโปรแกรมด้วยคำสั่ง
```
      java <your package>.Hello1
```
เช่น
```
      java demo.Hello1
```

> การรันคำสั่งข้างต้นบน cmd เป็นการตั้งค่าชั่วคราว ถ้าปิด cmd แล้วเปิดเพื่อใช้งานใหม่ก็ต้อง run คำสั่งใหม่ทุกครั้ง


## Clone project from Github
* clone project ที่ต้องการจาก repository บน Github

เช่น
```
      git clone https://github.com/<account>/<repository name>.git
```
* ตรวจสอบสถานะของไฟล์ต่างๆ ถ้ามีการแก้ไขจะแสดงเป็นสีแดง
```
      git status
```
* เพิ่มไฟล์ที่มีการแก้ไข
```
      git add . 
```
* Commit เพื่อบันทึกการเปลี่ยนแปลง
```
      git commit -m "Commit message" 
```
* นำการเปลี่ยนแปลงต่างๆ ขึ้นไปเก็บไว้ใน repository บน Github
```
      git push origin master 
```