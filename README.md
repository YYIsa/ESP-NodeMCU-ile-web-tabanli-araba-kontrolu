# 🚗 NodeMCU (ESP8266) ile Web Tabanlı Araba Kontrolü

![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino%20IDE-00979D?style=flat&logo=arduino&logoColor=white)
![ESP8266](https://img.shields.io/badge/NodeMCU-ESP8266-E7352C?style=flat&logo=espressif&logoColor=white)
![WebSocket](https://img.shields.io/badge/Protokol-HTTP%20%2F%20WebSocket-010101?style=flat)

**NodeMCU (ESP8266)** geliştirme kartı kullanılarak tasarlanan ve herhangi bir telefon ya da bilgisayarın **web tarayıcısı** üzerinden Wi-Fi ile kontrol edilebilen bir robot araba projesidir. Ek bir mobil uygulama gerektirmez; kontrol arayüzü doğrudan kart üzerinde çalışan web sunucusu tarafından sunulur.

> *A Wi-Fi controlled robot car built with NodeMCU (ESP8266), driven from any web browser via HTTP or WebSocket — no mobile app required.*

<p align="center">
  <img src="picture/gorsel1.jpeg" width="45%" alt="Robot araba görseli 1">
  <img src="picture/gorsel2.jpeg" width="45%" alt="Robot araba görseli 2">
</p>

---

## 📋 İçindekiler

- [Özellikler](#-özellikler)
- [Sürümler](#-sürümler)
- [Donanım Bileşenleri](#-donanım-bileşenleri)
- [Devre Şeması](#-devre-şeması)
- [Yazılım Gereksinimleri](#-yazılım-gereksinimleri)
- [Kurulum](#-kurulum)
- [Kullanım](#-kullanım)
- [Proje Yapısı](#-proje-yapısı)
- [Dokümantasyon](#-dokümantasyon)
- [Proje Hakkında](#-proje-hakkında)

---

## ✨ Özellikler

- 📶 Wi-Fi üzerinden kablosuz kontrol
- 🌐 Tarayıcı tabanlı, mobil uyumlu kontrol paneli (ileri, geri, sol, sağ, dur)
- ⚡ WebSocket ile düşük gecikmeli komut iletimi (v2)
- 📡 Harici modeme ihtiyaç duymadan kendi ağını oluşturma — Access Point modu (v2)
- 🎚 PWM ile motor hız kontrolü (v2)

## 🔀 Sürümler

| | **v1** (`Car-version/car`) | **v2** (`Car-version/car_v2`) |
|---|---|---|
| **Ağ modu** | İstasyon (mevcut Wi-Fi ağına bağlanır) | Access Point (kendi ağını yayınlar) |
| **İletişim** | HTTP GET istekleri | WebSocket (port 81) |
| **Arayüz** | Komutlar URL ile gönderilir | Kart üzerinde barındırılan web sayfası |
| **Motor kontrolü** | Dijital (tam hız) | PWM (ayarlanabilir hız) |

## 🔩 Donanım Bileşenleri

| Bileşen | Adet |
|---|---|
| NodeMCU ESP8266 geliştirme kartı | 1 |
| L298N çift H-köprü motor sürücü kartı | 1 |
| DC redüktörlü motor + tekerlek | 2 |
| Robot araba şasisi | 1 |
| 9V pil (NodeMCU ve motor sürücü için ayrı) | 2 |
| Jumper kablolar | — |

### Pin Bağlantıları

**v2:**

| NodeMCU | Motor Sürücü |
|---|---|
| D0 | IN1 |
| D1 | IN2 |
| D2 | IN3 |
| D3 | IN4 |

> ENA ve ENB pinlerinde jumper takılı olmalıdır; hız kontrolü IN pinleri üzerinden PWM ile yapılır.

**v1:**

| NodeMCU | Görev |
|---|---|
| D4 (GPIO2) | Sol motor ileri |
| D3 (GPIO0) | Sol motor geri |
| D8 (GPIO15) | Sağ motor ileri |
| D7 (GPIO13) | Sağ motor geri |
| D6 (GPIO12) | Sol motor enable |
| D5 (GPIO14) | Sağ motor enable |

## 🔌 Devre Şeması

<p align="center">
  <img src="blueprint.jpg" width="70%" alt="Devre şeması">
</p>

## 💻 Yazılım Gereksinimleri

- [Arduino IDE](https://www.arduino.cc/en/software)
- ESP8266 kart paketi (*Kart Yöneticisi → “esp8266” → yükle*)
- [arduinoWebSockets](https://github.com/Links2004/arduinoWebSockets) kütüphanesi — **v2.3.6** (yalnızca v2 için)

## 🚀 Kurulum

1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/YYIsa/ESP-NodeMCU-ile-web-tabanli-araba-kontrolu.git
   ```
2. Arduino IDE’de `Car-version/car_v2/car_v2.ino` (veya `car/car.ino`) dosyasını açın.
3. **Araçlar → Kart** menüsünden *NodeMCU 1.0 (ESP-12E Module)* seçin.
4. **v1 kullanılıyorsa:** `ssid` ve `password` değişkenlerine kendi Wi-Fi ağ bilgilerinizi yazın.
5. Kartı USB ile bağlayıp kodu yükleyin.

## 🎮 Kullanım

**v2 (önerilen):**
1. Telefon veya bilgisayardan **`Robot`** adlı Wi-Fi ağına bağlanın (şifre kod içinde tanımlıdır, gerekirse değiştirin).
2. Tarayıcıda **`http://192.168.4.1`** adresini açın.
3. Ekrandaki **İleri / Geri / Sol / Sağ / Dur** butonları ile aracı kontrol edin.

**v1:**
1. Seri Port Ekranı’ndan (115200 baud) kartın aldığı IP adresini öğrenin.
2. Aynı ağdaki bir cihazdan şu adresleri çağırın:

| Komut | Adres |
|---|---|
| İleri | `http://<IP>/forward` |
| Geri | `http://<IP>/backward` |
| Sol | `http://<IP>/left` |
| Sağ | `http://<IP>/right` |
| Dur | `http://<IP>/stop` |

## 📁 Proje Yapısı

```
├── Car-version/
│   ├── car/car.ino           # v1 – HTTP, istasyon modu
│   └── car_v2/car_v2.ino     # v2 – WebSocket, Access Point modu
├── picture/                  # Proje fotoğrafları
├── blueprint.jpg             # Devre şeması
└── Nodemcu_Kontrollu_Araba.docx  # Detaylı proje raporu
```

## 📄 Dokümantasyon

Projenin tüm aşamalarını, kullanılan bileşenleri ve çalışma prensibini ayrıntılı olarak anlatan rapor [`Nodemcu_Kontrollu_Araba.docx`](Nodemcu_Kontrollu_Araba.docx) dosyasında yer almaktadır. Projeyi incelemeden önce bu belgenin okunması önerilir.

## 🤝 Katkı

Projeye yapılan geliştirmeler ve eklentiler memnuniyetle karşılanır. Katkıda bulunmak için depoyu *fork*’layıp bir *pull request* oluşturabilirsiniz.

## 👤 Proje Hakkında

Bu proje, geliştiricinin **16–17 yaşlarında** bir okul ödevi kapsamında yaklaşık **1–2 ayda** geliştirdiği bir gömülü sistem çalışmasıdır.

**Geliştirici:** [Yusuf İsa](https://github.com/YYIsa)
