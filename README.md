<div align="center">
  <h1>
    <img src="https://github.com/user-attachments/assets/347c3f22-a438-4e07-8472-11b08ca334e4" width="165px" alt="NumARt Logo">
    <br/>
    MatAR (NumARt)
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
  <img src="https://github.com/user-attachments/assets/d14fc77d-0c81-46fe-a8d8-82269f4801ea" alt="NumARt Feature Graphic" />
</p>

<br/>

## 📌 Proje Hakkında

**MatAR (NumARt — Numbers in Augmented Reality Technology)**, 5–12 yaş arası çocuklara matematiği eğlenceli ve etkileşimli bir şekilde öğretmeyi hedefleyen, artırılmış gerçeklik (AR) teknolojisiyle geliştirilmiş bir Android mobil uygulamasıdır.

- **AR Destekli 3D Sayılar:** Sayılar ve matematiksel işlemler gerçek dünya görüntüsü üzerinde `.glb` formatındaki 3D modellerle etkileşimli olarak sunulur.
- **Kademeli Öğrenme:** `Easy Level`, `Medium Level` ve `Hard Level` olmak üzere 3 zorluk seviyesinde toplam **30 hazır bölüm** içerir.
- **Kişiselleştirilmiş İlerleme Takibi:** Her kullanıcının tamamladığı bölümler ve profil bilgileri Firebase Realtime Database üzerinde `Users/$uid` altında güvenle saklanır.

<br/>

## ✨ Öne Çıkan Özellikler

- 🔐 **Firebase Authentication:** Kayıt olma (`SignupActivity`), giriş yapma (`LoginActivity`) ve şifre sıfırlama (`ForgotPasswordActivity`) akışları.
- 🧊 **Artırılmış Gerçeklik (AR) Deneyimi:** `Arsceneview` entegrasyonu ile `number1.glb`, `number2.glb`, `number4.glb`, `number5.glb`, `number7.glb` ve `number45.glb` 3D modellerinin sahnede konumlandırılması ve etkileşimli matematiksel işlemler.
- 🎯 **3 Zorluk Seviyesi & 30 Bölüm:**
  - `Easy Level`: 10 bölüm (`level_01` – `level_10`)
  - `Medium Level`: 10 bölüm (`level_11` – `level_20`)
  - `Hard Level`: 10 bölüm (`level_21` – `level_30`)
- 📊 **UserProgress Senkronizasyonu:** Bölüm tamamlama durumu (`UserProgress`) gerçek zamanlı olarak Firebase'e kaydedilir ve bir sonraki açılışta otomatik yüklenir.
- 💎 **Premium Özellik Yapısı:** Premium kullanıcı durumu ve özel profil arayüzü (`SettingsActivity`).
- 🌍 **Çoklu Dil Desteği:** `LanguageManager` ile İngilizce ve Türkçe (`values/strings.xml`, `values-tr/strings.xml`) dil geçişi.

<br/>

## 🗂️ Proje Yapısı

```text
MatAR/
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
├── firebase_database_seed.json        # 30 bölümlük hazır Realtime Database verisi
├── firebase_database_rules.json       # Güvenli Realtime Database erişim kuralları
└── SETUP.md                           # Adım adım kurulum rehberi
```

<br/>

## 📱 Mobil Uygulama Önizleme

| <img src="https://github.com/user-attachments/assets/95fd0e8f-e3e4-4081-8160-5031d0fd3ea0" width="240"/> | <img src="https://github.com/user-attachments/assets/6495ac6a-0750-499d-9514-dd940d4a0f8d" width="240"/> | <img src="https://github.com/user-attachments/assets/c4a63ed8-2601-4df3-b353-5d33c22fc95f" width="240"/> | <img src="https://github.com/user-attachments/assets/fb2f678e-0b65-4b82-8133-caeaeb8bb836" width="240"/> |
| :--: | :--: | :--: | :--: |
| Launch Screen | Sign-In Interface | Registration Portal | Password Recovery |

| <img src="https://github.com/user-attachments/assets/6f39f5bd-3887-4ad6-9c0e-84eb0937e098" width="240"/> | <img src="https://github.com/user-attachments/assets/4e8b3a37-f8f6-4735-8bbc-d5d9e9fb9323" width="240"/> | <img src="https://github.com/user-attachments/assets/b26dd8b5-1589-4b2a-ae9e-1006119aeed6" width="240"/> | <img src="https://github.com/user-attachments/assets/06483eb9-ed7f-4a65-857d-8eb2970cd8d4" width="240"/> |
| :--: | :--: | :--: | :--: |
| Primary Dashboard | Premium Access Modal | Easy Level Interface | Pre-Game Configuration |

| <img src="https://github.com/user-attachments/assets/c0a4275d-8ead-4686-b2ac-88f9d9b8e536" width="240"/> | <img src="https://github.com/user-attachments/assets/2d4b9b00-db11-4bc1-850f-f960913b500d" width="240"/> | <img src="https://github.com/user-attachments/assets/ace05e7c-bc5c-456f-a923-75e3f7165a36" width="240"/> | <img src="https://github.com/user-attachments/assets/1604c93e-7a97-4a84-9322-82376e3f7165" width="240"/> |
| :--: | :--: | :--: | :--: |
| Victory Summary Screen | Retry Challenge Interface | User Profile Dashboard | Language Preferences |

<br/>

## 🎬 Demo Önizleme

https://github.com/user-attachments/assets/206bf37b-f2dc-4eb2-afff-189db060cb4c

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

Bu proje, orijinal yazarın izniyle [`achelmasoudi/NumARt`](https://github.com/achelmasoudi/NumARt) açık kaynak çalışmasını temel almaktadır.
