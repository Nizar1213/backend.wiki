Langkah-langkah membuat Form-Login dan Register dengan Framework CodeIgniter
1. Buka web CodeIgniter download filenya, kemudian extract file tersebut pindahkan ke xampp > htdocs kemudian rename folder dengan login.
![1](https://user-images.githubusercontent.com/62334243/87088091-624ab900-c25e-11ea-82b9-27ff20e2c8bc.png)
![1 (1)](https://user-images.githubusercontent.com/62334243/87088088-6080f580-c25e-11ea-8503-e2d9caf9b7f4.png)

2. Aktifkan xampp controler Apache dan MySQL terlebih dahulu
![2](https://user-images.githubusercontent.com/62334243/87088094-624ab900-c25e-11ea-9a27-deba6a068869.png)

3. Buatlah databasenya, seperti gambar dibawah ini
![3](https://user-images.githubusercontent.com/62334243/87088095-62e34f80-c25e-11ea-808c-00288aa8b8fd.png)

4. Kemudian ke sublime text, lalu lakukan configurasi klik app > config > app.php, pada file app.php copy urlnya dan paste di line 26 menjadi public $baseURL = 'http://localhost/login/public/'; dan di line 38 public $indexPage = ''; indexpagenya kosongkan, lalu save.
![4](https://user-images.githubusercontent.com/62334243/87088098-637be600-c25e-11ea-932b-b3ec04fb4e03.png)

5. Configurasi database, buka database.php lalu di line 37 isi username dengan "Root" lalu di line 39 isi database sesuai dengan yang kita buat di awal yaitu "tekweb"
![5](https://user-images.githubusercontent.com/62334243/87088103-64147c80-c25e-11ea-9969-f99e7b373b00.png)

6. Kemudian pada dile env di rename menjadi .env script didalamnya di line 17 CI_ENVIRONMENT = production diubah menjadi CI_ENVIRONMENT = development
![6](https://user-images.githubusercontent.com/62334243/87088235-a342cd80-c25e-11ea-8e1b-caacf64d5b19.png)

7. Kemudian buka stisla-master yang telah di download dan copy folder github, assets, dev, pages, dan sorces dan pindahkan ke xampp > htdocs > login > public > buat folder baru yaitu 'template' paste di folder tersebut.
![7](https://user-images.githubusercontent.com/62334243/87088237-a473fa80-c25e-11ea-84de-41c5cc039a7b.png)

8. Kemudian di views buat folder baru dengan nama 'templates' dan buat file baru dengan nama content.php, header.php, footer.php, wrapper.php, login.php, register.php
![8](https://user-images.githubusercontent.com/62334243/87088239-a50c9100-c25e-11ea-9d41-db9e9d3b8b50.png)

9. Buka login > public > template > pages > buka file auth-login kemudian copy scriptnya dan paste pada login.php, kemudian bagi script menjadi 3 bagian header.php, footer.php, login.php

### HEADER
![9 header](https://user-images.githubusercontent.com/62334243/87088248-aa69db80-c25e-11ea-961c-6a01e7e0d6f8.png)
### FOOTER
![9 footer](https://user-images.githubusercontent.com/62334243/87088254-ac339f00-c25e-11ea-83ea-a04612cf8784.png)
### LOGIN
![9 login](https://user-images.githubusercontent.com/62334243/87088258-ae95f900-c25e-11ea-9154-6504bcbf865f.png)
![9 login lanjutan 1](https://user-images.githubusercontent.com/62334243/87088266-b05fbc80-c25e-11ea-927c-cc1c0197601d.png)
![9 login lanjutan 2](https://user-images.githubusercontent.com/62334243/87088278-b2c21680-c25e-11ea-8a29-d3c825c4d50f.png)

10. Buka controllers lalu buka file baru dengan nama user.php kemudian buka views > templates > buka content.php ketik script seperti gambar dibawah ini
![10](https://user-images.githubusercontent.com/62334243/87088281-b48bda00-c25e-11ea-9e95-f8e81e61412f.png)

11. Buka views > templates > buka wrapper.php tulis juga scriptnya seperti gambar dibawah ini
![11](https://user-images.githubusercontent.com/62334243/87088580-3976f380-c25f-11ea-8fdd-be4cedd80440.png)

12. Buka controllers kemudian buka file user.php, ketik scriptnya.
![12](https://user-images.githubusercontent.com/62334243/87088582-3a0f8a00-c25f-11ea-8ca5-826b9aac445b.png)
![12 lanjutan](https://user-images.githubusercontent.com/62334243/87088589-3e3ba780-c25f-11ea-9eca-73c2376c5cba.png)

13. Configurasi bagian routes.php yaitu pada line 20 $routes->setDeafaultController('Home'); diubah menjadi $routes->setDeafaultController('user'); kemudian pada bagian line 34 $routes->get('/','Home::index'); diubah menjadi $routes->get('/','User::index');
![13](https://user-images.githubusercontent.com/62334243/87088591-3e3ba780-c25f-11ea-9b92-91e2793aa962.png)

14. Maka tampilan pada localhost/login seperti gambar dibawah ini
![14](https://user-images.githubusercontent.com/62334243/87088594-3ed43e00-c25f-11ea-896e-41de229c3ed1.png)

15. Kemudian untuk pembuatan registes, buka login > public > template > pages > buka file auth-register.html kemudian copy scriptnya dan paste pada file register.php, buka controllers kemudia buka file user.php dan ketikan script untuk pembuatan register. Dari line 18 sampai 47.
![15](https://user-images.githubusercontent.com/62334243/87088597-41369800-c25f-11ea-9673-76644609eeeb.png)

16. Lalu klik pada bagian 'Buat Akun Baru' pada halaman login, dan tampilan akan seperti ini
![16](https://user-images.githubusercontent.com/62334243/87088598-41cf2e80-c25f-11ea-9b84-6c84a9d5088b.png)

17. Setelah itu masukan email dan password yang telah di buat. Maka tampilan nya akan seperti ini, jika email dan password yang dimasukan benar.
![17](https://user-images.githubusercontent.com/62334243/87089364-8ad3b280-c260-11ea-8b85-fe4627e392ff.png)

18. .Apabila email dan password yang dimasukan salah maka tampilan nya akan seperti ini.
![18](https://user-images.githubusercontent.com/62334243/87089369-8c04df80-c260-11ea-8c6f-4829860125ae.png)