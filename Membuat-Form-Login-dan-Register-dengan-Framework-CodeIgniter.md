Langkah-langkah membuat Form-Login dan Register dengan Framework CodeIgniter

1. Buka web CodeIgniter download filenya, kemudian extract file tersebut pindahkan ke xampp > htdocs kemudian rename folder dengan login.

![codeign](https://user-images.githubusercontent.com/62317647/87059770-e50a4e80-c233-11ea-9369-44c4620d3240.png)
![2](https://user-images.githubusercontent.com/62317647/87059823-f6535b00-c233-11ea-8846-43f8fe29db12.PNG)

2. Aktifkan xampp controler Apache dan MySQL terlebih dahulu 

![image](https://user-images.githubusercontent.com/62317647/87060010-3286bb80-c234-11ea-94aa-82b8e536e06d.png)

3. Buatlah databasenya, seperti gambar dibawah ini 

![image](https://user-images.githubusercontent.com/62317647/87060122-56e29800-c234-11ea-9a2d-e8bb79daa8b9.png)

4. Kemudian ke sublime text, lalu lakukan configurasi klik app > config > app.php, pada file app.php copy urlnya dan paste di line 26 menjadi public $baseURL = 'http://localhost/login/public/'; dan di line 38 public $indexPage = ''; indexpagenya kosongkan, lalu save.

![image](https://user-images.githubusercontent.com/62317647/87060369-a2954180-c234-11ea-94bf-a8fcde481149.png)

5. Configurasi database, buka database.php lalu di line 37 isi username dengan "Root" lalu di line  39 isi database sesuai dengan yang kita buat di awal yaitu "tekweb"

![image](https://user-images.githubusercontent.com/62317647/87060939-50085500-c235-11ea-8767-991108f0fb08.png)

6. Kemudian pada dile env di rename menjadi .env script didalamnya di line 17 CI_ENVIRONMENT = production diubah menjadi CI_ENVIRONMENT = development

![image](https://user-images.githubusercontent.com/62317647/87061176-a1b0df80-c235-11ea-9b05-5231238f532e.png)

7. Kemudian buka stisla-master yang telah di download dan copy folder github, assets, dev, pages, dan sorces dan pindahkan ke xampp > htdocs > login > public > buat folder baru yaitu 'template' paste di folder tersebut.

![image](https://user-images.githubusercontent.com/62317647/87061725-52b77a00-c236-11ea-8fac-47496dfc94d2.png)

8. Kemudian di views buat folder baru dengan nama 'templates' dan buat file baru dengan nama content.php, header.php, footer.php, wrapper.php, login.php, register.php

![image](https://user-images.githubusercontent.com/62317647/87062173-e9843680-c236-11ea-9836-9f97789f467c.png)

9. Buka login > public > template > pages > buka file auth-login kemudian copy scriptnya dan paste pada login.php, kemudian bagi script menjadi 3 bagian header.php, footer.php, login.php

Header.php
![image](https://user-images.githubusercontent.com/62317647/87062651-8a72f180-c237-11ea-83f7-efcf4e5b463f.png)

Footer.php
![image](https://user-images.githubusercontent.com/62317647/87062730-a2e30c00-c237-11ea-9677-3f4c8d5d350d.png)

login.php
![image](https://user-images.githubusercontent.com/62317647/87062774-b2faeb80-c237-11ea-831f-4e1f21d3d8b0.png)
![image](https://user-images.githubusercontent.com/62317647/87062803-be4e1700-c237-11ea-9dfe-c92645f494c3.png)
![image](https://user-images.githubusercontent.com/62317647/87062845-ca39d900-c237-11ea-8c4d-05a64be0ed41.png)

10. Buka controllers lalu buka file baru dengan nama user.php kemudian buka views > templates > buka content.php ketik script seperti gambar dibawah ini

![image](https://user-images.githubusercontent.com/62317647/87063082-1127ce80-c238-11ea-885d-a47180a061b3.png)

11. Buka views > templates > buka wrapper.php tulis juga scriptnya seperti gambar dibawah ini 

![image](https://user-images.githubusercontent.com/62317647/87063205-3a485f00-c238-11ea-96da-01a2a520b3ff.png)

12. Buka controllers kemudian buka file user.php, ketik scriptnya.

![image](https://user-images.githubusercontent.com/62317647/87063333-6bc12a80-c238-11ea-8daf-5b1837421160.png)
![image](https://user-images.githubusercontent.com/62317647/87063358-72e83880-c238-11ea-81b8-08c1e29e8adc.png)

13. Configurasi bagian routes.php yaitu pada line 20 $routes->setDeafaultController('Home'); diubah menjadi $routes->setDeafaultController('user'); kemudian pada bagian line 34 $routes->get('/','Home::index'); diubah menjadi $routes->get('/','User::index');

![image](https://user-images.githubusercontent.com/62317647/87063897-25200000-c239-11ea-984e-c416e2b0d2e4.png)

14. Maka tampilan pada localhost/login seperti gambar dibawah ini 

![tampiln](https://user-images.githubusercontent.com/62317647/87063990-513b8100-c239-11ea-8bf3-cb9b8cee3dc2.PNG)

15. Kemudian untuk pembuatan registes, buka login > public > template > pages > buka file auth-register.html kemudian copy scriptnya dan paste pada file register.php, buka controllers kemudia buka file user.php dan ketikan script untuk pembuatan register. Dari line 18 sampai 47.

![image](https://user-images.githubusercontent.com/62317647/87064298-b68f7200-c239-11ea-8cd1-a3dd4f89d188.png)

16. Klik buat akun pada tampilan login lalu isi nama, email dan pass klik daftar

![image](https://user-images.githubusercontent.com/62317647/87064753-5a791d80-c23a-11ea-93b3-4ba0cadfbbf9.png)
![image](https://user-images.githubusercontent.com/62317647/87064838-75e42880-c23a-11ea-8aa0-00c105b3896f.png)

17. Apabila sudah klik daftar dan berhasil maka pada database secara otomatis akan langsung masuk datanya 

![image](https://user-images.githubusercontent.com/62317647/87065009-acba3e80-c23a-11ea-9843-7b4a5e569a0f.png)

19. Tulis email dan pass yang telah dibuat. jika email dan pass benar maka tampilanya seperti gambar dibawah ini 

![image](https://user-images.githubusercontent.com/62317647/87065162-e428eb00-c23a-11ea-8f7a-dacf08c9d843.png)
![image](https://user-images.githubusercontent.com/62317647/87065226-f7d45180-c23a-11ea-8cab-1275ff0f1abb.png)

20. Apabila pass yang dimasukan salah maka tampilanya seperti gambar dibawah ini

![image](https://user-images.githubusercontent.com/62317647/87065355-218d7880-c23b-11ea-919e-96114c1fdc44.png)




