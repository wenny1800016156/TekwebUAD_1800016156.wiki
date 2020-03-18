Welcome to the TekwebUAD_1800016156 wiki!
Node.js adalah perangkat lunak yang didesain untuk mengembangkan aplikasi berbasis web dan ditulis dalam sintaks bahasa pemrograman JavaScript. Bila selama ini kita mengenal JavaScript sebagai bahasa pemrograman yang berjalan di sisi client / browser saja, maka Node.js ada untuk melengkapi peran JavaScript sehingga bisa juga berlaku sebagai bahasa pemrograman yang berjalan di sisi server, seperti halnya PHP, Ruby, Perl, dan sebagainya. Node.js dapat berjalan di sistem operasi Windows, Mac OS X dan Linux tanpa perlu ada perubahan kode program. Node.js memiliki pustaka server HTTP sendiri sehingga memungkinkan untuk menjalankan server web tanpa menggunakan program server web seperti Apache atau Nginx.

Cara Node.js bekerja :
Berbeda dengan bahasa pemrograman sisi server pada umumnya yang bersifat blocking, Node.js bersifat non-blocking, sebagaimana halnya JavaScript bekerja. Node.js berjalan dengan basis event (event-driven). Maksud dari Blocking secara sederhana adalah, bahwa suatu kode program akan dijalankan hingga selesai, baru kemudian beralih ke kode program selanjutnya.
Misalkan kita memiliki program dengan algoritma berikut:

Terima rekues untuk halaman blog
1. ambil data blog dari database
2. tulis html berisi data blog
3. kirim respon ke klien
Bila kita menggunakan bahasa pemrograman blocking yang bersifat multi-thread, pada poin kedua saat program mengambil data dari database selama jangka waktu tertentu pada satu thread, maka thread lain yang disiapkan untuk menjalankan poin ketiga (yakni menulis data dari database ke dalam bentuk HTML) tidak akan dijalankan hingga thread untuk poin kedua mengembalikan data. Ini sebenarnya bukan masalah karena CPU menjalankan proses dengan sangat cepat. Hanya saja, Node.js dengan single-threaded-nya melakukan dengan cara yang berbeda.

Node.js, alih-alih mengalokasikan thread untuk setiap poin, dia hanya akan membuat thread hanya apabila ada event yang membutuhkan hal tersebut. Contohnya untuk kasus di atas, ketika program mengambil data dari database, program hanya akan membuat thread atau dengan kata lain mulai memproses poin ketiga hanya apabila data dari database sudah diterima, menggunakan callback. Selain itu, bila ada proses lain yang tidak tergantung pada data tadi, maka proses tersebut akan dijalankan tanpa harus menunggu pengambilan data selesai.

Langkah - langkah menginstal Node.js:
Langkah 1 : Download NodeJS
Bagi pengguna Windows, NodeJS Installer tersedia pada situs resmi NodeJS, yakni dialamat https://nodejs.org/download/. Pilih Windows Installer dan jangan lupa untuk menyesuaikan kondisi versi Windows pembaca, apakah sistem dengan 32 bit atau 64 bit
![nodejs](https://user-images.githubusercontent.com/62325265/76935011-e29d8500-6922-11ea-88ab-7fc3947cfccb.png)
Langkah 2 : Memasang NodeJS
Cukup mudah memasang NodeJS pada komputer dengan spesifikasi Windows begitu juga Linux. Pada praktik ini Penulis menggunakan OS Windows 7. Berikut adalah detail langkah-langkah yang perlu pembaca ketahui
Lakukan instalasi step by step seperti biasa.
Sesampai pada bagian Custom Setup, pembaca perlu berhenti sejenak dan memahami bahwa Installer NodeJS akan melakukan pengesetan otomatis Path NPM / Node pada environment variable Windows.
Langkah 3 : Cek Instalasi NodeJS
Untuk melakukan verifikasi apakah NodeJS / NPM telah terpasang dengan sempurna di Windows, pembaca hanya cukup membuka CMD (Command Line) Windows dan mengetikkan perintah npm  kemudian Enter.
Langkah 4 : Mengetes Servis NodeJS
![satu](https://user-images.githubusercontent.com/62325265/76935022-e7facf80-6922-11ea-8e9a-41f655f23005.png)
Perlu pembaca ketahui bahwa selain berupa Framework, NodeJS juga memiliki web server sendiri yang terpasang otomatis setelah instalasi NodeJS berhasil. Pembaca tidak perlu melakukan instalasi web server semacam XAMPP ataupun AppServ untuk melakukan uji coba ini.
![dua](https://user-images.githubusercontent.com/62325265/76935033-ec26ed00-6922-11ea-854b-8b0dff0315c8.png)
Buat folder baru di dalam folder Documents user dengan nama NodeTest atau apapun
Buka editor kesukaan pembaca dan tulis kode berikut :
var http = require('http');
http.createServer(function (req, res) {
  res.writeHead(200, {'Content-Type': 'text/html'});
  res.end('Hello John\n');
}).listen(9001, '127.0.0.1');
console.log('Server running at http://127.0.0.1:9001/');
Simpan di dalam folder yang tadi telah pembaca buat dengan nama index.js atau terserah pembaca (dengan catatan harus berekstensi .js).
Buka CMD dan masuklah ke folder yang telah pembaca buat melalui Command CMD (Asumsikan bahwa default folder saat CMD dibuka pertama kali adalah C:\User\[Computer Name]\)
Setelah berhasil masuk ke dalam foder NodeTest kemudian ketik perintah berikut :
node index.js
Buka browser dan masuklah ke alamat http://127.0.0.1:9001 atau http://localhost:9001 Jika seperti demikian, maka pembaca telah berhasil melakukan instalasi NodeJS secara sempurna di sistem operasi Windows
