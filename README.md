# 👷 Worker Clock 3D — গোল ডিসপ্লে ভার্সন

[![YouTube](https://img.shields.io/badge/YouTube-Tech%20Raz%20Friday-red?logo=youtube&logoColor=white)](https://youtube.com/@razfriday) [![Facebook](https://img.shields.io/badge/Facebook-MD%20RAZ-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/mdraz1995)

ESP32-S3 আর 1.28" গোল কালার ডিসপ্লে (GC9A01) দিয়ে বানানো রঙিন, মডার্ন 3D স্টাইলের অ্যানিমেটেড ঘড়ি।

একজন ছোট্ট শ্রমিক প্রতি মিনিটে ঘুম থেকে উঠে মই বেয়ে ওঠে, হাতুড়ি পিটিয়ে নতুন সংখ্যা বসায়, ভাঙা টুকরো ঝাড়ু দেয়, গাছে পানি দেয়, তারপর আবার খাটে গিয়ে ঘুমিয়ে পড়ে। 😴

🎬 এই প্রজেক্টের ভিডিও দেখুন আমার ইউটিউব চ্যানেলে: **[Tech Raz Friday](https://youtube.com/@razfriday)**

👤 বানিয়েছেন: **[MD RAZ](https://www.facebook.com/mdraz1995)**

---

## ✨ ফিচার

- ইন্টারনেট (NTP) থেকে সঠিক সময় — বাংলাদেশ সময় (UTC+6)
- প্রতি মিনিটে শ্রমিকের অ্যানিমেশন: মই, হাতুড়ি, ভাঙা টুকরো, ঝাড়ু, গাছে পানি, ঘুম
- সারাদিন পানি পেয়ে গাছ বড় হয়, শেষে ফুল ফোটে
- অ্যালার্ম (ডিফল্ট সকাল **8:00**) — ফোনের ব্রাউজার থেকে বদলানো যায়
- ফোন দিয়ে WiFi সেটআপ — কোড এডিট করার দরকার নেই
- চালু হলেই ক্রেডিট ইন্ট্রো: *"Thanks for using my Project, For More Visit My YouTube Channel"*
- মোবাইলের সেটআপ পেজ আর অ্যালার্ম পেজে নির্মাতার ক্রেডিট ও লিংক
- চকচকে **3D সংখ্যা** — গভীরতা, ছায়া আর হাইলাইট সহ (ঘণ্টা নীল, মিনিট কমলা-গোলাপি)
- সময় অনুযায়ী আকাশের রং বদলায়: ভোর, দিন, সন্ধ্যা, আর রাতে মিটমিটে তারা
- বাইরের রিং-এ রঙিন গ্রাডিয়েন্ট সেকেন্ডের কাঁটা
- 12 ঘণ্টার সময়, অ্যালার্ম বাজলে লাল রিং আর শ্রমিকের লাফালাফি

## 🛠️ যা যা লাগবে

- ESP32-S3 DevKit **N16R8** (16MB Flash, 8MB PSRAM)
- 1.28" গোল TFT ডিসপ্লে (GC9A01, 240×240, SPI)
- জাম্পার তার, ব্রেডবোর্ড, USB-C কেবল
- (ঐচ্ছিক) Active buzzer

---

## 🔌 পিন ডায়াগ্রাম

### 1.28" গোল TFT (GC9A01, SPI)

| গোল ডিসপ্লে পিন | ESP32-S3 পিন |
|:---:|:---:|
| VCC | 3V3 |
| GND | GND |
| SCL | GPIO 12 |
| SDA | GPIO 11 |
| DC | GPIO 13 |
| CS | GPIO 10 |
| RST | GPIO 14 |

```
   1.28" Round TFT            ESP32-S3
  ┌───────────┐
  │  VCC  ●───┼──────────────── 3V3
  │  GND  ●───┼──────────────── GND
  │  SCL  ●───┼──────────────── GPIO 12
  │  SDA  ●───┼──────────────── GPIO 11
  │  DC   ●───┼──────────────── GPIO 13
  │  CS   ●───┼──────────────── GPIO 10
  │  RST  ●───┼──────────────── GPIO 14
  └───────────┘
```

> 💡 0.96" OLED একই সাথে GPIO 8/9 এ লাগানো থাকলেও সমস্যা নেই — এই ভার্সন সেটা ব্যবহার করে না।

---

## ⚡ Bin ফাইল ফ্ল্যাশ করার নিয়ম

[Releases](../../releases) পেজ থেকে **`WorkerClock3D_Round.merged.bin`** ফাইলটা নামান।

এটা একটা **merged bin** (bootloader + partition + app একসাথে), তাই সবসময় **0x0** ঠিকানায় ফ্ল্যাশ করবেন।

> ⚠️ bin টা **ESP32-S3 N16R8** (16MB Flash, OPI PSRAM) বোর্ডের জন্য বানানো। অন্য মেমরির বোর্ডে নাও চলতে পারে।

### পদ্ধতি ১: ব্রাউজার দিয়ে (সবচেয়ে সহজ, কোনো সফটওয়্যার লাগবে না)

1. কম্পিউটারে **Google Chrome** বা **Microsoft Edge** খুলুন।
2. এই পেজে যান: **https://espressif.github.io/esptool-js/**
3. বোর্ডটা USB দিয়ে লাগান (বোর্ডে **COM** লেখা USB-C পোর্টে)।
4. **Baudrate** `921600` রেখে **Connect** চাপুন, তালিকা থেকে বোর্ডের পোর্ট বেছে নিন।
5. **Flash Address** এ লিখুন `0x0`, পাশে **Choose File** দিয়ে `WorkerClock3D_Round.merged.bin` বেছে নিন।
6. **Program** চাপুন। শেষ হলে বোর্ডের **RST** বাটন চাপুন।

### পদ্ধতি ২: Flash Download Tool (Windows)

1. Espressif এর সাইট থেকে **Flash Download Tool** নামান:
   https://www.espressif.com/en/support/download/other-tools
2. চালু করে বেছে নিন: **ChipType: ESP32-S3**, **WorkMode: Develop**, **LoadMode: UART** → OK
3. প্রথম লাইনে bin ফাইল বেছে নিন, ঠিকানা লিখুন `0x0`, বাঁ পাশে টিক দিন।
4. **SPI SPEED: 80MHz**, **SPI MODE: DIO**, ডানে **DoNotChgBin** টিক দিন।
5. নিচে **COM** পোর্ট বেছে নিন, **BAUD: 921600** → **START**
6. "FINISH" দেখালে বোর্ডের **RST** চাপুন।

### পদ্ধতি ৩: esptool কমান্ড দিয়ে

Python থাকলে:

```bash
pip install esptool
esptool.py --chip esp32s3 --port COM7 --baud 921600 write_flash 0x0 WorkerClock3D_Round.merged.bin
```

`COM7` এর জায়গায় আপনার পোর্ট দিন (Linux/Mac এ `/dev/ttyUSB0` বা `/dev/tty.usbserial-xxxx`)। esptool এর নতুন ভার্সনে কমান্ডটা `esptool --chip esp32s3 --port COM7 write-flash 0x0 WorkerClock3D_Round.merged.bin`।

### বোর্ড কানেক্ট না হলে

- **ডাউনলোড মোড:** বোর্ডের **BOOT** বাটন চেপে ধরে রাখুন → **RST** একবার চাপুন → BOOT ছেড়ে দিন। তারপর আবার Connect করুন।
- **ড্রাইভার:** COM পোর্ট না দেখালে USB-Serial চিপের ড্রাইভার (CH340/CH343) ইনস্টল করুন।
- **কেবল:** কিছু USB কেবল শুধু চার্জ করে, ডেটা পাঠায় না। অন্য কেবল দিয়ে চেষ্টা করুন।
- **সব মুছে নতুন করে:** অদ্ভুত আচরণ করলে আগে পুরো flash মুছে তারপর ফ্ল্যাশ করুন (সেভ করা WiFi আর অ্যালার্মও মুছে যাবে):
  ```bash
  esptool.py --chip esp32s3 --port COM7 erase_flash
  ```
  ব্রাউজার পদ্ধতিতে **Erase Flash** বাটনও আছে।

---

## 📶 প্রথমবার চালু করা (WiFi সেটআপ)

1. ফ্ল্যাশ করার পর ঘড়ি চালু করুন। প্রথমে ৪ সেকেন্ডের ক্রেডিট ইন্ট্রো দেখাবে, তারপর স্ক্রিনে **"WiFi Setup"** লেখা আসবে।
2. ফোনের WiFi সেটিংসে গিয়ে **`WorkerClock-Setup`** নেটওয়ার্কে যুক্ত হন (পাসওয়ার্ড লাগবে না)।
3. সেটআপ পেজ নিজে থেকেই খুলবে। না খুললে ব্রাউজারে লিখুন **`192.168.4.1`**
4. তালিকা থেকে আপনার WiFi বেছে নিন, পাসওয়ার্ড দিন → **সেভ করো**
5. ঘড়ি রিস্টার্ট হয়ে WiFi তে যুক্ত হবে আর সময় দেখাবে। 🎉

WiFi একবার সেভ হলে বিদ্যুৎ চলে গেলেও মনে থাকে। রাউটার দেরিতে চালু হলে ঘড়ি নিজেই কিছুক্ষণ পর পর আবার চেষ্টা করে।

## ⏰ অ্যালার্ম বদলানো

ডিফল্ট অ্যালার্ম **সকাল 8:00**।

1. ঘড়ি চালু হওয়ার সময় স্ক্রিনে একটা IP দেখায় (যেমন `192.168.0.105`)।
2. ফোন একই WiFi তে রেখে ব্রাউজারে সেই IP খুলুন। অনেক ফোনে **`http://workerclock.local`** লিখলেও খোলে।
3. সময় বেছে নিয়ে **সেভ করো** চাপুন।

এই পেজে **WiFi বদলাও** বাটনও আছে।

## 🔘 BOOT বাটন

| কাজ | ফলাফল |
|---|---|
| একবার চাপুন | অ্যালার্ম চালু / বন্ধ |
| অ্যালার্ম বাজার সময় চাপুন | অ্যালার্ম থামবে |
| ৫ সেকেন্ড চেপে ধরে রাখুন | সেভ করা WiFi মুছে আবার সেটআপ মোডে যাবে |

## 🔔 Buzzer (ঐচ্ছিক)

Active buzzer এর **+** পিন **GPIO 4** এ আর **−** পিন **GND** এ লাগান। চালু করতে কোডে `USE_BUZZER` কে `1` করে নিজে কম্পাইল করতে হবে।

---

## ❓ সমস্যা ও সমাধান

| সমস্যা | সমাধান |
|---|---|
| ডিসপ্লে কালো/সাদা থাকে | SCL/SDA/DC/CS/RST তার মিলিয়ে দেখুন। নিজে কম্পাইল করলে PSRAM: OPI PSRAM দিন। |
| রং উল্টো দেখায় | কোডে `TFT_IPS` কে `false` করে কম্পাইল করুন। |
| ছবি ঘোরানো দেখায় | কোডে `TFT_ROTATION` (0–3) বদলে কম্পাইল করুন। |
| সময় ভুল দেখায় | ঘড়ি বাংলাদেশ সময়ে (UTC+6) সেট করা। অন্য দেশের জন্য কোডে `TZ_INFO` বদলান। |
| "NO WIFI" দেখায় | BOOT ৫ সেকেন্ড চেপে রেখে WiFi আবার সেটআপ করুন। |

---

## 🙏 ক্রেডিট

**MD RAZ** — প্রজেক্ট, কোড ও ভিডিও

| | নাম | লিংক |
|---|---|---|
| ▶️ YouTube | **Tech Raz Friday** | [https://youtube.com/@razfriday](https://youtube.com/@razfriday) |
| 📘 Facebook | **MD RAZ** | [https://www.facebook.com/mdraz1995](https://www.facebook.com/mdraz1995) |
- ফন্ট: FreeSansBold (GNU FreeFont)

এই প্রজেক্টের পুরো ভিডিও আর এরকম আরও প্রজেক্ট দেখতে চ্যানেলটা **সাবস্ক্রাইব** করুন, আর ভালো লাগলে রিপোজিটরিতে একটা ⭐ দিন!

[![Subscribe](https://img.shields.io/badge/Subscribe-YouTube-red?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@razfriday?sub_confirmation=1) [![Follow](https://img.shields.io/badge/Follow-Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/mdraz1995)
