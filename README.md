<p align="center">
  <img src="https://yourimageshare.com/ib/FW60Z1VeWn.jpg" alt="Sancak User Bot">
</p>

<h1 align="center"><b>Saot</b></h1>

<p align="center"><b>Kızıl Sancak Hack Team Lisanslı Ürünüdür.</b></p>

<p align="center">Telethon tabanlı, eklenti destekli ve Türkçe Telegram kullanıcı botu.</p>

---

## Özellikler

- Türkçe yardım menüsü ve kullanıcı mesajları
- Eklenti (plugin) yükleme altyapısı
- Telegram hesabı için tek oturumlu kurulum
- Sancak User Bot marka arayüzü ve yerel ortam desteği
- Sesli sohbet ve medya eklentileri (gerekli bağımlılıklar ve yapılandırma sağlandığında)

## Dağıtım kurulumu

1. Depoyu kendi GitHub hesabınıza aktarın veya fork edin.
2. Desteklenen barındırma platformunda bu depoyu dağıtım kaynağı olarak seçin.
3. Uygulama yapılandırmasına `API_ID`, `API_HASH` ve `SESSION` değerlerini ekleyin.
4. Veritabanı kullanacaksanız `REDIS_URI` ve `REDIS_PASSWORD` değerlerini ekleyin.
5. Uygulamayı dağıtın ve worker günlüklerini kontrol edin.

## Yerel kurulum

1. Depoyu indirin ve proje klasörüne girin.
2. Gereksinimleri yükleyin: `pip install -r requirements.txt`
3. `.env.sample` dosyasını `.env` olarak kopyalayıp gerekli değerleri doldurun.
4. `bash startup` komutuyla başlatın.

## Gerekli yapılandırmalar

- `API_ID`: Telegram API kimliği
- `API_HASH`: Telegram API anahtarı
- `SESSION`: Telegram kullanıcı hesabının oturum metni
- `REDIS_URI` ve `REDIS_PASSWORD`: İsteğe bağlı Redis bağlantısı

**Güvenlik:** Oturum metninizi, API anahtarlarınızı veya veritabanı parolanızı kimseyle paylaşmayın. Bu değerleri GitHub'a yüklemeyin.

## Eklenti desteği

Sancak User Bot, Ultroid tabanlı eklenti yükleyicisini kullanır. Ultroid uyumlu eklentiler doğrudan çalışabilir; Asena ve Hikka gibi farklı altyapılara ait eklentiler ise uyumluluk kontrolü ve uyarlama gerektirebilir. Güvenilmeyen eklentileri çalıştırmadan önce kaynak kodlarını inceleyin.

## Lisans ve kaynak

Bu proje Ultroid ve Telethon altyapısından yararlanır. Üst proje lisans koşulları ve kaynak atıfları korunur. Dağıtım ve türev çalışmalar için depodaki `LICENSE` dosyasını inceleyin.

---

**Sancak User Bot**  
*Kızıl Sancak Hack Team Lisanslı Ürünüdür.*
