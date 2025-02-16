# BLYNK

> Buatlah akun terlebih dahulu, jika ingin mempunyai akses terhadap blynk.

## Macam Konfigurasi Dasar yang harus dipahami

### Konfigurasi Datastreams di Blynk

- Developer Zone
- Masuk ke Template Proyek
- Pilih proyek yang telah Anda buat sebelumnya (misalnya "ABDI PESANTREN").
- Pilih menu Datastreams
- Klik "Edit" di pojok kanan atas
- Klik "New Datastream"
- Sesuaikan Pin dengan kebutuhan
- Lengkapi konfigurasi sesuai kebutuhan
- Save and Apply

> **Detail Konfigurasi**
>  
> Pilih Pin Virtual :
Pilih Virtual Pin yang sesuai (misalnya V1).
Pastikan pin ini sesuai dengan pin yang digunakan dalam kode Arduino (Blynk.virtualWrite(V1, distance)).
>
> Isi Nama Datastream :
Beri nama yang deskriptif, misalnya "Distance" .
>
> Pilih Tipe Data :
Pilih Integer atau Float , tergantung pada tipe data yang dikirim oleh ESP32.
Untuk sensor ultrasonik, gunakan Integer karena jarak biasanya berupa bilangan bulat.
>
> Tambahkan Satuan (Opsional) :
Masukkan satuan data, misalnya "cm" untuk jarak.
>
> Simpan Datastream :
Klik tombol "Save" untuk menyimpan konfigurasi Datastream.

#### Jenis Pin dan Fungsinya

| **Jenis Pin** | **Fungsi** |
|:-------------:|:----------:|
| Virtual Pin (Vx) | Komunikasi fleksibel antara aplikasi dan ESP32, bisa diprogram sesuai kebutuhan. |
| Enum Pin | Memudahkan pengelolaan pin dengan memberi nama label tertentu. |
| Digital Pin (Dx) | Untuk mengontrol perangkat ON/OFF seperti LED atau relay. |
| Analog Pin (Ax) | Untuk membaca nilai dari sensor yang mengeluarkan data analog. |

### Konfigurasi Web Dashboard

- Developer Zone
- Masuk ke Template Proyek
- Pilih menu Web Dashboard
- Klik "Edit" di pojok kanan atas
- Akan ada banyak "Widget Box", pilihlah sesuai kebutuhan. seret ke bagian dashboard jika ingin ditambahkan
- Klik setting pada widget baru
- Choose datastreams sesuai kebutuhan
- Jika sudah cukup dan sesuai, Save - Save and Apply


## Mengontrol

### Buzzer - Blynk

#### Source code :
```c
#define BLYNK_TEMPLATE_ID "TMPL6FUGqaem3"
#define BLYNK_TEMPLATE_NAME "ABDI PESANTREN"
#define BLYNK_AUTH_TOKEN "RtArMYNEP17UsTnh4TErOpBjbg0Dxx69"
#define BLYNK_PRINT Serial

#include <WiFi.h>
#include <BlynkSimpleEsp32.h>

// Pin untuk buzzer
#define BUZZER_PIN 16

// Konfigurasi Wi-Fi
char auth[] = BLYNK_AUTH_TOKEN; // Token autentikasi Blynk
char ssid[] = "ARSENIOO";       // Nama jaringan Wi-Fi
char pass[] = "Molasnio17";     // Password jaringan Wi-Fi

void setup()
{
  // Inisialisasi komunikasi serial untuk debugging
  Serial.begin(115200);

  // Hubungkan ESP32 ke Wi-Fi dan Blynk
  Blynk.begin(auth, ssid, pass);

  // Inisialisasi pin untuk buzzer
  pinMode(BUZZER_PIN, OUTPUT);
  digitalWrite(BUZZER_PIN, LOW); // Pastikan buzzer mati saat startup
}

void loop()
{
  // Jalankan proses Blynk
  Blynk.run();
}

// Fungsi untuk mengontrol buzzer dari Button di Blynk
BLYNK_WRITE(V0) // Button Widget untuk Buzzer pada Virtual Pin V0
{
  int buttonState = param.asInt(); // Baca nilai dari Button (0 atau 1)
  if (buttonState == 1) {
    digitalWrite(BUZZER_PIN, HIGH); // Hidupkan buzzer
    Serial.println("Buzzer ON");
  } else {
    digitalWrite(BUZZER_PIN, LOW);  // Matikan buzzer
    Serial.println("Buzzer OFF");
  }
}
```

Penjelasan Tambahan :
- `Serial.begin(115200)` : Menginisialisasi komunikasi serial dengan baud rate 115200 untuk debugging.
- `Blynk.begin(auth, ssid, pass)` : Menghubungkan ESP32 ke Wi-Fi dan Blynk menggunakan token autentikasi.
- `pinMode(BUZZER_PIN, OUTPUT)` : Mengatur pin buzzer sebagai output.
- `digitalWrite(BUZZER_PIN, LOW)` : Memastikan buzzer dalam keadaan mati saat perangkat dinyalakan.
- `BLYNK_WRITE(V0)` : Fungsi ini dipicu ketika ada data dikirim ke Virtual Pin V0 di aplikasi Blynk.
- `param.asInt()` : Membaca nilai dari widget Button di aplikasi Blynk (0 untuk OFF, 1 untuk ON).
- `digitalWrite(BUZZER_PIN, HIGH/LOW)` : Menghidupkan atau mematikan buzzer berdasarkan nilai dari Button.
- `Serial.println()` : Menampilkan status buzzer di Serial Monitor untuk debugging.

#### Konfigurasi Aplikasi Blynk
> Tambahkan Widget Button
Di aplikasi Blynk, tambahkan widget Button ke dashboard.
<br> Atur konfigurasi sebagai berikut:
- Pin : Virtual Pin V0.
- Mode : Pilih Switch (untuk on/off).
- Label : Misalnya "Buzzer Control".

#### Hasil Akhir
- Ketika tombol di aplikasi Blynk ditekan (ON), buzzer akan menyala.
- Ketika tombol dilepas (OFF), buzzer akan mati.

## Memantau

### Ultrasonik - Blynk

#### Source Code :
```c
#define BLYNK_TEMPLATE_ID "ganti-ID-mu"
#define BLYNK_TEMPLATE_NAME "ganti juga yg ini"
#define BLYNK_AUTH_TOKEN "ini juga"

#define BLYNK_PRINT Serial
#include <WiFi.h>
#include <BlynkSimpleEsp32.h>

// Pin untuk sensor ultrasonik
#define TRIG_PIN 5
#define ECHO_PIN 18

// Konfigurasi Wi-Fi
char auth[] = BLYNK_AUTH_TOKEN; // Token autentikasi Blynk
char ssid[] = "....";       // Nama jaringan Wi-Fi
char pass[] = "....";     // Password jaringan Wi-Fi

void setup()
{
  // Inisialisasi komunikasi serial untuk debugging
  Serial.begin(115200);

  // Hubungkan ESP32 ke Wi-Fi dan Blynk
  Blynk.begin(auth, ssid, pass);

  // Inisialisasi pin untuk sensor ultrasonik
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
}

void loop()
{
  // Jalankan proses Blynk
  Blynk.run();

  // Baca data dari sensor ultrasonik
  long duration, distance;
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  duration = pulseIn(ECHO_PIN, HIGH);
  distance = duration * 0.034 / 2; // Konversi waktu ke jarak dalam cm

  // Kirim data jarak ke Blynk (Virtual Pin V1)
  Blynk.virtualWrite(V1, distance);

  // Debugging: Tampilkan data jarak di Serial Monitor
  Serial.print("Jarak: ");
  Serial.print(distance);
  Serial.println(" cm");

  // Delay sebelum pembacaan berikutnya
  delay(1000);
}
```

Penjelasan Tambahana :
- `Blynk.run()` : Menjalankan proses Blynk untuk menjaga koneksi tetap aktif.
- `digitalWrite(TRIG_PIN, LOW/HIGH)` : Mengirim sinyal trigger ke sensor ultrasonik.
- `pulseIn(ECHO_PIN, HIGH)` : Membaca durasi pantulan sinyal echo.
- `distance = duration * 0.034 / 2` : Menghitung jarak dalam sentimeter berdasarkan durasi pantulan.
- `Blynk.virtualWrite(V1, distance)` : Mengirim data jarak ke Virtual Pin V1 di aplikasi Blynk.
- `Serial.print()` : Menampilkan data jarak di Serial Monitor untuk debugging.
- `delay(1000)` : Memberikan jeda 1 detik antara setiap pembacaan.
- 

#### Konfigurasi Aplikasi Blynk
> Tambahkan Widget Gauge atau Value Display :
Di aplikasi Blynk, tambahkan widget Gauge atau Value Display .
<br> Atur konfigurasi sebagai berikut:
- Pin : Virtual Pin V1.
- Label : "Distance (cm)".
- Range : Sesuaikan dengan rentang jarak yang ingin dipantau (misalnya 0–500 cm).

#### Hasil Akhir
- Data jarak dari sensor ultrasonik akan ditampilkan di widget Gauge atau Value Display di aplikasi Blynk.


## Mengontrol dan Memantau

### Servo - Blynk

Source Code :
```c
#define BLYNK_TEMPLATE_ID "ganti-ID-mu"
#define BLYNK_TEMPLATE_NAME "ganti juga yg ini"
#define BLYNK_AUTH_TOKEN "ini juga"

#define BLYNK_PRINT Serial
#include <WiFi.h>
#include <BlynkSimpleEsp32.h>
#include <ESP32Servo.h>

// Konfigurasi Wi-Fi
char auth[] = BLYNK_AUTH_TOKEN; // Token autentikasi Blynk
char ssid[] = "....";       // Nama jaringan Wi-Fi
char pass[] = "....";     // Password jaringan Wi-Fi

// Inisialisasi objek servo
Servo servo1;

void setup()
{
  // Inisialisasi komunikasi serial untuk debugging
  Serial.begin(115200);
  // Hubungkan ESP32 ke Wi-Fi dan Blynk
  Blynk.begin(auth, ssid, pass);
  // Hubungkan servo ke pin GPIO 2
  servo1.attach(2);
}

void loop()
{
  // Jalankan proses Blynk
  Blynk.run();
}

// Fungsi untuk mengendalikan servo dari Slider di Blynk
BLYNK_WRITE(V0) // Slider Widget untuk Servo pada Virtual Pin V0
{
  int pos1 = param.asInt(); // Baca nilai dari Slider (0-180)
  servo1.write(pos1);       // Gerakkan servo ke posisi yang ditentukan
  Blynk.virtualWrite(V1, pos1); // Kirim nilai posisi ke Virtual Pin V1
}
```

Penjelasan Tambahan :
- `Servo servo1` : Membuat objek servo1 untuk mengontrol servo motor.
- `Serial.begin(115200)` : Menginisialisasi komunikasi serial dengan baud rate 115200 untuk debugging.
- `Blynk.begin(auth, ssid, pass)` : Menghubungkan ESP32 ke Wi-Fi dan Blynk menggunakan token autentikasi.
- `servo1.attach(2)` : Menghubungkan servo motor ke pin GPIO 2 pada ESP32.
- `Blynk.run()` : Fungsi ini menjaga koneksi antara ESP32 dan Blynk tetap aktif. Harus dipanggil di dalam loop utama.
- `BLYNK_WRITE(V0)` : Fungsi ini dipicu ketika ada data dikirim ke Virtual Pin V0 di aplikasi Blynk.
- `int pos1 = param.asInt()` : Membaca nilai dari widget Slider di aplikasi Blynk.
- `servo1.write(pos1)` : Menggerakkan servo ke posisi yang sesuai dengan nilai dari Slider.
- `Blynk.virtualWrite(V1, pos1)` : Mengirim nilai posisi servo ke Virtual Pin V1 untuk ditampilkan di widget seperti Value Display atau Gauge.

#### Konfigurasi Aplikasi Blynk
Tambahkan Widget Slider :
<br>Di aplikasi Blynk, tambahkan widget Slider.
Atur konfigurasi sebagai berikut:
- Pin : Virtual Pin V0.
- Range : 0 hingga 180 (sesuai dengan rentang sudut servo).
- Label : "Sudut Servo".

Tambahkan Widget Value Display :
<br>Tambahkan widget Value Display untuk memantau posisi servo.
Atur konfigurasi sebagai berikut:
- Pin : Virtual Pin V1.
- Label : "Posisi Terkini".

#### Hasil Akhir
Ketika pengguna menggeser Slider di aplikasi Blynk, servo akan bergerak ke sudut yang sesuai.
Nilai posisi servo akan ditampilkan di widget Value Display atau Gauge di aplikasi Blynk.