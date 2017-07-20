Welcome to the java-tdd-workshop wiki!

# # Run java on cmd
* ใส่ PATH ที่ติดตั้ง jdk ไว้แทนที่ "java jdk"
```
set JAVA_HOME=<java jdk>
```
เช่น
```
set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_131
```

* 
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

* compile program 
```
javac -d classes1 Hello.java
```

* เมื่อ compile แล้วจะพบ folder package ที่เราสร้าง เมื่อเข้าไปใน folder นั้นจะพบไฟล์ .class ซึ่งเป็นไฟล์ที่ผ่านการ compile เป็น byte code แล้วจากนั้นรัน program ด้วยคำสั่ง
```
java demo.Hello1
```

> การรันคำสั่งด้านล่างบน cmd เป็นการตั้งค่าชั่วคราว ถ้าปิด cmd แล้วเปิดเพื่อใช้งานใหม่ก็ต้อง run คำสั่งใหม่ทุกครั้ง
* assignment

# # Clone project from Github
* clone project ที่ต้องการ จาก repository บน Github

เช่น
```
git clone https://github.com/<account>/<repository name>.git
```
* ตรวจสอบสถานะของไฟล์ต่างๆ ถ้ามีการแก้ไขจะแสดงเป็นสีแดง
```
git status
```
* 
```
git add . 
```
*
```
git commit -m "Commit message" 
```
*
```
git push origin master 
```