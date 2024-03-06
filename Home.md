Welcome to the Algoritma-dan-Struktur-Data wiki!
# Pengenalan Kepada Algoritma 
Bab ini mencakup :
* Dasar dari seluruh buku
* Menulis algoritma pencarian pertama yaitu pada Binary Search
* Mempelajari running time dari suatu algoritma (Big O Notation)

###  PERKENALAN
Algoritma merupakan sekumpulan instruksi untuk mengerjakan suatu perintah. Buku ini akan menjelaskan beberapa algoritma yang dipilih karena mereka cepat dan dapat menyelesaikan permasalahan yang menarik. Algoritma yang disertakan dalam buku ini dapat diimplementasikan dalam bahasa pemrograman yang kalian suka, tapi akan lebih menekankan implementasi pada bahasa pemrograman python. Perlu diingat, implementasi dari suatu algoritma dapat dibilang tidak berguna jika tidak memahami kemampuan antar algoritma. 

### BINARY SEARCH
Binary Search merupakan sebuah algoritma, dimana input dari binary search merupakan sejumlah elemen yang terurut secara alfabetik. Jika elemen yang ingin kita cari terdapat pada list yang terurut tersebut, maka binary search akan mengembalikan ke lokasi dari elemen tersebut. Jika elemen yang dicari tidak ditemukan, maka binary search akan mengembalikan nilai null. 
Contoh study case permasalahan pencarian, tebak pilihan angka saya antara 1-100 dengan percobaan seminimal mungkin, pada setiap tebakan saya akan beritahu apakah tebakan tersebut lebih tinggi, lebih rendah, atau tepat. Semisal kalian menebak dari angka 1,2,3,4...,dst. Maka kira-kira akan menjadi seperti ini :

![Screenshot 2024-03-06 224040](https://github.com/AthayaAlfarabi/Algoritma-dan-Struktur-Data/assets/162424152/224729d0-e317-4723-8370-d20c23910c30)

Ketika kalian menebak angka 1, karena itu bukan pilihan angka saya dan lebih rendah dari pilihan saya maka saya bilang terlalu rendah, begitupun seterusnya hingga angka yang dicari ditemukan, ini dikenal dengan Simple Search dimana setiap tebakan kalian hanya mengeliminasi satu angka. Jika angka yang saya pilih adalah 99, maka kalian memerlukan 99 kali percobaan untuk menemukannya. Maka dari itu, digunakanlah teknik Binary Search. Dimulai dari angka 50 yaitu merupakan nilai tengah. Jika angka 50 merupakan tebakan yang tetap salah dan masih lebih rendah, namun kalian sudah mengeliminasi setengah angka-angkanya. Setelah diketahui 1-50 adalah lebih rendah, maka tebakan selanjutnya adalah 75 dimana angka tersebut merupakan nilai tengah dari 51-100. Ketika saya bilang terlalu tinggi, namun lagi-lagi kalian sudah mengeliminasi setengah dari angka-angkanya. Teknik Binary Search adalah kalian menebak angka tengahnya sehingga kalian selalu mengeliminasi setangah dari angka yang diberikan. Berikutnya adalah angka 63 yang merupakan diantara 50 dan 75 dan masih terbilang tinggi, maka tebakan selanjutnya merupakan 57 dan didapatkan bahwa itu merupakan angkanya. 

Simple Search dapat membutuhkan hingga 240,000 langkah jika kata yang kalian cari berada di halaman terakhir pada suatu buku, namun pada setiap langkah pada Binary Search, kalian memangkas kata yang kalian cari menjadi setengahnya hingga kalian sampai pada satu kata yang dicari sehingga jika dibandingkan dengan Simple Search, Binary Search hanya membutuhkan 18 langkah. Secara umum, untuk elemen sejumlah n, maka pada Binary Search akan membutuhkan log2n tahapan pada kondisi terburuknya dimana pada Simple Search akan membutuhkan n tahapan. 

### Logaritma
Logaritma merupakan kebalikan eksponensial.

![Screenshot 2024-03-06 231241](https://github.com/AthayaAlfarabi/Algoritma-dan-Struktur-Data/assets/162424152/dc85e163-9f27-4400-b914-17a5c96ac13c)

* Jika terdapat 1024 elemen, menggunakan Binary Search hanya memerlukan 10 pemeriksaan, sedangkan Simple Search memerlukan 1024 pemeriksaan.
* Konsep logaritma disebutkan penting untuk memahami topik lebih jauh.
* Manfaat menggunakan pencarian biner untuk daftar yang diurutkan dijelaskan, seperti pencarian lebih cepat.
* Implementasi pencarian biner dengan Python diperkenalkan.

![Screenshot 2024-03-06 233053](https://github.com/AthayaAlfarabi/Algoritma-dan-Struktur-Data/assets/162424152/049095e1-77f4-4ea5-930a-ecabc17233db)

Cara menemukan index tengah adalah dengan menambahkan index terendah dengan index tertinggi dan dibagi dengan 2. Nilai dari index tengah secara otomatis akan dibulatkan kebawah.

### Binary Search pada Python
![Screenshot 2024-03-06 233349](https://github.com/AthayaAlfarabi/Algoritma-dan-Struktur-Data/assets/162424152/16e27955-0a48-454f-9c04-8c9f6747ad47)

### Running Time 
Pada umumnya kalian perlu memilih algoritma yang paling efisien, untuk mengoptimalkan waktu atau tempat. Linear time merupakan maksimum percobaan sesuai dengan ukuran listnya. Binary search berjalan pada logarithmic time

### Big O Notation
Big O Notation merupakan notasi yang spesial yang memberitahu seberapa cepat suatu algoritma berjalan. Big O tidak menyatakan kecepatannya dalam bentuk detik. Big O membiarkanmu membandingkan beberapa macam operasi dan juga memberitahu seberapa cepat algoritmanya berkembang. 

![Screenshot 2024-03-07 001507](https://github.com/AthayaAlfarabi/Algoritma-dan-Struktur-Data/assets/162424152/2932e8ac-ff1b-4c62-bf79-265c8d620955)

Disini akan ditunjukkan jumlah operasi suatu algoritma akan membuatnya. Disebut Big O dikarenakan diletakkannya huruf O besar didepan jumlah operasinya. 
