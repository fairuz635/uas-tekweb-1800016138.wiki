MUHAMMAD FAIRUZ BAHRAIN
1800016138/TEKWEB LANJUT C

Membuat web aplikasi menggunakan AngularJs (front-end) dan CodeIgniter (back-end) untuk memenuhi UAS Tekweb Lanjut.

1. Membuat folder angular baru terlebih dahulu dengan menuliskan (ng new nama folder)
![image](https://user-images.githubusercontent.com/62319813/88664228-f645cd00-d106-11ea-8319-5e922a982ef0.png)

2. Menginstall material design pada projek angular seperti ini
![image](https://user-images.githubusercontent.com/62319813/88664471-5177bf80-d107-11ea-832d-362c8bf58add.png)

3. Membuat komponen baru yang dibutuhkan dalam web nanti dengan menuliskan:
ng g c login = untuk halaman login
ng g c home = untuk halaman home
ng g c tambah = untuk dialog tambah data
ng g c hapus = untuk dialog hapus
![image](https://user-images.githubusercontent.com/62319813/88664672-9e5b9600-d107-11ea-885e-9fdf7039c93a.png)

4. Jika berhasil maka folder akan muncul dengan sendiri
![image](https://user-images.githubusercontent.com/62319813/88670159-f053ea00-d10e-11ea-9f02-1599c58d71f0.png)

5. Kemudian membuat file material.ts pada folder app, dan masukan kode seperti ini
![image](https://user-images.githubusercontent.com/62319813/88670364-2abd8700-d10f-11ea-99ef-541cacccd5f3.png)
![image](https://user-images.githubusercontent.com/62319813/88670382-301ad180-d10f-11ea-8a49-215668be0e40.png)

6. di file app.module.ts tambahkan kode seperti ini
![image](https://user-images.githubusercontent.com/62319813/88670520-5d677f80-d10f-11ea-8e0f-5652b22f06cf.png)

7. Pada app.routing.module.ts tambahkan kode seperti ini
![image](https://user-images.githubusercontent.com/62319813/88670708-969fef80-d10f-11ea-80f5-6497f7e47231.png)

8. app.component.html ubahlah seperti ini
![image](https://user-images.githubusercontent.com/62319813/88670833-c18a4380-d10f-11ea-9d77-8a64c56658bc.png)

9. di login.component.html juga diganti
![image](https://user-images.githubusercontent.com/62319813/88670953-ea123d80-d10f-11ea-9a55-c06a1c7e993d.png)

10. menambahkan kode fungsi di login.component.ts
![image](https://user-images.githubusercontent.com/62319813/88671076-10d07400-d110-11ea-9c28-33e80c07dd7d.png)

11. di login.component.css juga ubahlah
![image](https://user-images.githubusercontent.com/62319813/88671173-2e054280-d110-11ea-8cb7-0d27c8bf8a17.png)

12. hasil untuk halaman login
![image](https://user-images.githubusercontent.com/62319813/88671291-53924c00-d110-11ea-9f75-4fb9b614e29f.png)

13. pada home.component.html ubahlah kodenya seperti ini
![image](https://user-images.githubusercontent.com/62319813/88671639-bd125a80-d110-11ea-87f0-39b3515eb1c9.png)

14. kode untuk home.component.css
![image](https://user-images.githubusercontent.com/62319813/88671732-da472900-d110-11ea-8951-3a226859b70a.png)

15. serta hom.component.ts
![image](https://user-images.githubusercontent.com/62319813/88671800-efbc5300-d110-11ea-95f8-489637e7f4a5.png)

16. mengubah kodingan pada tambah.component.html
![image](https://user-images.githubusercontent.com/62319813/88672365-90127780-d111-11ea-9fba-59532f53f620.png)

17. ubah juga di tambah.component.css
![image](https://user-images.githubusercontent.com/62319813/88672109-49248200-d111-11ea-9a3c-76763c7a6be2.png)

18.  ubah juga di tambah.component.ts
![image](https://user-images.githubusercontent.com/62319813/88672179-5e99ac00-d111-11ea-81ed-c6cb0de42bca.png)

19. halaman tambah
![image](https://user-images.githubusercontent.com/62319813/88672432-a6203800-d111-11ea-8116-f7a21a0ea7a3.png)

20. kode pada hapus.component.html
![image](https://user-images.githubusercontent.com/62319813/88672797-1464fa80-d112-11ea-94f7-2950e73c143d.png)

21.kode untuk hapus.component.css dan hapus.component.ts
![image](https://user-images.githubusercontent.com/62319813/88673007-50985b00-d112-11ea-88b1-58d5082ec78d.png)
![image](https://user-images.githubusercontent.com/62319813/88673035-59892c80-d112-11ea-94cf-e20ed598b9ae.png)

22. halaman hapus
![image](https://user-images.githubusercontent.com/62319813/88680224-76c1f900-d11a-11ea-93c5-a2588cb14494.png)

23. Kemudian membuat rest-api dengan framework codeIgniter, pertama kita buat database seperti dibawah ini
![image](https://user-images.githubusercontent.com/62319813/88674155-acafaf00-d113-11ea-9be7-053dd7e65c14.png)

24. selanjutnya config/database.php configurasikan menjadi seperti ini agar dapat membaca database uas-tekweb
![image](https://user-images.githubusercontent.com/62319813/88674460-09ab6500-d114-11ea-9ad3-25b266f7a47d.png)

25. membuat controller baru bernama universitas.php dan masukan codingan fungsi CRUD seperti berikut
![image](https://user-images.githubusercontent.com/62319813/88675538-3a3fce80-d115-11ea-83bb-9e035f5809ae.png)

26. kemudian jika sudah pada config/config.php ubah link base_url menjadi seperti ini
![image](https://user-images.githubusercontent.com/62319813/88675702-65c2b900-d115-11ea-82e7-9635fae40986.png)

27. integrasikan project angular yang sudah dibuat dengan rest-api yang sudah dikonfigurasi. pada project daftar universitas di buat services api dengan perintah  ng g service api

28. Menghidupkan XAMPP terlebih dahulu untuk menjalankan projeknya
![image](https://user-images.githubusercontent.com/62319813/88675922-a91d2780-d115-11ea-9b99-23b5d836ed8f.png)

29. tuliskan ng s pada cmd
![image](https://user-images.githubusercontent.com/62319813/88676107-e41f5b00-d115-11ea-863f-86ef6ab72336.png)

30. hasilnya
![image](https://user-images.githubusercontent.com/62319813/88680156-601ba200-d11a-11ea-9c65-126595ed286e.png)


