# labpy03
### NAMA : SHOFI AULIANDA
### NIM : 312510183
### KELAS : TI.25.A2
### Laporan hasil praktikum 3

### Latihan 1 :     

## Code Program :     
<img width="317" height="244" alt="image" src="https://github.com/user-attachments/assets/2e6330b9-2d93-46db-b2d4-67c6e5bd9eeb" />

## Output
<img width="588" height="170" alt="image" src="https://github.com/user-attachments/assets/787905ef-dd12-48bf-9db5-f8afb6dfdd23" />

## Penjelasan Program : 
Alur Algoritma Program

1. Mulai program
   
2. Import fungsi random() dari modul random
Fungsi random() digunakan untuk menghasilkan bilangan acak antara 0 dan 1.

3. Minta input dari pengguna berupa jumlah bilangan acak yang ingin ditampilkan → disimpan dalam variabel n

4. Inisialisasi variabel penghitung (misalnya i = 0) untuk perulangan.

5. Gunakan perulangan (kombinasi while dan for):

      Selama i < n, lakukan:

      Panggil fungsi random() untuk menghasilkan bilangan acak.

      Jika nilai acak tersebut kurang dari 0.5, tampilkan ke layar.

      Tambahkan nilai i setiap kali data valid ditampilkan.

6. Setelah selesai menampilkan n bilangan acak, tampilkan pesan "Selesai".

7. Akhiri program.

### Latihan 2

## Code Program : 
<img width="492" height="322" alt="image" src="https://github.com/user-attachments/assets/78084a0b-268b-4ca6-aa57-b2483904085e" />

## Output : 
<img width="585" height="172" alt="image" src="https://github.com/user-attachments/assets/e839fdd3-0cdf-4cce-a389-24e8ad5a5f63" />

## Penjelasan Program : 
Alur Algoritma Program

1. Mulai program

2. Inisialisasi variabel:

   modal = 100000000 (modal awal 100 juta)

   total_laba = 0 (penampung total laba)

3. Lakukan perulangan dari bulan 1 hingga bulan 8

   Jika bulan ke-1 atau ke-2 → laba = 0

   Jika bulan ke-3 atau ke-4 → laba = 1% × modal

   Jika bulan ke-5, ke-6, atau ke-7 → laba = 5% × modal

   Jika bulan ke-8 → laba = 2% × modal

4. Tampilkan laba setiap bulan

5. Tambahkan laba bulan tersebut ke total_laba

6. Setelah perulangan selesai, tampilkan total laba seluruhnya

7. Selesai

### Latihan 3

## Code Program :  
<img width="528" height="371" alt="image" src="https://github.com/user-attachments/assets/ee525e10-a4b4-46b1-a81d-72dd1eaf40b2" />

## Output : 
<img width="599" height="303" alt="image" src="https://github.com/user-attachments/assets/d1790abd-47ca-4a58-9e19-7282652978ec" />

## Penjelasan Program : 
Alur Algoritma Program

1. Mulai program

2. Inisialisasi variabel saldo = 1000000 (saldo awal Rp 1.000.000)

3. Masuk ke perulangan while True:

   Tampilkan saldo saat ini.

   Tampilkan menu:

      1. Tarik uang

      2. Keluar

4. Minta input pengguna (menu):

     Jika menu == 1:

          Minta input jumlah penarikan.

          Jika jumlah > saldo → tampilkan pesan “Saldo tidak cukup!”

          Jika jumlah ≤ saldo → kurangi saldo dengan jumlah penarikan, tampilkan “Penarikan berhasil!”

          Jika saldo == 0 → tampilkan pesan “Saldo habis” dan keluar dari program.

          Jika menu == 2 → tampilkan pesan “Terima kasih telah menggunakan ATM!” dan keluar dari program.

     Jika input bukan 1 atau 2 → tampilkan “Menu tidak valid”.

5. Ulangi hingga pengguna memilih keluar atau saldo habis.

6. Selesai
















