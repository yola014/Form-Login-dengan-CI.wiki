MEMBUAT FORM LOGIN DENGAN CI
1.	Mendownload aplikasi codeigniter sesuai kebutuhan windows. Jika sudah di download save folder di xampp-htdocs. Rename folder :loginform
 
![1](https://user-images.githubusercontent.com/62327903/86597559-1aaa0000-bfc6-11ea-93b8-6fbf9bcae0a7.JPG)

2.	Mendownload frame login, disini saya menggunakan frame dari stisla. Simpan dan ekstrak folder pd xampp-htdocs, kemudian folder stisla copy ke folder loginform dibagian public-template.
 
![2](https://user-images.githubusercontent.com/62327903/86597574-21387780-bfc6-11ea-909e-c00f39bfbfeb.JPG)








3.	Membuat database di sql.
 
![4 membuat database](https://user-images.githubusercontent.com/62327903/86597601-28f81c00-bfc6-11ea-9718-2152f4466d97.JPG)

4.	Buka aplikasi editor code, saya menggunakan Sublime Text. Buka file App.php dan sesuaikan nama databasenya (line 26)
 
![3 app php](https://user-images.githubusercontent.com/62327903/86597626-2eedfd00-bfc6-11ea-9b33-7a22839e029d.JPG)

5.	Pada file database.php, sesuaikan nama database seperti yg di sql
 
![5 databasephp](https://user-images.githubusercontent.com/62327903/86597651-37dece80-bfc6-11ea-8288-8ea021593029.JPG)

6.	Pada folder controller, terdapat file Home.php
 
![6 controller home](https://user-images.githubusercontent.com/62327903/86597679-3f9e7300-bfc6-11ea-91db-ce5d65cb3ec2.JPG)

7.	Controller User.php
  
![7 controller user](https://user-images.githubusercontent.com/62327903/86597702-475e1780-bfc6-11ea-8a6e-f6a8b8b71a13.JPG)
![8 controller user2](https://user-images.githubusercontent.com/62327903/86597710-4a590800-bfc6-11ea-8bdf-71a475ba38d0.JPG)


8.	Models M_User.php
 
![9 models m_user](https://user-images.githubusercontent.com/62327903/86597832-783e4c80-bfc6-11ea-87c3-fee05be9b39b.JPG)





9.	Folder views dan beberapa file didalamnya.
 
![10 views](https://user-images.githubusercontent.com/62327903/86597884-8a1fef80-bfc6-11ea-9111-11b24db9fc32.JPG)

10.	Login.php
   
![11 views loginphp](https://user-images.githubusercontent.com/62327903/86597924-960bb180-bfc6-11ea-8a03-4d021875fdb5.JPG)
![12 views loginphp2](https://user-images.githubusercontent.com/62327903/86597928-986e0b80-bfc6-11ea-9ae0-933e1091bccc.JPG)
![13 views loginphp3](https://user-images.githubusercontent.com/62327903/86597934-9a37cf00-bfc6-11ea-9201-ae1e97277104.JPG)




11.	Register.php
  
![14 views register](https://user-images.githubusercontent.com/62327903/86597967-a4f26400-bfc6-11ea-9a3d-e8b1985bcd98.JPG)
![15 views register2](https://user-images.githubusercontent.com/62327903/86597979-a885eb00-bfc6-11ea-9032-6e0cb1127dc9.JPG)


12.	Pada folder views, terdapat folder template yang berisi file-file beirkut:
13.	content.php
 
![16 template content](https://user-images.githubusercontent.com/62327903/86597996-b0de2600-bfc6-11ea-9350-51fcdf31bb20.JPG)

Footer.php
 
![17 template footer](https://user-images.githubusercontent.com/62327903/86598029-b9cef780-bfc6-11ea-914f-0a6ff88b631d.JPG)

Header.php
 
![18 template header](https://user-images.githubusercontent.com/62327903/86598066-c8b5aa00-bfc6-11ea-91b2-4ad52989b54e.JPG)

Wrapper.php
 
![19 template wrapper](https://user-images.githubusercontent.com/62327903/86598081-d10de500-bfc6-11ea-9d3a-fcff29745254.JPG)

14.	tampilan login.php
 
![19 tampilanlogin](https://user-images.githubusercontent.com/62327903/86598113-dbc87a00-bfc6-11ea-8296-44c1d2c9a217.JPG)

15.	koneksi.php
 
![20 koneksiphp](https://user-images.githubusercontent.com/62327903/86598144-e6830f00-bfc6-11ea-90b0-ea57a881a2ea.JPG)



16.	tampilan localhost/formlogin
 
![21 localhostformlogin](https://user-images.githubusercontent.com/62327903/86598166-ee42b380-bfc6-11ea-8dab-68be51824af7.JPG)

17.	Setelah klik Public, akan menampilkan tampilan form login
 
![22 login](https://user-images.githubusercontent.com/62327903/86598187-f7cc1b80-bfc6-11ea-8698-0c93d437675a.JPG)

18.	Kemudian langsung saja, membuat akun agar bisa login dengann cara klik buat akun.
 
![23 buat akun](https://user-images.githubusercontent.com/62327903/86598214-031f4700-bfc7-11ea-8cb6-cc75dab38abd.JPG)

19.	Setelah klik registrasi, maka akan ada pesan bahwa registrasi berhasil.
 
![24 berhasil regis](https://user-images.githubusercontent.com/62327903/86598245-0b778200-bfc7-11ea-9702-42025ea73ab1.JPG)

20.	Setelah berhasil registrasi, cek database sql untuk mengetahui data yang kita masukan tadi masuk atau tidak
 
![26 database setelah terisi regis](https://user-images.githubusercontent.com/62327903/86598305-1d592500-bfc7-11ea-849b-7ee415ba451f.JPG)

21.	Setelah klik login pada tampilan login maka akan menampilkan tampilan login seperti ini. FINISH^^
![27 setelah masuk login](https://user-images.githubusercontent.com/62327903/86598339-2944e700-bfc7-11ea-9211-bb03ca81f2fa.JPG)

 
22.	Setelah program jadi, langkah selanjutnya yaitu menge-push program ke gitHub
Dengan cara seperti ini:
   
![1](https://user-images.githubusercontent.com/62327903/86598392-3eba1100-bfc7-11ea-803b-6cb8a66c0860.JPG)
![2](https://user-images.githubusercontent.com/62327903/86598401-437ec500-bfc7-11ea-86dd-475a074e2475.JPG)
![3](https://user-images.githubusercontent.com/62327903/86598407-45488880-bfc7-11ea-9a51-5a7babc5875d.JPG)




