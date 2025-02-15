# Prepare Software

## Setup Arduino IDE

### Install Arduino IDE dan Additional Board Manager

- Download Sketch Arduino IDE pada websitehttps://www.arduino.cc/en/software
- Setelah menjalankan installernya (.exe), klik pada pilihan “I Agree”
- Pilih semua opsi, dan klik next
- Pilih folder
- Tunggu hingga proses ekstrak selesai
- Pada proses instalasi berlangsung akan muncul pilihan untuk install driver, `klik tombol “Install”`
- Proses instalasi selesai, klik close
- Buka Arduino IDE
- Pada Arduino IDE pada menu File > Preference, tambahkan
`https://dl.espressif.com/dl/package_esp32_index.json`di “Additional Board
Manager URLs”
- Lalu buka board manager pada menu Tools > Board > Boards Manager
- Lakukan pencarian esp32 dan klik install
- Pilih Port yang sesuai dengan port pada device manager (COM port) `Sesuaikan pada IDE`



# Code ESP32

## Ultrasonik

### Membaca Jarak menggunakan sensor ultrasonik :

```c
#define TRIG_PIN 5
#define ECHO_PIN 18

void setup() {
    Serial.begin(115200);
    pinMode(TRIG_PIN, OUTPUT);
    pinMode(ECHO_PIN, INPUT);
}

void loop() {
    // Mengirim sinyal
    digitalWrite(TRIG_PIN, LOW);
    delayMicroseconds(2);
    digitalWrite(TRIG_PIN, HIGH);
    delayMicroseconds(10);
    digitalWrite(TRIG_PIN, LOW);

    // Baca durasi pantulan ECHO
    long duration = pulseIn(ECHO_PIN, HIGH);
    
    // Konversi waktu ke jarak dalam cm
    float distance = duration * 0.034 / 2;

    // Tampilkan di Serial Monitor
    Serial.print("Jarak: ");
    Serial.print(distance);
    Serial.println(" cm");

    delay(500);
}
```

### Menghidupkan Buzzer dengan Button
```c
#define BUTTON_PIN 4    // Pin untuk tombol
#define LED_PIN 2       // Pin untuk LED

void setup() {
    Serial.begin(115200);
    
    // Mengatur pin sebagai input/output
    pinMode(BUTTON_PIN, INPUT_PULLUP); // Input dengan pull-up internal
    pinMode(LED_PIN, OUTPUT);          // Output untuk LED
}

void loop() {
    // Membaca status tombol
    int buttonState = digitalRead(BUTTON_PIN);

    // Debugging: Tampilkan status tombol di Serial Monitor
    Serial.print("Button State: ");
    Serial.println(buttonState);

    // Jika tombol ditekan (logika LOW karena pull-up)
    if (buttonState == LOW) {
        digitalWrite(LED_PIN, HIGH); // Hidupkan LED
    } else {
        digitalWrite(LED_PIN, LOW);  // Matikan LED
    }

    delay(50);
}
```

### Menghidupkan Buzzer Menggunakan sensor cahaya(LDR)

```c
#define LDR_PIN 34       // Pin analog untuk LDR
#define BUZZER_PIN 16    // Pin digital untuk buzzer
#define LIGHT_THRESHOLD 2000 // Ambang batas cahaya (disesuaikan)

void setup() {
    Serial.begin(115200);
    
    // Mengatur pin sebagai input/output
    pinMode(LDR_PIN, INPUT);       // Input analog untuk LDR
    pinMode(BUZZER_PIN, OUTPUT);   // Output untuk buzzer
}

void loop() {
    // Membaca nilai analog dari LDR
    int ldrValue = analogRead(LDR_PIN);

    // Debugging: Tampilkan nilai LDR di Serial Monitor
    Serial.print("LDR Value: ");
    Serial.println(ldrValue);

    // Logika kontrol buzzer
    if (ldrValue > LIGHT_THRESHOLD) {
        digitalWrite(BUZZER_PIN, HIGH); // Hidupkan buzzer (gelap)
    } else {
        digitalWrite(BUZZER_PIN, LOW);  // Matikan buzzer (terang)
    }

    delay(200);
}
```