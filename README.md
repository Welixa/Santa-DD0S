# Santa-DD0S
Web Adreslerine DD0S
# ⚠️ Yüksek Hacimli HTTP/HTTPS Flood Aracı

> **YASAL UYARI:** Bu araç yalnızca **eğitim, araştırma ve kendi sistemlerinizi test etmek** amacıyla geliştirilmiştir. Başkalarına ait sistemlere karşı kullanmak **yasa dışıdır** ve birçok ülkede ağır cezai yaptırımları vardır. Bu kodun kötüye kullanımından tamamen kullanıcı sorumludur.

---

## 📌 Nedir?

Bu proje, HTTP/HTTPS protokolleri üzerinden **yüksek hacimli istek gönderimi** gerçekleştiren bir yük test aracıdır. Amaç, web sunucularının veya servislerinin **performans sınırlarını, dayanıklılığını ve yük altındaki davranışını** test etmektir.

---

## 🚀 Özellikler

- **Çoklu thread** desteği (varsayılan: 1000 thread)
- **Kalıcı bağlantı (keep-alive)** ve **pipeline** ile toplu istek gönderimi
- **HTTP ve HTTPS** desteği (SSL doğrulaması devre dışı bırakılabilir)
- **Rastgele User-Agent**, Referer, X-Forwarded-For ve X-Real-IP başlıkları
- **Soket optimizasyonları**: `TCP_NODELAY`, `SO_REUSEADDR`, genişletilmiş gönderim tamponu
- **Gerçek zamanlı istatistik** (toplam istek ve istek/saniye hızı)
- **Yapılandırılabilir süre** ve hedef URL
- **Otomatik yeniden bağlanma** (bağlantı koptuğunda)

---

## 🧠 Nasıl Çalışır?

1. Hedef URL kullanıcıdan alınır ve DNS çözümlemesi yapılır.
2. Belirtilen sayıda thread başlatılır.
3. Her thread:
   - Hedefe TCP (veya TLS) bağlantısı açar,
   - Pipeline mantığıyla **birden fazla HTTP isteğini tek pakette** gönderir,
   - Yanıtı kısmen okuyarak bağlantıyı canlı tutar,
   - Bağlantı koptuğunda otomatik olarak yeniden bağlanır.
4. Bir istatistik thread'i her 3 saniyede bir toplam istek ve hız bilgisini yazdırır.
5. Süre dolduğunda tüm thread'ler durdurulur ve özet raporlanır.

---

## 📦 Gereksinimler

- **Python 3.8+**
- Ek kütüphane gerekmez (yalnızca standart kütüphane kullanılır: `socket`, `threading`, `random`, `time`, `ssl`, `urllib.parse`)

---

## ⚙️ Kurulum

```bash
git clone https://github.com/<kullanici>/<repo>.git
cd <repo>
python3 ddos.py
