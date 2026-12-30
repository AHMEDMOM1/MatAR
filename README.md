<div align="center">
  <h1>
    <img src="docs/assets/numart_logo.svg" width="165" alt="NumARt Logo">
    <br/>
    NumARt
    <br/>
  </h1>
  <h3>
    🔢 Artırılmış Gerçeklik (AR) Destekli Matematik Öğrenme Uygulaması 🔢
    <br/><br/>
    <sub>Kotlin • Android Studio • ARSceneView • Firebase Authentication & Realtime Database</sub>
  </h3>
</div>

<br/>

<p align="center">
  <img src="docs/assets/numart_banner.svg" alt="NumARt Feature Graphic" />
</p>

<br/>

## 📌 Proje Hakkında

**NumARt (Numbers in Augmented Reality Technology)**, 5–12 yaş arası çocuklara matematiği eğlenceli ve etkileşimli bir şekilde öğretmeyi hedefleyen, artırılmış gerçeklik (AR) teknolojisiyle geliştirilmiş bir Android mobil uygulamasıdır.

- **NumARt İsmi:** *"Numbers"* (sayılar) ve *"Art"* (sanat) kelimelerinin birleşiminden oluşur. *"ARt"* kısmı hem artırılmış gerçeklik teknolojisini (**Augmented Reality Technology**) hem de sanatı (**Art**) temsil eder.
- **AR Destekli 3D Sayılar:** Sayılar ve matematiksel işlemler gerçek dünya görüntüsü üzerinde `.glb` formatındaki 3D modellerle etkileşimli olarak sunulur.
- **Kademeli Öğrenme:** `Easy Level`, `Medium Level` ve `Hard Level` olmak üzere 3 zorluk seviyesinde toplam **30 hazır bölüm** içerir.
- **Gerçek Zamanlı İlerleme Takibi:** Her kullanıcının tamamladığı bölümler ve profil bilgileri Firebase Realtime Database üzerinde `Users/$uid` altında güvenle saklanır.

<br/>

## ✨ Öne Çıkan Özellikler

- 🔐 **Firebase Authentication:** Kayıt olma (`SignupActivity`), giriş yapma (`LoginActivity`) ve şifre sıfırlama (`ForgotPasswordActivity`) akışları.
- 🧊 **Artırılmış Gerçeklik (AR) Deneyimi:** `Arsceneview` entegrasyonu ile `number1.glb`, `number2.glb`, `number4.glb`, `number5.glb`, `number7.glb` ve `number45.glb` 3D modellerinin sahnede konumlandırılması ve etkileşimli matematiksel işlemler.
- 🎯 **3 Zorluk Seviyesi & 30 Hazır Bölüm:**

| Seviye | Firebase Anahtarı | Bölüm Sayısı | Bölüm Aralığı |
| :--- | :--- | :---: | :---: |
| Kolay | `Easy Level` | 10 | `level_01` – `level_10` |
| Orta | `Medium Level` | 10 | `level_11` – `level_20` |
| Zor | `Hard Level` | 10 | `level_21` – `level_30` |

- 📊 **UserProgress Senkronizasyonu:** Bölüm tamamlama durumu (`UserProgress`) gerçek zamanlı olarak Firebase'e kaydedilir ve bir sonraki açılışta otomatik yüklenir.
- 💎 **Premium Özellik Yapısı:** Premium kullanıcı durumu ve özel profil arayüzü (`SettingsActivity`).
- 🌍 **Çoklu Dil Desteği:** `LanguageManager` ile İngilizce ve Türkçe (`values/strings.xml`, `values-tr/strings.xml`) dil geçişi.

<br/>

## 🗂️ Proje Yapısı

```text
NumARt/
├── app/
│   ├── src/main/
│   │   ├── java/com/achelmas/numart/
│   │   │   ├── easyLevelMVC/          # Kolay seviye (Model / Adapter / Activity)
│   │   │   ├── mediumLevelMVC/        # Orta seviye (Model / Adapter / Activity)
│   │   │   ├── hardLevelMVC/          # Zor seviye (Model / Adapter / Activity)
│   │   │   ├── GameActivity.kt        # AR sahne ve işlem motoru
│   │   │   ├── MainActivity.kt        # Ana kontrol paneli
│   │   │   ├── LoginActivity.kt       # Kullanıcı girişi
│   │   │   ├── SignupActivity.kt      # Kullanıcı kaydı
│   │   │   ├── ForgotPasswordActivity.kt
│   │   │   ├── SettingsActivity.kt    # Profil, dil ve ayarlar
│   │   │   ├── LanguageManager.kt     # TR / EN dil yönetimi
│   │   │   └── SplashScreenActivity.kt
│   │   ├── assets/models/             # 3D GLB sayı modelleri
│   │   └── res/                       # Layout, drawable, font, animasyon ve dil kaynakları
│   ├── build.gradle.kts
│   └── google-services.json.example   # Firebase yapılandırma şablonu
├── docs/
│   └── assets/                        # Logo ve Feature Graphic SVG görselleri
├── firebase_database_seed.json        # 30 bölümlük hazır Realtime Database verisi
├── firebase_database_rules.json       # Güvenli Realtime Database erişim kuralları
└── SETUP.md                           # Adım adım kurulum rehberi
```

<br/>

## 🛠️ Kullanılan Teknolojiler

- 💻 **Geliştirme Ortamı & Dil:** Android Studio, Kotlin, Gradle (Kotlin DSL)
- 🖌️ **Kullanıcı Arayüzü:** XML Layouts, Material Components, Lottie animasyonları
- 🧠 **AR SDK:** Arsceneview (3D model gösterimi ve sahne konumlandırma)
- 🖼️ **3D Modeller:** Tinkercad ile hazırlanmış `.glb` sayı modelleri
- 📊 **Veritabanı:** Firebase Realtime Database (`Easy Level`, `Medium Level`, `Hard Level`, `Users`)
- 🔒 **Kimlik Doğrulama:** Firebase Authentication (E-posta / Şifre)

<br/>

## 🚀 Kurulum ve Firebase Yapılandırması

Ayrıntılı adımlar için [`SETUP.md`](SETUP.md) dosyasına göz atabilirsiniz:

1. Depoyu klonlayın ve **Android Studio** ile açın (JDK 17 önerilir).
2. Firebase Console üzerinden paket adı `com.achelmas.numart` olacak şekilde bir Android uygulaması oluşturun.
3. İndirdiğiniz `google-services.json` dosyasını `app/` klasörüne yerleştirin (şablon: [`app/google-services.json.example`](app/google-services.json.example)). **Gerçek `google-services.json` dosyasını asla repoya göndermeyin.**
4. Firebase **Realtime Database** sekmesinde:
   - [`firebase_database_seed.json`](firebase_database_seed.json) dosyasını içe aktararak 30 bölümü yükleyin.
   - [`firebase_database_rules.json`](firebase_database_rules.json) kurallarını yayınlayarak yalnızca kimliği doğrulanmış erişime izin verin.
5. **Authentication** altında *Email/Password* giriş yöntemini etkinleştirin.
6. Gradle senkronizasyonunu tamamlayıp uygulamayı emülatör veya ARCore destekli bir Android cihazda çalıştırın.

<br/>

## 🙏 Kaynak ve Teşekkür

Bu proje, orijinal yazarın izniyle açık kaynak **NumARt** çalışmasını temel almaktadır.
